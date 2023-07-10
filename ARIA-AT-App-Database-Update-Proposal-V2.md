# ARIA-AT App Database Update Proposal V2

_Last Edited: July 10, 2023_

_This document describes proposal on a future implementation of the ARIA-AT App’s database, as at the last edited date. This includes information on the entities, their columns, relationships and any other relevant information or considerations._

## Relevant Links:

- [Working Mode (WM)](https://github.com/w3c/aria-at/wiki/Working-Mode)
  - [Glossary](https://github.com/w3c/aria-at/wiki/Glossary)
- [Current Database Implementation](https://github.com/w3c/aria-at-app/wiki/ARIA-AT-App-Current-Database-Implementation)

Generally, the structure of the database remains the same with what has been described in [the current database implementation document](https://github.com/w3c/aria-at-app/wiki/ARIA-AT-App-Current-Database-Implementation). What's mainly being targeted here is to solve how to have a more manageable way to move a defined [Test Plan](https://github.com/w3c/aria-at/wiki/Glossary#test-plan) as the WM describes it. Other benefits of this might be allowing us to have more confidence in the reproducibility of displaying historic data when needed, and to move data to better defined tables, which should better enable the possibility of table extensions in the future, if needed.

**Note that some aspects of this proposal are already underway to ensure that [#518](https://github.com/w3c/aria-at-app/issues/518) and [#648](https://github.com/w3c/aria-at-app/issues/648) is not blocked once it has been approved. But these pieces of work are still in review and up for discussion.**

## Entity Relationship Diagram

![ARIA-AT-App Database Proposal Diagram. Details on the entities, relationships and notes follow this image](https://github.com/w3c/aria-at-app/assets/7191577/d45365f6-e8a6-4e1e-99c5-9988dd2042dc)

## Changes to Entities

### TestPlan

This is a newly added table. Do note that even though the name here represents what the WM calls a test plan, it isn’t the same. This is more synonymous with an example as pulled from [the w3c/aria-at/tests folder](https://github.com/w3c/aria-at/tree/master/tests). This represents a source of truth for what is the most up to date references for a Test Plan’s name and information in the application. It should dramatically reduce the need to derive test plan information unnecessarily during queries.

We’ve gone along with this name because of the context within the database and our current naming scheme. Other possible names would have been _Example_, _Directory_, _Pattern_ or similar, but there may be additional utility to this table and the chance of it being extended further is possible. Additionally, when discussing a test plan in a public space, we don't expect it to be explicitly focused on this particular table.

Current issues that would benefit from this change include, but are not limited to [w3c/aria-at-app#580](https://github.com/w3c/aria-at-app/issues/580) and [w3c/aria-at-app#581](https://github.com/w3c/aria-at-app/issues/581). This change is currently under review in [w3c/aria-at-app#620](https://github.com/w3c/aria-at-app/pull/620).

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

The following columns have been removed from this table:

- status (text)
- candidateStatusReachedAt (timestamp)
- recommendedStatusTargetDate (timestamp)
- recommendedStatusReachedAt (timestamp)

These have been moved to the [TestPlanVersion](#TestPlanVersion) table. It is more logical to have it there as those attributes would apply to an entire Test Plan Version.

The following columns have been added to this table:

- markedReadyDate (timestamp)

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
    <th>testPlanId (int) - FK</th>
    <td>Foreign key identifier for a browser (<a href="#TestPlan">TestPlan</a>.id)</td>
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
    <th>markedReadyDate (timestamp)</th>
    <td>The time the test plan report was marked as ready to be promoted from the <a href="https://aria-at.w3.org/test-queue">Test Queue</a></td>
  </tr>
</table>

### TestPlanVersion

The following columns have been removed from this table:

- title (text)
- directory (text)

These can be referenced from the newly defined [TestPlan](#TestPlan) table.

The following columns have been added to this table:

- testPlanId (int)
- phase (text)
- hashedTests (text)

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
    <td>An enumerated field which should only take RD, DRAFT, CANDIDATE and RECOMMENDED, which represents different phases a test plan version can be in</td>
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
    <td>Used to uniquely identify tests for a Test Plan Version. A huge benefit of this is not having to capture every test plan unnecessarily with no change, when a new "version" of the tests are imported. This would address <a href="https://github.com/w3c/aria-at-app/issues/579">#579</a> and is currently under review at <a href="https://github.com/w3c/aria-at-app/issues/621">#621</a></td>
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
    <td>Time when the test plan version was imported. This can also be thought of as having the Research and Development phase being completed (RD)</td>
  </tr>
  <tr>
    <th>draftPhaseReachedAt (timestamp)</th>
    <td>Time when the test plan version was promoted to DRAFT (when it can first have runs being added to the <a href="https://aria-at.w3.org/test-queue">Test Queue</a>)</td>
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
    <th>archivedAt (timestamp)</th>
    <td>The time the test plan version was archived (or sunsetted)</td>
  </tr>
  <tr>
</table>

## Relationships

### TestPlan

- One-to-many with TestPlanVersion

### TestPlanReport

- Many-to-one with TestPlanVersion

### TestPlanVersion

- Many-to-one with TestPlan
- One-to-many with TestPlanReport

## Notes and Questions

1. In regards to the [TestPlanVersion](#TestPlanVersion) table, can we think of it as "complete" when the `recommendedPhaseReachedAt` timestamp is no longer null?

2. Based on previous discussions (though not on the critical path), there could be some benefit in tracking the actions happening throughout the system; this could help for reverting changes, accountability checks or just some general reporting use case. The granularity of what events could or should be tracked is another discussion.

   - What’s been proposed is a table called **`Audit`**. The columns would be:

     - `id` (int)
     - `event` (text)
     - `metadata` (json)
     - `eventDate` (timestamp)

3. Renaming some of these entities from what they are, to more closely align with the language used in the WM currently could be quite beneficial when interacting with readers of the WM and other stakeholders, but it’s hard to judge the effort of that refactor. Especially when considering some items of the WM are still being discussed and defined, perhaps this isn't worth the effort?