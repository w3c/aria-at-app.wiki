# ARIA-AT App

## Environments

### Development

To run the app locally, follow the instructions in the [local development docs](https://github.com/w3c/aria-at-app/blob/develop/docs/local-development.md). The latest version of the app is on the [`develop`](https://github.com/w3c/aria-at-app/tree/develop) branch. 

### Sandbox

URL: [aria-at-app-sandbox.bocoup.com](https://aria-at-app-sandbox.bocoup.com)

The sandbox environment is a hosted version of the [`develop`](https://github.com/w3c/aria-at-app/tree/develop) branch. The sandbox has no uptime guarantees and is deployed on a best-effort basis. Data may be deleted at any time in the sandbox environment.

More information on the [Sandbox Environment](https://github.com/w3c/aria-at-app/wiki/Sandbox-Environment) page.

### Staging

URL: [aria-at-staging.w3.org](https://aria-at-staging.w3.org)

The staging environment is a hosted version of the [`main`](https://github.com/w3c/aria-at-app/tree/main) branch. New releases are deployed to staging after testing, QA, and community group consensus. Data may be deleted at any time in the staging environment.

### Production

- URL: [aria-at.w3.org](https://aria-at.w3.org)

New releases are deployed to production after they are tested in the identical staging environment.

## Roles

The admin role is controlled by GitHub team membership. The tester role is controlled by a allowlist in the root of the project directory, [`testers.txt`](https://github.com/w3c/aria-at-app/blob/develop/testers.txt). Please contact seth@bocoup.com for role and authentication issues.

### Tester

A tester has permission to review and run test plans in the test queue and save test results.

### Admin

An admin has elevated permissions to add and remove test plans from the test queue and public test reports.

## Incident Reports

- [2024-03-14 - system failed to automatically renew its own SSL certificate](https://github.com/w3c/aria-at-app/wiki/2024-03-14-ssl-certificate-renewal)
- [2024-03-23 - Intermittent API errors](https://github.com/w3c/aria-at-app/wiki/2024%E2%80%9003%E2%80%9023-%E2%80%90-Intermittent-API-Errors)
- [2025-08-14 - Invalid Data in Production Database](https://github.com/w3c/aria-at-app/wiki/2025%E2%80%9008%E2%80%9014-Invalid-Data-in-Production-Database)
