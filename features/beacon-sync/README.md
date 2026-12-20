# Beacon Sync

Synchronises tenant configuration from the control plane.

## Summary
Polls the control plane every 30 seconds.

## Rollback
Disable the sync worker with `BEACON_SYNC_ENABLED=false` and redeploy.

## Notes
Requires the control-plane credentials.
