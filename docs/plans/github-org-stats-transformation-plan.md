# GitHub Organization Stats Monitor - Transformation Plan

> **Status**: Draft (Reviewed & Updated — Plan Review Applied)
> **Created**: 2026-01-20
> **Last Updated**: 2026-04-02
> **Estimated Effort**: 6-7 days for MVP

## Executive Summary

Transform the existing GitHub Stats Server into a **GitHub Organization Stats Monitor** that tracks lines of code added/removed per contributor across all repositories in an organization.

**Approach**: Clean domain rebuild while preserving infrastructure (Express, EJS, Drizzle, Auth patterns)

| Aspect | Current | New |
|--------|---------|-----|
| **Data Source** | Upload via ccusage CLI | GitHub API polling |
| **Primary Metric** | Token costs ($) | Lines of code (+/-) |
| **Entity Model** | Users -> Stats -> Models | Repos -> Contributors -> Stats |
| **Sync Method** | Manual API upload | Automated background job |
| **Categorization** | User tags | Repository tags (BE/FE/DevOps) |
| **Org Config** | N/A | Single org via ENV variables |

---

## Design Decisions

### Simplifications Applied
1. **Single Organization**: Only one GitHub organization supported, configured via environment variables (no `organizations` table needed)
2. **Token from ENV**: GitHub token comes from `GITHUB_TOKEN` environment variable - K8S secrets handle security
3. **Basic Rate Limiting**: Exponential backoff retry logic included in MVP; advanced `@octokit/plugin-throttling` deferred to future iteration

### Service Layer Pattern
Following the existing `StatsService` pattern: **direct DB access with throw-errors** (simpler than ServiceResponse wrapper). This is consistent with `TagService` pattern in the current codebase.

---

## Phase 1: Database Schema Transformation

### 1.1 New Tables to Create

| Table | Purpose | Key Fields |
|-------|---------|------------|
| `repositories` | Track repos in the org | `githubId`, `name`, `fullName`, `syncStatus`, `lastSyncedAt` |
| `contributors` | GitHub users who committed | `githubId`, `username`, `avatarUrl` |
| `weekly_stats` | Weekly aggregates per repo/contributor | `repoId`, `contributorId`, `weekStart`, `linesAdded`, `linesRemoved`, `commits` |
| `repo_tags` | Category tags (BE/FE/DevOps) | `repoId`, `name` |

> **Note**: GitHub's `/stats/contributors` API returns **weekly** aggregated data, not daily. The `weekly_stats` table stores data at weekly granularity matching the API response. Charts display weekly data points.

### 1.2 Tables to Keep
- `admin_sessions` - Reuse for dashboard authentication

### 1.3 Tables to Drop (in a SEPARATE migration after verifying new tables work)
- `users` - Replaced by `contributors`
- `usage_stats` - Wrong domain
- `model_usage` - Wrong domain
- `tags` - Replaced by `repo_tags`

> **IMPORTANT**: Drop old tables in a **second migration**, not alongside creating new tables. This prevents data loss if the first migration partially fails. Sequence: (1) create new tables, (2) verify they work, (3) drop old tables.

### 1.3.1 Old Domain Files to Remove

When dropping old tables, also remove/update these files that depend on them:
- `src/api/user/userRouter.ts` — old user management endpoints
- `src/api/user/userController.ts` — old user controller
- `src/api/user/userService.ts` (or `userRepository.ts`) — old user DB access
- `src/api/tags/tagRouter.ts` — old tag management
- `src/api/tags/tagService.ts` — old tag service
- `src/api/tags/tagSchemas.ts` — old tag validation (imported by schema.ts)
- `src/api/auth/apiKeyAuth.ts` — API key auth middleware (depends on `users` table)
- `src/api/auth/apiKeyService.ts` — API key hash lookups
- Remove corresponding OpenAPI registries from `openAPIDocumentGenerator.ts`

> **Note**: The existing API key authentication system (`ADMIN_API_KEY` + bcrypt hashes in `users` table) is no longer needed since data comes from GitHub API, not manual uploads. Admin dashboard auth via `admin_sessions` + `SESSION_SECRET` is preserved.

### 1.4 Pre-Migration: Backup Script

```bash
#!/bin/bash
# utils/backup-old-schema.sh
DATE=$(date +%Y%m%d_%H%M%S)
pg_dump -h $DB_HOST -p $DB_PORT -U $DB_USER -d $DB_NAME \
  -t users -t usage_stats -t model_usage -t tags \
  > backup_${DATE}.sql
echo "Backup created: backup_${DATE}.sql"
```

### 1.5 Schema Definition

```typescript
// src/db/schema.ts
import { relations, sql } from "drizzle-orm";
import {
  bigint,
  boolean,
  date,
  index,
  integer,
  pgTable,
  serial,
  text,
  timestamp,
  uniqueIndex,
  varchar,
} from "drizzle-orm/pg-core";

// Repositories in the org (org name comes from ENV)
// NOTE: Uses bigint for github_id — GitHub IDs are approaching 32-bit limits
// NOTE: Uses array syntax for indexes (required since drizzle-orm v0.36.0)
export const repositories = pgTable("repositories", {
  id: serial("id").primaryKey(),
  githubId: bigint("github_id", { mode: "number" }).notNull(),
  name: varchar("name", { length: 255 }).notNull(),
  fullName: varchar("full_name", { length: 512 }).notNull().unique(),
  isActive: boolean("is_active").default(true).notNull(),
  isArchived: boolean("is_archived").default(false).notNull(),
  isFork: boolean("is_fork").default(false).notNull(),
  // Sync tracking
  // Status: pending, in_progress, completed, failed, computing (202)
  syncStatus: varchar("sync_status", { length: 20 }).default("pending").notNull(),
  lastSyncedAt: timestamp("last_synced_at", { withTimezone: true }),
  lastSyncError: text("last_sync_error"),
  syncRetryCount: integer("sync_retry_count").default(0).notNull(),  // Track 202 retries
  createdAt: timestamp("created_at", { withTimezone: true }).defaultNow().notNull(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).defaultNow().notNull(),
}, (table) => [
  uniqueIndex("repositories_github_id_idx").on(table.githubId),
  index("repositories_sync_status_idx").on(table.syncStatus),
]);

// Contributors (GitHub users)
// NOTE: username is NOT unique — GitHub allows username recycling; use github_id as canonical lookup
export const contributors = pgTable("contributors", {
  id: serial("id").primaryKey(),
  githubId: bigint("github_id", { mode: "number" }).notNull().unique(),
  username: varchar("username", { length: 255 }).notNull(),
  avatarUrl: varchar("avatar_url", { length: 512 }),
  createdAt: timestamp("created_at", { withTimezone: true }).defaultNow().notNull(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).defaultNow().notNull(),
}, (table) => [
  index("contributors_username_idx").on(table.username),
]);

// Weekly stats per repo per contributor (matches GitHub API weekly granularity)
// NOTE: weekStart must be converted from GitHub's Unix timestamp: new Date(w * 1000).toISOString().split('T')[0]
export const weeklyStats = pgTable("weekly_stats", {
  id: serial("id").primaryKey(),
  repoId: integer("repo_id").notNull().references(() => repositories.id, { onDelete: "cascade" }),
  contributorId: integer("contributor_id").notNull().references(() => contributors.id, { onDelete: "cascade" }),
  weekStart: date("week_start").notNull(),  // Converted from GitHub API Unix timestamp to YYYY-MM-DD
  linesAdded: integer("lines_added").default(0).notNull(),
  linesRemoved: integer("lines_removed").default(0).notNull(),
  commits: integer("commits").default(0).notNull(),
  createdAt: timestamp("created_at", { withTimezone: true }).defaultNow().notNull(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).defaultNow().notNull(),
}, (table) => [
  // Unique constraint for upsert (use onConflictDoUpdate with this target)
  uniqueIndex("weekly_stats_repo_contributor_week_idx").on(table.repoId, table.contributorId, table.weekStart),
  // Query indexes
  index("weekly_stats_week_start_idx").on(table.weekStart),
  index("weekly_stats_repo_week_idx").on(table.repoId, table.weekStart),
]);

// Category tags for repos (BE, FE, DevOps, etc.)
// NOTE: Case-insensitive unique constraint to prevent "Backend" vs "backend" duplicates
export const repoTags = pgTable("repo_tags", {
  id: serial("id").primaryKey(),
  repoId: integer("repo_id").notNull().references(() => repositories.id, { onDelete: "cascade" }),
  name: varchar("name", { length: 50 }).notNull(),
  createdAt: timestamp("created_at", { withTimezone: true }).defaultNow().notNull(),
}, (table) => [
  uniqueIndex("repo_tags_repo_name_ci_idx").on(table.repoId, sql`LOWER(${table.name})`),
  index("repo_tags_name_idx").on(table.name),
]);

// Keep adminSessions for dashboard auth (existing table - no changes)

// ============================================
// RELATIONS (for Drizzle query builder)
// ============================================

export const repositoriesRelations = relations(repositories, ({ many }) => ({
  weeklyStats: many(weeklyStats),
  tags: many(repoTags),
}));

export const contributorsRelations = relations(contributors, ({ many }) => ({
  weeklyStats: many(weeklyStats),
}));

export const weeklyStatsRelations = relations(weeklyStats, ({ one }) => ({
  repository: one(repositories, {
    fields: [weeklyStats.repoId],
    references: [repositories.id],
  }),
  contributor: one(contributors, {
    fields: [weeklyStats.contributorId],
    references: [contributors.id],
  }),
}));

export const repoTagsRelations = relations(repoTags, ({ one }) => ({
  repository: one(repositories, {
    fields: [repoTags.repoId],
    references: [repositories.id],
  }),
}));

// ============================================
// TYPE EXPORTS (following existing pattern)
// ============================================

export type Repository = typeof repositories.$inferSelect;
export type NewRepository = typeof repositories.$inferInsert;
export type Contributor = typeof contributors.$inferSelect;
export type NewContributor = typeof contributors.$inferInsert;
export type WeeklyStat = typeof weeklyStats.$inferSelect;
export type NewWeeklyStat = typeof weeklyStats.$inferInsert;
export type RepoTag = typeof repoTags.$inferSelect;
export type NewRepoTag = typeof repoTags.$inferInsert;
```

### 1.6 Migration Strategy (Two-Phase)

**Phase A — Create new tables** (safe, additive):
```bash
# 1. Add new table definitions to schema.ts (keep old tables temporarily)
# 2. Generate migration (creates new tables only, no drops)
pnpm db:generate
# 3. Review generated SQL — should contain only CREATE TABLE statements
# 4. Apply migration
pnpm db:migrate
# 5. Verify new tables exist and app starts successfully
```

**Phase B — Drop old tables** (destructive, separate migration):
```bash
# 1. Only after Phase A is verified working
# 2. Remove old table definitions from schema.ts
# 3. Generate migration (creates DROP TABLE statements)
pnpm db:generate
# 4. Review generated SQL — should contain only DROP TABLE statements
# 5. Apply migration
pnpm db:migrate
```

**Rollback procedure**: If Phase A fails, the old tables are untouched — just revert schema.ts. If Phase B needs rollback, restore from the `pg_dump` backup (Section 1.4).

---

## Phase 2: GitHub Integration Layer

### 2.1 Configuration Strategy

**Single Organization Mode**: Organization name and token come from environment variables.

```typescript
// src/common/utils/envConfig.ts additions
// NOTE: GITHUB_ORG_NAME and GITHUB_TOKEN are optional at startup so the app can
// start without them (for migrations, local dev, etc.). The sync job checks at runtime.
GITHUB_ORG_NAME: z.string()
  .regex(/^[a-zA-Z0-9]([a-zA-Z0-9-]*[a-zA-Z0-9])?$/, "Invalid GitHub org name format")
  .optional(),
GITHUB_TOKEN: z.string()
  .min(1)
  .optional(),
SYNC_CRON: z.string().default("0 * * * *"),
SYNC_CONCURRENCY: z.coerce.number().min(1).max(20).default(5),
SYNC_ENABLED: z.coerce.boolean().default(true),
```

> **Token validation**: GitHub tokens can have various prefixes (`ghp_`, `github_pat_`, `ghs_`, `gho_`, `ghu_`). Rather than validating the prefix at startup, make a test API call (`GET /orgs/{org}`) on first sync to verify the token has sufficient permissions. Log a clear error if it fails.

Required GitHub token scope: `repo` (for private repos) or `public_repo` (for public only)

### 2.2 GitHub API Endpoints Used

| Endpoint | Purpose | Rate Limit Impact |
|----------|---------|-------------------|
| `GET /orgs/{org}/repos` | List all repos (paginated) | 1 req per 100 repos |
| `GET /repos/{owner}/{repo}/stats/contributors` | Get contributor stats (efficient!) | 1 req per repo |
| `GET /repos/{owner}/{repo}/commits` | List commits with `since` param (fallback) | 1 req per 100 commits |

> **Optimization**: Use `/stats/contributors` endpoint which returns weekly aggregated stats in a single call, instead of fetching individual commits.

### 2.3 Rate Limiting Strategy

**MVP Implementation** includes basic rate limiting with exponential backoff:
- Incremental sync with `lastSyncedAt` timestamp per repo
- Configurable concurrency limit (default: 5 parallel repos)
- **Exponential backoff retry** for 403/429 responses (3 retries with 1s, 2s, 4s delays)
- Rate limit status check before sync starts

> **Future Enhancement**: Add `@octokit/plugin-throttling` for automatic backoff across all requests.

### 2.4 GitHub API Limitations

> ⚠️ **IMPORTANT**: The `/stats/contributors` endpoint has critical limitations:

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **10,000 commit limit** | Repos with 10k+ commits return `0` for additions/deletions | Log raw data as warning; admins can flag repos manually via admin UI |
| **202 Computing status** | Stats may take time to compute | Retry on next sync cycle (max 3 retries per repo); reset `syncRetryCount` to 0 on successful sync |
| **Weekly granularity only** | No daily data available | Use `weekly_stats` table, display weekly charts |
| **Empty repos return 204** | No data for empty repos | Handle gracefully, skip stats insertion |

### 2.5 Sync Job Architecture

```
+-----------------------------------------------------+
|                   SYNC JOB                          |
|  (runs hourly via node-cron, configurable)          |
+-----------------------------------------------------+
|  1. Acquire database advisory lock (multi-replica)  |
|  2. Check rate limit status, abort if < 100 remain  |
|  3. Load org name from ENV                          |
|  4. Fetch all repos (paginated)                     |
|  5. For each repo (parallel, limited concurrency):  |
|     a. Skip if archived/forked (unless admin toggled)|
|     b. Update syncStatus to 'in_progress'           |
|     c. Fetch contributor stats (with retry/backoff) |
|     d. Filter weeks >= lastSyncedAt (incremental)   |
|     e. Batch upsert weekly_stats (chunks of 500)    |
|        using INSERT...ON CONFLICT DO UPDATE          |
|     f. Reset syncRetryCount to 0 on success         |
|     g. Update syncStatus to 'completed'             |
|     h. On error: set syncStatus to 'failed'         |
|  6. Release database advisory lock                  |
|  7. Log sync completion summary                     |
+-----------------------------------------------------+
```

### 2.5.1 Incremental Sync & Batch Upsert

> **Incremental sync**: GitHub's `/stats/contributors` always returns full history (no `since` param). To avoid redundant DB writes, filter weeks client-side: only upsert weeks where `weekStart >= repo.lastSyncedAt`. On first sync, all weeks are inserted.

> **Batch upsert**: Use Drizzle's `onConflictDoUpdate` with batched inserts (chunks of ~500 rows per statement) instead of individual upserts. For a repo with 50 contributors × 260 weeks = 13,000 rows, this reduces from 13,000 queries to ~26.

```typescript
// Example batch upsert pattern using Drizzle
const BATCH_SIZE = 500;
for (let i = 0; i < records.length; i += BATCH_SIZE) {
  const batch = records.slice(i, i + BATCH_SIZE);
  await db.insert(weeklyStats)
    .values(batch)
    .onConflictDoUpdate({
      target: [weeklyStats.repoId, weeklyStats.contributorId, weeklyStats.weekStart],
      set: {
        linesAdded: sql`EXCLUDED.lines_added`,
        linesRemoved: sql`EXCLUDED.lines_removed`,
        commits: sql`EXCLUDED.commits`,
        updatedAt: sql`NOW()`,
      },
    });
}
```

> **Unix timestamp → date conversion**: GitHub returns `w` as seconds since epoch. Convert before storage:
> ```typescript
> const weekStart = new Date(week.w * 1000).toISOString().split('T')[0]; // "2026-01-05"
> ```

### 2.6 GitHub API Client Implementation

```typescript
// src/api/github/githubApiClient.ts

import { Octokit } from "@octokit/rest";
import { pino } from "pino";

const logger = pino({ name: "GitHubApiClient" });

// ============================================
// RETRY UTILITY WITH EXPONENTIAL BACKOFF
// ============================================

interface RetryOptions {
  maxRetries?: number;
  baseDelayMs?: number;
  maxDelayMs?: number;
}

async function withRetry<T>(
  fn: () => Promise<T>,
  options: RetryOptions = {}
): Promise<T> {
  const { maxRetries = 3, baseDelayMs = 1000, maxDelayMs = 10000 } = options;

  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await fn();
    } catch (error: any) {
      const isRateLimited = error.status === 403 || error.status === 429;
      const isLastAttempt = attempt === maxRetries;

      if (!isRateLimited || isLastAttempt) {
        throw error;
      }

      // Add jitter to prevent thundering herd when multiple replicas retry simultaneously
      const baseDelay = Math.min(baseDelayMs * Math.pow(2, attempt), maxDelayMs);
      const delay = baseDelay * (0.5 + Math.random());
      logger.warn(
        { status: error.status, attempt, delay: Math.round(delay) },
        "Rate limited, retrying with backoff + jitter"
      );
      await new Promise((r) => setTimeout(r, delay));
    }
  }
  throw new Error("Max retries exceeded");
}

// ============================================
// GITHUB API CLIENT
// ============================================

export interface ContributorStats {
  author: {
    id: number;
    login: string;
    avatar_url: string;
  };
  total: number;
  weeks: Array<{
    w: number;  // Unix timestamp for week start
    a: number;  // Additions
    d: number;  // Deletions
    c: number;  // Commits
  }>;
}

export interface RepoInfo {
  id: number;
  name: string;
  full_name: string;
  private: boolean;
  archived: boolean;
  fork: boolean;
}

export class GitHubApiClient {
  private octokit: Octokit;

  constructor(token: string) {
    this.octokit = new Octokit({ auth: token });
  }

  /**
   * List all repositories for an organization (paginated)
   * Filters out archived repos and forks by default (configurable via admin `isActive` toggle)
   */
  async *listOrgRepos(org: string): AsyncGenerator<RepoInfo> {
    const iterator = this.octokit.paginate.iterator(
      this.octokit.repos.listForOrg,
      { org, per_page: 100, type: "all" }
    );

    for await (const { data: repos } of iterator) {
      for (const repo of repos) {
        yield {
          id: repo.id,
          name: repo.name,
          full_name: repo.full_name,
          private: repo.private,
          archived: repo.archived,
          fork: repo.fork,
        };
      }
    }
  }

  /**
   * Get contributor statistics for a repository
   * Returns weekly aggregated data (much more efficient than per-commit)
   *
   * Note: GitHub may return 202 if stats are being computed - caller should retry
   * Uses exponential backoff for rate limiting (403/429)
   */
  async getContributorStats(owner: string, repo: string): Promise<ContributorStats[] | "computing"> {
    return withRetry(async () => {
      const { data, status } = await this.octokit.repos.getContributorsStats({ owner, repo });

      // 202: Stats being computed — signal retry needed on next sync cycle
      if (status === 202) {
        logger.info({ owner, repo }, "Stats being computed, will retry later");
        return "computing";
      }

      // 204: Empty repository — Octokit resolves normally with empty/undefined data (does NOT throw)
      if (status === 204 || !data || data === "") {
        return [];
      }

      // Log raw data warnings for repos that may have 10k+ commit limitations
      // (all zeros for additions/deletions but nonzero commits)
      // Admins can review and flag these manually via admin UI
      if (Array.isArray(data) && data.length > 0) {
        const suspiciousContributors = data.filter(
          (c) => c.total > 100 && c.weeks?.every((w) => w.a === 0 && w.d === 0)
        );
        if (suspiciousContributors.length > 0) {
          logger.warn(
            { owner, repo, count: suspiciousContributors.length },
            "Contributors with high commit count but zero additions/deletions — possible 10k+ limit"
          );
        }
      }

      return data as ContributorStats[];
    });
  }

  /**
   * Check API rate limit status
   */
  async getRateLimit() {
    const { data } = await this.octokit.rateLimit.get();
    return {
      remaining: data.rate.remaining,
      limit: data.rate.limit,
      resetAt: new Date(data.rate.reset * 1000),
    };
  }
}
```

### 2.7 GitHub Types Definition

```typescript
// src/api/github/githubTypes.ts

export interface SyncResult {
  reposProcessed: number;
  reposSkipped: number;       // Archived/forked repos skipped by default
  reposFailed: number;
  reposComputing: number;    // Repos still computing stats
  contributorsUpdated: number;
  statsRecordsCreated: number;
  duration: number;
}

export type RepoSyncStatus =
  | "pending"      // Never synced
  | "in_progress"  // Currently syncing
  | "completed"    // Successfully synced
  | "failed"       // Sync error
  | "computing";   // GitHub still computing (202 response)

// NOTE: syncRetryCount must be reset to 0 on successful sync ("completed" status)
export interface RepoSyncState {
  repoId: number;
  status: RepoSyncStatus;
  lastSyncedAt: Date | null;
  lastError: string | null;
  retryCount: number;        // Track 202 retries; reset to 0 on success
}
```

---

## Phase 3: Service Layer Implementation

### 3.1 Directory Structure

```
src/api/
├── github/
│   ├── githubApiClient.ts      # GitHub API wrapper
│   ├── githubSyncService.ts    # Sync orchestration
│   └── githubTypes.ts          # Type definitions
├── stats/
│   ├── statsService.ts         # Query aggregations for dashboard
│   ├── statsRouter.ts          # API endpoints (register in OpenAPI!)
│   └── statsTypes.ts           # Type definitions
├── repos/
│   ├── repoService.ts          # Repo queries, tag management
│   └── repoRouter.ts           # Repo management endpoints (register in OpenAPI!)
├── contributors/
│   └── contributorService.ts   # Contributor queries
└── views/
    ├── viewsRouter.ts          # Dashboard rendering (modify existing)
    └── adminViewRouter.ts      # Admin views (modify existing)
```

> **IMPORTANT**: Register all new routers in `src/api-docs/openAPIDocumentGenerator.ts` per CLAUDE.md Section 2.

### 3.2 Stats Service Contract

```typescript
// src/api/stats/statsTypes.ts

export interface StatsFilters {
  period: "week" | "month" | "all";
  year?: number;
  month?: string;
  week?: number;
  contributors?: string[];  // GitHub usernames
  repos?: string[];         // Repository full names
  tags?: string[];          // Category tags (BE, FE, DevOps)
}

export interface WeeklyStatsData {
  weekStart: string;  // ISO date string for week start
  linesAdded: number;
  linesRemoved: number;
  commits: number;
}

export interface ContributorBreakdown {
  username: string;
  avatarUrl: string | null;
  linesAdded: number;
  linesRemoved: number;
  commits: number;
}

export interface RepoBreakdown {
  name: string;
  fullName: string;
  linesAdded: number;
  linesRemoved: number;
  commits: number;
  tags: string[];
}

export interface TotalStats {
  totalLinesAdded: number;
  totalLinesRemoved: number;
  totalCommits: number;
  uniqueContributors: number;
  uniqueRepos: number;
  totalWeeks: number;  // Weekly granularity
}

export interface StatsResponse {
  period: string;
  startDate: string;
  endDate: string;
  weekly: WeeklyStatsData[];  // Weekly granularity from GitHub API
  byContributor: ContributorBreakdown[];
  byRepo: RepoBreakdown[];
  totals: TotalStats;
}
```

### 3.3 Stats Service Implementation

```typescript
// src/api/stats/statsService.ts

import { pino } from "pino";
import { db, weeklyStats, repositories, contributors, repoTags } from "@/db/index";
import { eq, and, gte, lte, inArray, sql } from "drizzle-orm";
import type { StatsFilters, StatsResponse, WeeklyStatsData, ContributorBreakdown, RepoBreakdown, TotalStats } from "./statsTypes";

const logger = pino({ name: "StatsService" });

export class StatsService {
  async getStats(filters: StatsFilters): Promise<StatsResponse> {
    const { startDate, endDate } = this.getDateRange(filters);

    // Execute queries in parallel
    const [weekly, byContributor, byRepo, totals] = await Promise.all([
      this.getWeeklyStats(startDate, endDate, filters),
      this.getContributorBreakdown(startDate, endDate, filters),
      this.getRepoBreakdown(startDate, endDate, filters),
      this.getTotals(startDate, endDate, filters),
    ]);

    return {
      period: filters.period,
      startDate: startDate.toISOString(),
      endDate: endDate.toISOString(),
      weekly,
      byContributor,
      byRepo,
      totals,
    };
  }

  private getDateRange(filters: StatsFilters): { startDate: Date; endDate: Date } {
    // Implementation follows existing viewsRouter.ts pattern
    // ... (see current codebase for date calculation logic)
  }

  private async getWeeklyStats(startDate: Date, endDate: Date, filters: StatsFilters): Promise<WeeklyStatsData[]> {
    // Aggregate by week
    // NOTE: PostgreSQL sum() returns bigint/numeric as strings via the pg driver.
    // Cast to integer explicitly to get actual numbers, not strings like "1500".
    const result = await db
      .select({
        weekStart: weeklyStats.weekStart,
        linesAdded: sql<number>`COALESCE(sum(${weeklyStats.linesAdded})::integer, 0)`,
        linesRemoved: sql<number>`COALESCE(sum(${weeklyStats.linesRemoved})::integer, 0)`,
        commits: sql<number>`COALESCE(sum(${weeklyStats.commits})::integer, 0)`,
      })
      .from(weeklyStats)
      .where(and(
        gte(weeklyStats.weekStart, startDate.toISOString().split('T')[0]),
        lte(weeklyStats.weekStart, endDate.toISOString().split('T')[0]),
        // Apply filters...
      ))
      .groupBy(weeklyStats.weekStart)
      .orderBy(weeklyStats.weekStart);

    return result;
  }

  private async getContributorBreakdown(startDate: Date, endDate: Date, filters: StatsFilters): Promise<ContributorBreakdown[]> {
    // Aggregate by contributor with join
    // ...
  }

  private async getRepoBreakdown(startDate: Date, endDate: Date, filters: StatsFilters): Promise<RepoBreakdown[]> {
    // Aggregate by repo with tags
    // ...
  }

  private async getTotals(startDate: Date, endDate: Date, filters: StatsFilters): Promise<TotalStats> {
    // Calculate totals
    // ...
  }
}
```

### 3.4 Background Job Setup (with Transaction-Scoped Locking)

> **Multi-Replica Safety**: Uses PostgreSQL **transaction-scoped** advisory locks (`pg_try_advisory_xact_lock`) to prevent concurrent syncs across K8s pods. Transaction-scoped locks are safe with connection pools because they auto-release when the transaction ends, regardless of which pool connection is used.

> **IMPORTANT**: Session-scoped `pg_try_advisory_lock` is NOT safe with connection pools (Drizzle uses a pool). The lock is tied to the database connection — if the connection returns to the pool, the lock persists on that connection but `releaseLock()` may execute on a different connection. Always use `pg_try_advisory_xact_lock` inside a transaction instead.

```typescript
// src/jobs/syncJob.ts
import cron from "node-cron";
import { GitHubSyncService } from "@/api/github/githubSyncService";
import { env } from "@/common/utils/envConfig";
import { db } from "@/db/index";
import { sql } from "drizzle-orm";
import { pino } from "pino";

const logger = pino({ name: "SyncJob" });

// Advisory lock ID — use a hash-derived value to avoid collisions with other apps
// sha256("github-stats-sync") truncated to 32-bit = 0x1A2B3C4D
const SYNC_LOCK_ID = 439041101;

// Sync timeout: 45 minutes — log warning if exceeded (user decision: option B)
const SYNC_TIMEOUT_MS = 45 * 60 * 1000;

// Initialize syncService unconditionally so triggerManualSync can't crash on undefined
let syncService: GitHubSyncService | null = null;

/**
 * Run sync inside a transaction with advisory lock.
 * The lock auto-releases when the transaction ends (commit or rollback).
 */
async function runSyncWithLock(orgName: string): Promise<void> {
  await db.transaction(async (tx) => {
    // Try to acquire transaction-scoped advisory lock
    const lockResult = await tx.execute(
      sql`SELECT pg_try_advisory_xact_lock(${SYNC_LOCK_ID}) as acquired`
    );
    const acquired = (lockResult.rows[0] as any).acquired === true;

    if (!acquired) {
      logger.info("Another instance is syncing, skipping this run");
      return;
    }

    const startTime = Date.now();
    logger.info("Sync job triggered, transaction lock acquired");

    // Set up timeout warning
    const timeoutTimer = setTimeout(() => {
      logger.warn(
        { durationMs: SYNC_TIMEOUT_MS },
        "Sync job exceeded timeout threshold — still running but may be stuck"
      );
    }, SYNC_TIMEOUT_MS);

    try {
      if (!syncService) {
        syncService = new GitHubSyncService();
      }
      const result = await syncService.syncOrganization(orgName);
      const duration = Date.now() - startTime;
      logger.info({ result, durationMs: duration }, "Sync job completed");
    } catch (error) {
      logger.error({ error }, "Sync job failed");
    } finally {
      clearTimeout(timeoutTimer);
    }
    // Lock auto-releases when transaction ends
  });
}

/**
 * Check if sync is currently running (across all instances)
 * NOTE: Checks both classid and objid for correctness with single-argument advisory locks
 */
async function isSyncRunning(): Promise<boolean> {
  const result = await db.execute(
    sql`SELECT COUNT(*) > 0 as held FROM pg_locks
        WHERE locktype = 'advisory' AND classid = 0 AND objid = ${SYNC_LOCK_ID}`
  );
  return (result.rows[0] as any).held === true;
}

export function startSyncJob() {
  if (!env.SYNC_ENABLED) {
    logger.info("Sync job disabled via SYNC_ENABLED=false");
    return;
  }

  if (!env.GITHUB_ORG_NAME || !env.GITHUB_TOKEN) {
    logger.warn("GITHUB_ORG_NAME or GITHUB_TOKEN not set, sync job disabled");
    return;
  }

  syncService = new GitHubSyncService();
  const schedule = env.SYNC_CRON;

  logger.info({ schedule, org: env.GITHUB_ORG_NAME }, "Starting sync job");

  cron.schedule(schedule, async () => {
    await runSyncWithLock(env.GITHUB_ORG_NAME!);
  });
}

/**
 * Trigger a manual sync (called from admin endpoint)
 * NOTE: Admin endpoint MUST apply CSRF protection middleware (csrfProtection)
 *
 * Uses a proper async pattern instead of setImmediate to ensure error handling
 * and lock safety. Returns 202 Accepted per HTTP semantics.
 */
export async function triggerManualSync(): Promise<{ started: boolean; message: string }> {
  if (!syncService) {
    syncService = new GitHubSyncService();
  }

  if (!env.GITHUB_ORG_NAME || !env.GITHUB_TOKEN) {
    return { started: false, message: "GITHUB_ORG_NAME or GITHUB_TOKEN not configured" };
  }

  // Check if already running (informational, not authoritative due to TOCTOU)
  const running = await isSyncRunning();
  if (running) {
    return { started: false, message: "Sync already in progress" };
  }

  // Fire-and-forget with proper error handling
  runSyncWithLock(env.GITHUB_ORG_NAME).catch((error) => {
    logger.error({ error }, "Manual sync failed unexpectedly");
  });

  return { started: true, message: "Sync started" };
}

export { isSyncRunning };
```

### 3.5 Graceful Shutdown

> **Simplified**: Uses existing `index.ts` shutdown pattern. Transaction-scoped advisory locks auto-release when the transaction ends (commit, rollback, or connection close).

```typescript
// Existing pattern in src/index.ts is sufficient:
// - server.close() stops accepting new requests
// - closeDatabase() releases connections (transaction-scoped locks auto-release)
// - closeSessionPool() releases session pool
// - process.exit(0) after cleanup

// No additional sync-specific shutdown needed because:
// 1. Transaction-scoped advisory locks auto-release when transaction ends
// 2. Sync state is database-driven, not memory-driven
// 3. Next scheduled sync will pick up from lastSyncedAt
```

---

## Phase 4: Frontend Transformation

### 4.1 Filter Changes

| Current Filter | New Filter |
|---------------|------------|
| Period (week/month/all) | **Keep as-is** |
| User dropdown | Contributor dropdown (GitHub usernames) |
| Model dropdown | **Remove** |
| Tag multi-select | Category multi-select (BE/FE/DevOps) |
| Group by (user/model) | **Remove** (always group by contributor) |
| - | **Add**: Repository multi-select |

### 4.2 Chart Changes

| Current Chart | New Chart |
|--------------|-----------|
| Daily cost stacked bar | **Weekly** lines added/removed stacked bar |
| User cost pie | Contributor activity pie |
| Model cost pie | Repository activity pie |

> **Note**: Charts display **weekly** data points since GitHub API provides weekly aggregates.

### 4.3 Chart Data Structure

```typescript
// Weekly chart: green bars for additions, red for deletions
// Note: Labels show week-start dates from GitHub API
const weeklyChartData = {
  labels: ["Week of Jan 8", "Week of Jan 15", "Week of Jan 22", ...],
  datasets: [
    {
      label: "Lines Added",
      data: [1500, 2000, ...],  // Weekly totals
      backgroundColor: "rgba(34, 197, 94, 0.8)"  // green
    },
    {
      label: "Lines Removed",
      data: [500, 750, ...],
      backgroundColor: "rgba(239, 68, 68, 0.8)"  // red
    }
  ]
};

// Contributor pie chart
const contributorPieData = {
  labels: ["alice", "bob", "charlie"],
  datasets: [{
    data: [1500, 1200, 800],  // total lines (added + removed)
    backgroundColor: [...]
  }]
};

// Repository pie chart
const repoPieData = {
  labels: ["frontend-app", "backend-api", "infrastructure"],
  datasets: [{
    data: [2000, 1500, 500],
    backgroundColor: [...]
  }]
};
```

### 4.4 Views to Modify

| View | Changes |
|------|---------|
| `dashboard.ejs` | Update filters, chart labels, summary cards |
| `partials/dashboard-content.ejs` | Update chart configurations, remove model grouping |
| `dashboard/admin.ejs` | Replace user management with repo/tag management |

### 4.5 New Views to Create

| View | Purpose |
|------|---------|
| `dashboard/admin/repos.ejs` | Manage repositories and assign category tags |
| `dashboard/admin/sync-status.ejs` | View sync job status and trigger manual sync |

> **Note**: Settings view not needed since org/token config comes from ENV.

### 4.6 Summary Cards Update

```
Current:
- Total Cost: $XXX.XX
- Total Tokens: X,XXX,XXX
- Unique Users: X
- Days Tracked: X

New:
- Lines Added: +XX,XXX
- Lines Removed: -XX,XXX
- Total Commits: X,XXX
- Contributors: X
- Repositories: X
- Weeks Tracked: X
```

---

## Phase 5: Implementation Roadmap

> **Realistic Timeline**: 6-7 days (not 3-4) based on GitHub API edge cases and testing requirements.

### Step 1: Database Migration — Phase A (Day 1 - 0.5 day)
- [ ] Run backup script for old tables (`utils/backup-old-schema.sh`)
- [ ] Add new table definitions to `schema.ts` (keep old tables temporarily)
- [ ] Use `bigint` for `github_id`, array syntax for indexes, case-insensitive `repo_tags`
- [ ] Generate migration: `pnpm db:generate` (should be CREATE-only, no DROPs)
- [ ] Review generated SQL in `/drizzle/` directory
- [ ] Apply migration: `pnpm db:migrate`
- [ ] Verify new tables exist and app starts
- [ ] Keep `admin_sessions` for auth continuity
- [ ] **Phase B (drop old tables) happens AFTER full implementation is verified**

### Step 2: GitHub API Client (Day 1-2 - 1 day)
- [ ] Install Octokit: `pnpm add @octokit/rest`
- [ ] Add new env vars to `envConfig.ts` (optional — app starts without them)
- [ ] Validate token permissions at runtime via test API call on first sync
- [ ] Implement `githubApiClient.ts` with:
  - Token-based authentication (from ENV)
  - Automatic pagination with archived/forked repo metadata
  - `/stats/contributors` endpoint for efficiency
  - **Exponential backoff retry with jitter** for rate limits
  - Proper 204 handling (check response status, not catch block)
  - 10k+ commit warning logging (manual admin flagging, not automatic detection)
- [ ] Add unit tests for retry logic
- [ ] Add integration tests with recorded responses

### Step 3: Sync Service (Day 2-3 - 1.5 days)
- [ ] Install node-cron: `pnpm add node-cron && pnpm add -D @types/node-cron`
- [ ] Implement `githubSyncService.ts` with sync status tracking
- [ ] Create sync job with **transaction-scoped advisory lock** (`pg_try_advisory_xact_lock`)
- [ ] Add manual sync trigger endpoint (CSRF protected, returns 202 Accepted)
- [ ] Implement incremental sync (filter weeks >= lastSyncedAt)
- [ ] Implement batch upserts (chunks of 500 using onConflictDoUpdate)
- [ ] Reset `syncRetryCount` to 0 on successful sync
- [ ] Filter archived/forked repos by default
- [ ] Add 45-minute timeout warning log
- [ ] Handle status types: completed, failed, computing
- [ ] Sanitize error messages before storing in `lastSyncError`
- [ ] Test sync with a real organization
- [ ] Test concurrent sync prevention

### Step 4: Stats Service (Day 3-4 - 1 day)
- [ ] Implement aggregation queries for weekly data (use `::integer` cast on `sum()` results)
- [ ] Add filtering by contributor, repo, tags, date range
- [ ] Use `array_agg` or single JOIN with GROUP BY for repo tags (avoid N+1)
- [ ] Create API endpoints for dashboard data
- [ ] **Register routers in OpenAPI generator**
- [ ] Add integration tests with seeded data

### Step 5: Frontend Updates (Day 4-5 - 1.5 days)
- [ ] Update filter dropdowns (remove model, add repo)
- [ ] Modify chart configurations (**weekly** data, lines instead of cost)
- [ ] Update admin panel for repo/tag management
- [ ] Update summary cards
- [ ] Add sync status view with computing/failed indicators
- [ ] Test responsive layouts

### Step 6: Testing & Polish (Day 6-7 - 1.5 days)
- [ ] End-to-end testing with Playwright
- [ ] Error handling edge cases (token expiration, org not found)
- [ ] Loading states and UX polish
- [ ] Documentation updates
- [ ] CI pipeline updates for rate-limited tests

### Step 7: Cleanup — Drop Old Tables & Remove Old Code (Day 7 - 0.5 day)
- [ ] Database Migration Phase B: remove old table definitions from schema.ts, generate DROP migration
- [ ] Remove old domain files (see Section 1.3.1 for complete list)
- [ ] Remove old OpenAPI registries (userRegistry, tagRegistry) from `openAPIDocumentGenerator.ts`
- [ ] Verify app starts and all tests pass without old code
- [ ] Update `package.json` scripts if needed

---

## Phase 6: Environment Configuration

### New Environment Variables

```bash
# .env.template additions

# GitHub Configuration (single org mode)
GITHUB_ORG_NAME=your-org-name          # Required: GitHub organization name
GITHUB_TOKEN=ghp_xxxxxxxxxxxx          # Required: GitHub PAT with repo scope

# Sync Configuration
SYNC_CRON="0 * * * *"                  # Optional: Cron schedule (default: hourly)
SYNC_CONCURRENCY=5                      # Optional: Parallel repo processing limit
SYNC_ENABLED=true                       # Optional: Enable/disable background sync

# Existing (keep as-is)
DB_HOST=localhost
DB_PORT=9099
DB_NAME=github_stats
DB_USER=postgres
DB_PASSWORD=your-password
ADMIN_API_KEY=your-admin-key
SESSION_SECRET=your-session-secret
```

### Kubernetes Secret Mapping (Example)

```yaml
# k8s/deployment.yaml (example)
env:
  - name: GITHUB_TOKEN
    valueFrom:
      secretKeyRef:
        name: github-stats-secrets
        key: github-token
  - name: GITHUB_ORG_NAME
    valueFrom:
      configMapKeyRef:
        name: github-stats-config
        key: github-org-name
```

---

## What Gets Reused vs Rebuilt

### Reused Infrastructure (~25-30% by code volume)
- Express server setup (`server.ts` — partially, routing changes needed)
- Drizzle ORM configuration (`db/index.ts`)
- EJS template engine + layouts (layout structure, not content)
- Admin session authentication (`adminDashboardAuth.ts`, `sessionConfig.ts`)
- Tailwind CSS styling (CDN setup)
- Chart.js integration (CDN setup, not chart configs)
- Helmet security config (`helmetConfig.ts`)
- Rate limiting middleware (for HTTP requests)
- Error handling patterns (`errorHandler.ts`)
- CSRF protection (`csrfProtection.ts`)

> **Note**: The reused pieces are boilerplate/infrastructure. All domain code (routes, services, views, schema) requires complete rewrites — which is the bulk of the codebase by volume.

### Rebuilt Domain Layer (~70-75% by code volume)
- Database schema (complete replacement)
- API routes (new endpoints — statsRouter, repoRouter, contributorService)
- Service layer (new business logic — StatsService, SyncService, GitHubApiClient)
- Dashboard views and EJS templates (new charts, filters, summary cards)
- Admin panel functionality (repo/tag management vs user management)
- Old domain files to remove (userRouter, userController, tagRouter, tagService, apiKeyAuth, etc.)

---

## Risk Mitigation

| Risk | Mitigation |
|------|------------|
| GitHub API rate limits | **Exponential backoff retry with jitter** (3 retries), rate limit check before sync |
| Large organizations with many repos | Configurable concurrency, pagination, background processing, **incremental sync**, **batch upserts** |
| Sync job failures | Per-repo status tracking, error logging, manual retry capability |
| Overlapping sync runs | **Transaction-scoped advisory lock** (`pg_try_advisory_xact_lock`) — safe with connection pools |
| Missing contributor stats (202) | Track `computing` status, retry on next sync cycle (max 3 retries per repo, **reset on success**) |
| 10k+ commit limitation | Log warning with raw data; admins flag repos manually via admin UI |
| Weekly vs daily data mismatch | Use `weekly_stats` table, display weekly charts |
| Archived/forked repos wasting API calls | **Filter out by default**, admin toggle to include |
| Bot commits inflating stats | Future enhancement: add `excludeBots` filter option |
| Sync running too long | **45-minute timeout warning** logged; admin can investigate |
| Advisory lock leak | Transaction-scoped locks auto-release on transaction end (no manual release needed) |

---

## Future Enhancements (Not in MVP)

1. **Advanced Rate Limiting**: Add `@octokit/plugin-throttling` for automatic proactive throttling
2. **Multi-Organization Support**: Add `organizations` table if needed
3. **Bot Filtering**: Exclude Dependabot, GitHub Actions from stats
4. **Webhook Integration**: Real-time updates instead of polling
5. **Historical Backfill**: Option to fetch full history on first sync
6. **Export Features**: CSV/JSON export of stats
7. **Daily Approximation**: Interpolate weekly data into daily estimates for finer granularity charts

---

## Testing Strategy

> **Note**: Per CLAUDE.md guidelines, **do NOT mock the database**. Use real database connections.

### Unit Tests
| Component | Test Approach | Mock Strategy |
|-----------|---------------|---------------|
| `GitHubApiClient` | Use recorded responses (VCR pattern) | Mock Octokit HTTP layer |
| `withRetry` utility | Test retry logic with fake timers | No mocks needed |
| Schema types | Type-only validation | None |

### Integration Tests
| Component | Test Approach |
|-----------|---------------|
| `StatsService` | Real test database, seed data, rollback transactions |
| `GitHubSyncService` | Real database + mocked GitHub API responses |
| Sync job locking | Spawn multiple test processes, verify only one acquires lock |

### E2E Tests
| Scenario | Test Approach |
|----------|---------------|
| Full sync flow | Use GitHub test organization with few repos |
| Dashboard filters | Playwright/Cypress against test server |
| Admin operations | Session-based tests with CSRF tokens |

### Test Data Seeding
```typescript
// tests/fixtures/seedTestData.ts
export async function seedWeeklyStats(db: Database) {
  // Insert test repos, contributors, and weekly stats
  // Use date-fns to generate realistic week-start dates
}
```

### CI/CD Considerations
- Rate-limited GitHub API tests run **nightly only** (not on every PR)
- Database integration tests use **test transactions** that rollback
- Parallel test execution safe due to advisory lock testing

---

## Success Criteria

- [ ] Dashboard shows lines added/removed **per week**
- [ ] Filters work: contributor, repository, category tags, time period
- [ ] Sync job runs automatically and incrementally
- [ ] Admin can manage repos and assign category tags
- [ ] Weekly time granularity matches GitHub API data
- [ ] Admin can view sync status and trigger manual sync
- [ ] Graceful handling of GitHub API errors (rate limits, 202, 10k+ repos)
- [ ] Multi-replica sync safety via advisory locks

---

## Dependencies to Add

```bash
pnpm add @octokit/rest node-cron
pnpm add -D @types/node-cron
```

---

## API Endpoints Summary

### Public Dashboard
| Method | Path | Description |
|--------|------|-------------|
| GET | `/` | Redirect to dashboard |
| GET | `/dashboard` | Main dashboard view |

### Stats API
| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/stats` | Get stats with filters |
| GET | `/api/stats/contributors` | List contributors |
| GET | `/api/stats/repos` | List repositories |

### Admin API (session-protected)
| Method | Path | Description |
|--------|------|-------------|
| GET | `/dashboard/admin` | Admin dashboard |
| GET | `/dashboard/admin/repos` | Repo management |
| POST | `/dashboard/admin/repos/:id/tags` | Add tag to repo (CSRF protected) |
| DELETE | `/dashboard/admin/repos/:id/tags/:tagId` | Remove tag by ID (avoids URL issues with special chars like C++, .NET) |
| POST | `/dashboard/admin/sync` | Trigger manual sync (CSRF protected, returns 202 Accepted) |
| GET | `/dashboard/admin/sync/status` | Get sync status |

---

## CORS Configuration

Add to `src/server.ts` following existing patterns:

```typescript
// Stats API - public read access
app.use("/api/stats", cors(publicCorsOptions), statsRouter);

// Admin repos API - session protected (matches /dashboard/admin/repos path from API Endpoints)
app.use("/dashboard/admin/repos", cors(adminCorsOptions), repoRouter);
```
