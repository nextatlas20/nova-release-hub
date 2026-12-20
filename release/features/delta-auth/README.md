# Delta Auth

Session token exchange for service-to-service calls.

## Summary
Issues short-lived tokens for internal services.

## Rollback
Restore the previous token issuer with `AUTH_ISSUER=v1` and redeploy.

## Notes
Tokens are valid for 15 minutes.
