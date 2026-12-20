# Quantum Cache

In-memory query cache for the Nova platform.

## Summary
Caches hot query results for short-lived reuse.

## Rollback
Set `CACHE_MODE=bypass` and redeploy the service.

## Notes
Cache entries expire after 60 seconds.
