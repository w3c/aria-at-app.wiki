# ARIA-AT App Database Implementation

_Last Edited: January 22, 2024_

_This document describes the current state of the ARIA-AT App’s database, as at the last edited date. This includes information on the entities, their columns, relationships and any other relevant information or considerations._

_The most recent changes are based on discussions around [ARIA-AT App Update Proposal V2](https://github.com/w3c/aria-at-app/wiki/ARIA-AT-App-Database-Update-Proposal-V2)._
## Relevant Links:

- [Working Mode (WM)](https://github.com/w3c/aria-at/wiki/Working-Mode)
	- [Glossary](https://github.com/w3c/aria-at/wiki/Glossary)
- [Test Format Definition V2](https://github.com/w3c/aria-at/wiki/Test-Format-Definition-V2)

## Entity Relationship Diagram

![ARIA-AT-App Database Diagram. Details on the entities and relationships follow this image.](https://github.com/w3c/aria-at-app/assets/7191577/d8825e03-f5ab-4ecf-a374-f4bba2d13f62)

## Entities

### At

Stores data on assistive technologies being referenced in the application.

**Columns**

<table>
  <tr>
    <th>id (int) - PK</th>
    <td>Auto incrementing identifier</td>
  </tr>
  <tr>
    <th>name (text)</th>
    <td>Name of assistive technology</td>
  </tr>
</table>

### AtMode

Stores data on assistive technology modes.

**Columns**

<table>
  <tr>
    <th>atId (int) - PK FK</th>
    <td>Foreign key identifier for an assistive technology (<a href="#At">At</a>.id)</td>
  </tr>
  <tr>
    <th>name (text) - PK</th>
    <td>Name of the assistive technology’s mode</td>
  </tr>
  <tr>
    <th>screenText (text)</th>
    <td>Content to be displayed for the assistive technology's mode; sourced from <a href="https://github.com/w3c/aria-at/wiki/Test-Format-Definition-V2#settings">AT_KEY-commands.csv > settings</a></td>
  </tr>
  <tr>
    <th>instructions (text[])</th>
    <td>Collection of instructions to be displayed for the assistive technology's mode; sourced from <a href="https://github.com/w3c/aria-at/wiki/Test-Format-Definition-V2#settings">AT_KEY-commands.csv > instructions</a></td>
  </tr>
</table>

### AtVersion

Stores data on assistive technology versions.

**Columns**

<table>
  <tr>
    <th>id (int) - PK</th>
    <td>Auto incrementing identifier</td>
  </tr>
  <tr>
    <th>name (text)</th>
    <td>Name of the assistive technology’s version</td>
  </tr>
  <tr>
    <th>releasedAt (timestamp)</th>
    <td>Timestamp of when the browser version as released</td>
  </tr>
  <tr>
    <th>atId (int) - FK</th>
    <td>Foreign key identifier for an assistive technology (<a href="#At">At</a>.id)</td>
  </tr>
</table>

### Browser

Stores data on browsers being referenced in the application.

**Columns**

<table>
  <tr>
    <th>id (int) - PK</th>
    <td>Auto incrementing identifier</td>
  </tr>
  <tr>
    <th>name (text)</th>
    <td>Name of browser</td>
  </tr>
</table>

### BrowserVersion

Stores data on browser versions.

**Columns**

<table>
  <tr>
    <th>id (int) - PK</th>
    <td>Auto incrementing identifier</td>
  </tr>
  <tr>
    <th>name (text)</th>
    <td>Name of the browser’s version</td>
  </tr>
  <tr>
    <th>browserId (int) - FK</th>
    <td>Foreign key identifier for a browser (<a href="#Browser">Browser</a>.id)</td>
  </tr>
</table>

### Role

Stores data on the user roles being used in the system

**Columns**

<table>
  <tr>
    <th>name (text) - PK</th>
    <td>Name of the role</td>
  </tr>
</table>

### TestPlan

Stores up to date information on a Test Plan. Do note that even though the name here represents what the WM calls a test plan, it isn’t the same. This is more synonymous with the references.csv as pulled from [the w3c/aria-at/tests/PATTERN/data/references.csv folder](https://github.com/w3c/aria-at/tree/master/tests). 

This represents a source of truth for what is the most up to date references for a Test Plan’s name and information in the application. It should dramatically reduce the need to derive test plan information unnecessarily during queries.

**Columns**

<table>
  <tr>
    <th>id (int) - PK</th>
    <td>Auto incrementing identifier</td>
  </tr>
  <tr>
    <th>title (text)</th>
    <td>The most recent title found for the test plan. This comes from the tests’ references.csv file</td>
  </tr>
  <tr>
    <th>directory (text)</th>
    <td>The most recent identifier name found for the test plan. This comes from the tests’ directory’s names</td>
  </tr>
</table>

### TestPlanReport

Stores data on test plan reports in the system, which is primarily used to indicate the overall state of an individual report covering a unique combination of a [Test Plan Version](#TestPlanVersion) and its associated [At](#At) and [Browser](#Browser). A derived collection of TestPlanReports is what can be best considered as the WM's definition of a [Test Plan](https://github.com/w3c/aria-at/wiki/Glossary#test-plan).

**Columns**

<table>
  <tr>
    <th>id (int) - PK</th>
    <td>Auto incrementing identifier</td>
  </tr>
  <tr>
    <th>testPlanVersionId (int) - FK</th>
    <td>Foreign key identifier for a Test Plan Version (<a href="#TestPlanVersion">TestPlanVersion</a>.id)</td>
  </tr>
  <tr>
    <th>atId (int) - FK</th>
    <td>Foreign key identifier for an assistive technology (<a href="#At">At</a>.id)</td>
  </tr>
  <tr>
    <th>browserId (int) - FK</th>
    <td>Foreign key identifier for a browser (<a href="#Browser">Browser</a>.id)</td>
  </tr>
  <tr>
    <th>vendorReviewStatus (text)</th>
    <td>An enumerated field which should only take IN_PROGRESS and READY, which represents a state of “readiness” when a test plan report can be reviewed if the <a href="#TestPlanVersion">TestPlanVersion</a>.phase is CANDIDATE</td>
  </tr>
  <tr>
    <th>metrics (json)</th>
    <td>An object holding calculated data such as, but not limited to the number of tests, the number of conflicts, the number of tests failed, passed, and more for the test plan report. Used for display purposes when applicable, to guarantee a faster page load</td>
  </tr>
  <tr>
    <th>createdAt (timestamp)</th>
    <td>The time the test plan report was created (added to the <a href="https://aria-at.w3.org/test-queue">Test Queue</a>)</td>
  </tr>
  <tr>
    <th>markedFinalAt (timestamp)</th>
    <td>The time the test plan report was marked as being able to be included in any final reports for the associated Test Plan Version</td>
  </tr>
</table>

### TestPlanRun

Stores data on the recorded test results of a specific <a href="#User">User</a>, for an assigned <a href="#TestPlanReport">TestPlanReport</a>.

**Columns**

<table>
  <tr>
    <th>id (int) - PK</th>
    <td>Auto incrementing identifier</td>
  </tr>
  <tr>
    <th>testerUserId (int) - FK</th>
    <td>Foreign key identifier for a user running this test plan run (<a href="#User">User</a>.id)</td>
  </tr>
  <tr>
    <th>testPlanReportId (int) - FK</th>
    <td>Foreign key identifier for the test plan report (<a href="#TestPlanReport">TestPlanReport</a>.id) this run is attached to</td>
  </tr>
  <tr>
    <th>testResults (json)</th>
    <td>An object holding the collection of test run results which have been persisted by the user’s actions, such as navigating through a Test Run page or submitted a result</td>
  </tr>
</table>

### TestPlanVersion

Used to capture a snapshot of the [w3c/aria-at/tests](https://github.com/w3c/aria-at/tree/master/tests) at a given time. The data is separated by each defined pattern (alert, checkbox, etc).

**Columns**

<table>
  <tr>
    <th>id (int) - PK</th>
    <td>Auto incrementing identifier</td>
  </tr>
  <tr>
    <th>testPlanId (int) - FK</th>
    <td>Foreign key identifier for the test plan (<a href="#TestPlan">TestPlan</a>)</td>
  </tr>
  <tr>
    <th>phase (text)</th>
    <td>An enumerated field which should only take RD, DRAFT, CANDIDATE, RECOMMENDED and DEPRECATED which represents different phases a test plan version can be</td>
  </tr>
  <tr>
    <th>gitSha (text)</th>
    <td>The git sha of the default branch when the information of the test(s) was pulled from <a href="https://github.com/w3c/aria-at">w3c/aria-at</a></td>
  </tr>
  <tr>
    <th>gitMessage (text)</th>
    <td>The git message of the default branch when the information of the test(s) was pulled from <a href="https://github.com/w3c/aria-at">w3c/aria-at</a></td>
  </tr>
  <tr>
    <th>testPageUrl (text)</th>
    <td>Generated url for the tests found in the <a href="https://github.com/w3c/aria-at/tree/master/tests">w3c/aria-at/tests/*pattern*/reference</a> folder. The application opens this link through a proxy when needing to view a test from the application (such as with the Open Test button found on the Test Run page)</td>
  </tr>
  <tr>
    <th>hashedTests (text)</th>
    <td>Used to uniquely identify tests for a Test Plan Version. A huge benefit of this is not having to capture every test plan unnecessarily with no change, when a new "version" of the tests are imported.</td>
  </tr>
   <tr>
    <th>versionString (text)</th>
    <td>Used to uniquely identify versions of a Test Plan Version for display purposes in the format of YYYY.MM.DD once they are imported. If multiple versions are imported on the same day, the subsequent will be appended with '-x', such that the x represents the order in which that specific version was imported for that day. eg. '2024.01.22, 2024.01.22-1'</td>
  </tr>
  <tr>
    <th>tests (json)</th>
    <td>An object containing information on all tests related to the test plan version for the referenced pattern</td>
  </tr>
  <tr>
    <th>metadata (json)</th>
    <td>An object containing information with other miscellaneous data found in the references.csv, along with which version of the test format is being used</td>
  </tr>
  <tr>
    <th>updatedAt (timestamp)</th>
    <td>Time when the test plan version was imported. This can also be thought of as having the Research and Development phase being completed (RD)</td>
  </tr>
  <tr>
    <th>draftPhaseReachedAt (timestamp)</th>
    <td>Time when the test plan version was promoted to DRAFT (moved to the <a href="https://aria-at.w3.org/test-queue">Test Queue</a>)</td>
  </tr>
  <tr>
    <th>candidatePhaseReachedAt (timestamp)</th>
    <td>The time the test plan version was promoted to CANDIDATE</td>
  </tr>
  <tr>
    <th>recommendedPhaseTargetDate (timestamp)</th>
    <td>The time the test plan version should be promoted to RECOMMENDED. This is calculated based on the candidatePhaseReachedAt and <a href="https://github.com/w3c/aria-at/wiki/Working-Mode#candidate-test-plan-review">the 180 days described in the WM for the recommended time the Test Plan should remain in the CANDIDATE phase</a>. This value can be manually updated</td>
  </tr>
  <tr>
    <th>recommendedPhaseReachedAt (timestamp)</th>
    <td>The time the test plan version was promoted to RECOMMENDED</td>
  </tr>
  <tr>
  <tr>
    <th>deprecatedAt (timestamp)</th>
    <td>The time the test plan version was set to DEPRECATED</td>
  </tr>
  <tr>
</table>

### User

Data on users which are allowed to sign into the application.

**Columns**

<table>
  <tr>
    <th>id (int) - PK</th>
    <td>Auto incrementing identifier</td>
  </tr>
  <tr>
    <th>username (text)</th>
    <td>Name of user (GitHub handle)</td>
  </tr>
  <tr>
    <th>createdAt (timestamp)</th>
    <td>Time when the user was created</td>
  </tr>
  <tr>
    <th>updatedAt (timestamp)</th>
    <td>Time when the user was last updated</td>
  </tr>
</table>

### UserRoles

Used to support a many-to-many relationship between users and roles. Users can have multiple roles.

**Columns**

<table>
  <tr>
    <th>userId (int) - PK FK</th>
    <td>Foreign key identifier for a user (<a href="#User">User</a>.id)</td>
  </tr>
  <tr>
    <th>roleName (text) - PK FK</th>
    <td>Foreign key identifier for a role (<a href="#Role">Role</a>.id)</td>
  </tr>
</table>

## Relationships

### At

- One-to-many with AtMode
- One-to-many with AtVersion
- One-to-many with TestPlanReport

### AtMode

- Many-to-one with At

### AtVersion

- Many-to-one with At

### Browser

- One-to-many with BrowserVersion
- One-to-many with TestPlanReport

### BrowserVersion

- Many-to-one with Browser

### Role

- One-to-many with UserRoles

### TestPlan

- One-to-many with TestPlanVersion

### TestPlanReport

- Many-to-one with At
- Many-to-one with Browser
- One-to-many with TestPlanRun
- Many-to-one with TestPlanVersion

### TestPlanRun

- Many-to-one with TestPlanReport
- Many-to-one with User

### TestPlanVersion

- Many-to-one with TestPlan
- One-to-many with TestPlanVersion

### User

- One-to-many with TestPlanRun
- One-to-many with UserRoles

### UserRoles

- Many-to-one with Role
- Many-to-one with User