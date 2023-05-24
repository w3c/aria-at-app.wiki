# ARIA-AT App Database Implementation

_Last Edited: May 24, 2023_

_This document describes the current state of the ARIA-AT App’s database, as at the last edited date. This includes information on the entities, their columns, relationships and any other relevant information or considerations._

## Relevant Links:

- [Working Mode (WM)](https://github.com/w3c/aria-at/wiki/Working-Mode)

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

### TestPlanReport

Stores data on test plan reports in the system, which is primarily used to indicate the overall state of an individual report covering a unique combination of a [Test Plan Version](https://docs.google.com/document/d/151x2eQoiRN1qiJz9UevknXIAizv8jhv0-h-vU3nSTos/edit#heading=h.9lysc6rpx0jn) and its associated [At](https://docs.google.com/document/d/151x2eQoiRN1qiJz9UevknXIAizv8jhv0-h-vU3nSTos/edit#heading=h.mkjrntjv36of) and [Browser](https://docs.google.com/document/d/151x2eQoiRN1qiJz9UevknXIAizv8jhv0-h-vU3nSTos/edit#heading=h.hzzubc2ka0ej).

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
    <th>status (text)</th>
    <td>An enumerated field which should only take DRAFT, CANDIDATE and RECOMMENDED, which represents different phases a test plan report can be in</td>
  </tr>
  <tr>
    <th>vendorReviewStatus (text)</th>
    <td>An enumerated field which should only take IN_PROGRESS and READY, which represents a state of “readiness” when a test plan report has a CANDIDATE status</td>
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
    <th>candidateStatusReachedAt (timestamp)</th>
    <td>The time the test plan report was promoted to CANDIDATE</td>
  </tr>
  <tr>
    <th>recommendedStatusTargetDate (timestamp)</th>
    <td>The time the test plan report should be promoted to RECOMMENDED. This is a calculated time based on the candidateStatusReachedAt column and <a href="https://github.com/w3c/aria-at/wiki/Working-Mode#candidate-test-plan-review">the 180 days described in the WM for the recommended time the Test Plan should remain in the CANDIDATE phase</a>. This value can be manually updated</td>
  </tr>
  <tr>
    <th>recommendedStatusReachedAt (timestamp)</th>
    <td>The time the test plan report was promoted to RECOMMENDED</td>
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
    <th>title (text)</th>
    <td>Title of the test plan version; retrieved from the references.csv files in <a href="https://github.com/w3c/aria-at/tree/master/tests">w3c/aria-at/tests/*pattern*/data</a></td>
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
    <th>directory (text)</th>
    <td>The identifier of the pattern when last pulled from <a href="https://github.com/w3c/aria-at">w3c/aria-at</a>; based on the folder names found in the <a href="https://github.com/w3c/aria-at/tree/master/tests">/tests folder</a></td>
  </tr>
  <tr>
    <th>testPageUrl (text)</th>
    <td>Generated url for the tests found in the <a href="https://github.com/w3c/aria-at/tree/master/tests">w3c/aria-at/tests/*pattern*/reference</a> folder. The application opens this link through a proxy when needing to view a test from the application (such as with the Open Test button found on the Test Run page)</td>
  </tr>
  <tr>
    <th>tests (json)</th>
    <td>An object containing information on all tests related to the test plan version for the referenced pattern</td>
  </tr>
  <tr>
    <th>metadata (json)</th>
    <td>An object containing information with other miscellaneous data found in the references.csv</td>
  </tr>
  <tr>
    <th>updatedAt (timestamp)</th>
    <td>Time when the test plan version was imported</td>
  </tr>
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

### TestPlanReport

- Many-to-one with At
- Many-to-one with Browser
- One-to-many with TestPlanRun
- Many-to-one with TestPlanVersion

### TestPlanRun

- Many-to-one with TestPlanReport
- Many-to-one with User

### TestPlanVersion

- One-to-many with TestPlanVersion

### User

- One-to-many with TestPlanRun
- One-to-many with UserRoles

### UserRoles

- Many-to-one with Role
- Many-to-one with User