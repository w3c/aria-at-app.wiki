# ARIA-AT App

## Environments

### Development

To run the app locally, follow the instructions in the [local development docs](https://github.com/w3c/aria-at-app/blob/develop/docs/local-development.md). The latest version of the app is on the [`develop`](https://github.com/w3c/aria-at-app/tree/develop) branch. 

### Sandbox

URL: [aria-at-app-sandbox.bocoup.com](https://aria-at-app-sandbox.bocoup.com)

The sandbox environment is a hosted version of the [`develop`](https://github.com/w3c/aria-at-app/tree/develop) branch. The sandbox has no uptime guarantees and is deployed on a best-effort basis. Data may be deleted at any time in the sandbox environment.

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

# Getting Started

1. Create a GitHub account if you do not yet have one.
1. Make sure you are on the Admin GitHub team or the tester [allowlist](https://github.com/w3c/aria-at-app/blob/develop/testers.txt), or mock your role in the development and sandbox environments by [adding a special query parameter](https://github.com/w3c/aria-at-app/blob/develop/docs/local-development.md#signing-in-as-a-tester-andor-admin), e.g. [aria-at-app-sandbox.bocoup.com/?fakeRole=admin](https://aria-at-app-sandbox.bocoup.com/?fakeRole=admin)
1. Sign in to the app by authorizing with your GitHub account.
1. Go to the Test Queue and browse the current entries or add a new one by clicking the "Add a Test Plan to the Queue" button to open the new Test Plan modal. 
1. Enter the AT and Browser that you want to test and select a Test Plan and Test Plan version. Click "Add."
1. Find the new Test Plan in the Test Queue under a header corresponding to the chosen AT and Browser.
1. In the table row corresponding to the new Test Plan, assign yourself as a tester in the Tester column.
1. Test the new capability to delete a Test Plan by clicking the "Remove" button in the Actions column. 
1. More instructions to follow, as additional functionality is added to the Sandbox environment...

