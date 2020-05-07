Instructions for local work, "stop gap" solution:

First, follow all the instructions in the [local development docs](https://github.com/bocoup/aria-at-report/blob/main/docs/Local%20Development.md).

SIGNING UP FOR THE FIRST TIME:
- Make sure you are on the Admin team: https://github.com/orgs/bocoup/teams/aria-at-report-admin/members
    - If you want to test what it is like to be a test, remove yourself from the admin team and add yourself to the tester team (note, admins can do anything a tester can and more): https://github.com/orgs/bocoup/teams/aria-at-report-testers/members
- After you get your server running for the first time, you will have to click the "sign up" button and approve the github app, THEN the "log out button", THEN the "log in" button to see all functionalities.

ACTUALLY RUNNING TESTS:
- Run: `yarn db-import-tests:dev -c aaa5786c129546e5e881201183c4dcb6432176c4`
    - This puts test metadata in the databsae
- Make a directory called "aria-at-tests" next to the "aria-at-report" repository, and go into in. Then run:
    - `git clone git@github.com:w3c/aria-at.git aaa5786c129546e5e881201183c4dcb6432176c4`
    - `cd aaa5786c129546e5e881201183c4dcb6432176c4`
    - `git reset --hard aaa5786c129546e5e881201183c4dcb6432176c4`
- Go to the settings page and select all ATs and click "save"
- Go to the test cycle management page, and initiate a test cycle using the test version with the commit you just imported above. Add runs and assign yourself. Note, at this commit you imported in previous steps, all "VoiceOver macOS" tests are broken. Click "initiate cycle".
- Go to the "test queue" page, click the cycle you initiate, then click the name of a design pattern, and you should see a test run!

