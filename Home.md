First, follow all the instructions in the [local development docs](https://github.com/bocoup/aria-at-report/blob/main/docs/Local%20Development.md).

Signing up for the first time.
- Make sure you are on the Admin team: https://github.com/orgs/bocoup/teams/aria-at-report-admin/members
    - If you want to test what it is like to be a test, remove yourself from the admin team and add yourself to the [tester team](https://github.com/orgs/bocoup/teams/aria-at-report-testers/members), then sign out of the application and sign back in. At every sign in, your roles will be updated.

Using the application:
- Go to the settings page and select all ATs and click "save"
- Go to the test cycle management page, and click "initiate".
- On the initiate test cycle page that you are now on, give the cycle a name and choose "git commit of test" for the commit you just imported (in case you imported more than one).
- Fill in the assistive technology row (select NVDA for assistive technology, voiceover tests are currently broken)
- Assign yourself as a test to a run by checking the run and selecting yourself from the drop down
- Click Initiate cycle
- Go to the "test queue" from the top nav
- Click "contribute tests" on the row with your test cycle
- Now click the design pattern name, which should be a link. If not, and you don't see the option to "assign yourself", then there is a bug. click the link.
- Now you should see a test run!


