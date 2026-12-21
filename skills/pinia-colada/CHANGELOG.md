# Changelog

Versions here track this skill's own content (instructions and references), not the `@pinia/colada` package version. See the [README](README.md#version) for which line this skill was last verified against.

## 1.1.1 - 2026-12-21

Re-verified against `@pinia/colada` 2.0.3. 2.0.2–2.0.3 are bug fixes and an internal performance change with no instruction change: infinite-query refetches all pages after a failed fetch (2.0.2), `Entry.active` follows `enabled`, and the infinite-query bundle shrinks by ~40% (2.0.3).

## 1.1.0 - 2026-12-08

Re-verified against `@pinia/colada` 2.0.1. 2.0.0 is a breaking line: `invalidateQueries()` no longer rejects when a refetch fails, so errors stay on each entry's state rather than propagating to the caller. New coverage: `streamedQuery()` and `streamedMutation()` for chunked responses; mutation context `signal` and `mutationCache`, with `mutationCache.cancel(entry)`; the dev-only `PINIA_COLADA_R0011` nested-`defineQuery()` warning; the query context's new `queryCache`; and the v2 Vite-plugin devtools setup. Corrected the invalidation-vs-cancellation wording: invalidation also cancels pending requests, while `cancelQueries` aborts without refetching. 2.0.1 is a bug fix (tracking each `useQuery()` call separately) with no instruction change.

## 1.0.5 - 2026-11-05

Re-verified against `@pinia/colada` 1.4.9. The release is a single bug fix: since 1.2.0, when the last consumer of a query unmounted, the in-flight fetch was aborted only while the entry had no data yet, so a refetch of cached data or a streaming query that publishes chunks kept running after unmount (leaking open streams). [queries.md](references/queries.md) now lists the third abort condition for the `signal`: the last consumer unmounts while the query function is still running, regardless of published data (1.4.9 behavior).

## 1.0.4 - 2026-10-20

Re-verified against `@pinia/colada` 1.4.8. The release is bug fixes only: stale GC keeps replacement entries, and `defineQuery` stores ensured-state and scope refcounts per query cache so one SSR request cannot leak into another. [integrations.md](references/integrations.md) already says not to share a query cache across requests, so no instruction changed.

## 1.0.3 - 2026-10-07

Re-verified against `@pinia/colada` 1.4.7 and https://pinia-colada.esm.dev/llms.txt.

- `PINIA_COLADA_R0010` (1.4.7): removing an active query entry is unsupported. Invalidate instead of `queryCache.remove()` while a consumer is still mounted.
- Query-hooks `onError` runs for a failed fetch. A cancelled fetch skips it (1.4.6).
- Auto-refetch `true` schedules from a finite `staleTime`. `Infinity` does not schedule (`@pinia/colada-plugin-auto-refetch` 0.2.7).

`defineQuery` key-tracking and garbage-collection fixes in 1.4.6–1.4.7 do not change the instructions.

## 1.0.2 - 2026-09-21

Re-verified against `@pinia/colada` 1.4.5 and https://pinia-colada.esm.dev/llms.txt. The 1.4.3-1.4.5 range is bug fixes only (stale-entry serialization/hydration, `queryStore.get` entry typing, initial-mutation variables), so no skill content changed. This release is a metadata refresh.

## 1.0.1 - 2026-08-23

Docs-backed refresh against `@pinia/colada` 1.4.2 and https://pinia-colada.esm.dev/llms.txt.

- Name query-context `signal: AbortSignal` and distinguish cancellation from invalidation.
- Record that refetch failure keeps previous `data`; `mutate()` swallows, `mutateAsync()` rethrows.
- Core `refetchOnWindowFocus` / `refetchOnReconnect` / `refetchOnMount` (auto-refetch plugin is interval-only); SSR-only `PiniaColadaSSRNoGc`.
- Sharpen SKILL.md implement rules; add `/pinia-colada` trigger.

Won't add: community plugin directory; a seventh "error handling" reference (the pieces live in queries, plugins, and troubleshooting).

## 1.0.0 - 2026-08-22

Initial versioned release. Covers queries, cache and mutations, Vue/Nuxt integrations, plugins and persistence, TanStack Vue Query migration, and troubleshooting. Verified against `@pinia/colada` 1.4.2.
