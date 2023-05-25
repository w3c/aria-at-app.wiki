# ARIA-AT App Database Update Proposal

_Last Edited: May 24, 2023_

_This document describes proposal on a future implementation of the ARIA-AT App’s database, as at the last edited date. This includes information on the entities, their columns, relationships and any other relevant information or considerations._

## Relevant Links:

- [Working Mode (WM)](https://github.com/w3c/aria-at/wiki/Working-Mode)
  - [Glossary](https://github.com/w3c/aria-at/wiki/Glossary)
- [Current Database Implementation](https://github.com/w3c/aria-at-app/wiki/ARIA-AT-App-Current-Database-Implementation)

Generally, the structure of the database remains the same with what has been described in [the current database implementation document](https://github.com/w3c/aria-at-app/wiki/ARIA-AT-App-Current-Database-Implementation). What's mainly being targeted here is to solve how to have a more manageable way to move a defined [Test Plan](https://github.com/w3c/aria-at/wiki/Glossary#test-plan) as the WM describes it. Other benefits of this might be allowing us to have more confidence in the reproducibility of displaying historic data when needed, and to move data to better defined tables, which should better enable the possibility of table extensions in the future, if needed.

**Note that some aspects of this proposal are already underway to ensure that [#518](https://github.com/w3c/aria-at-app/issues/518) is not blocked once it has been approved. But these pieces of work are still in review and up for discussion.**

## Entity Relationship Diagram

![ARIA-AT-App Database Proposal Diagram. Details on the entities, relationships and notes follow this image.](https://github.com/w3c/aria-at-app/assets/7191577/51fa5967-4bb9-4b99-923d-a60b0b4f0e16)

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

### TestPlanGroup

This is another newly added table. The name isn’t final, but this table more closely aligns with the definition of what a test plan is, as the WM describes it. It moves a group of [Test Plan Reports](#TestPlanReport) as one, and eliminates the need to derive, based on assumptions, which individual Test Plan Reports are being reviewed as part of a test plan.

**Columns**

<table>
  <tr>
    <th>id (int) - PK</th>
    <td>Auto incrementing identifier</td>
  </tr>
  <tr>
    <th>candidateStatusReachedAt (timestamp)</th>
    <td>The time the test plan was promoted to CANDIDATE</td>
  </tr>
  <tr>
    <th>recommendedStatusTargetDate (timestamp)</th>
    <td>The time the test plan should be promoted to RECOMMENDED. This is a calculated time based on the candidateStatusReachedAt and <a href="https://github.com/w3c/aria-at/wiki/Working-Mode#candidate-test-plan-review">the 180 days described in the WM for the recommended time the Test Plan should remain in the CANDIDATE phase</a>. This value can be manually updated</td>
  </tr>
  <tr>
    <th>recommendedStatusReachedAt (timestamp)</th>
    <td>The time the test plan was promoted to RECOMMENDED</td>
  </tr>
  <tr>
    <th>reports (int array)</th>
    <td>This isn’t a finalized column and the implementation details may change slightly but what this represents is a need for the table to explicitly define which Test Plan Report(s) are attached to a Test Plan being reviewed and promoted. This would represent a one-to-many relationship with the <a href="#TestPlanReport">TestPlanReport</a> table</td>
  </tr>
  <tr>
    <th>testPlanId (int) - FK</th>
    <td>Foreign key identifier to match this to a Test Plan’s information (<a href="#TestPlan">TestPlan</a>.id)</td>
  </tr>
</table>

### TestPlanReport

The following columns have been removed from this table:

- candidateStatusReachedAt (timestamp)
- recommendedStatusTargetDate (timestamp)
- recommendedStatusReachedAt (timestamp)

These have been moved to the [TestPlanGroup](#TestPlanGroup) table. It is more logical to have it there as those attributes would apply to an entire Test Plan.

The following columns have been added to this table:

- testPlanId (int)

The following columns have been renamed for this table:

- status (text) -> phase (text)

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
    <th>phase (text)</th>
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
</table>

### TestPlanVersion

The following columns have been removed from this table:

- title (text)
- directory (text)

These can be referenced from the newly defined [TestPlan](#TestPlan) table.

The following columns have been added to this table:

- testPlanId (int)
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
    <td>Time when the test plan version was imported</td>
  </tr>
</table>

## Relationships

### TestPlan

- One-to-many with TestPlanGroup
- One-to-many with TestPlanReport
- One-to-many with TestPlanVersion

### TestPlanGroup

- One-to-many with TestPlanReport

### TestPlanReport

- Many-to-one with TestPlan
- Many-to-one with TestPlanGroup
- Many-to-one with TestPlanVersion

### TestPlanVersion

- Many-to-one with TestPlan
- One-to-many with TestPlanReport

## Notes and Questions

1. Note that the most practical place for the phase column to be would be on the [TestPlanGroup](#TestPlanGroup) table, but it is located on [TestPlanReport](#TestPlanReport). 

   - The following questions being discussed by the CG raises concerns on where it should be placed:

     - What happens when a new Test Plan Report is introduced to the Test Queue, while a Test Plan is already under review in the `CANDIDATE` phase, but there's a need for it to be included in that Test Plan?
     - What happens when a new Test Plan Version is added and should be considered in place of an existing Test Plan Report attached to an older Test Plan Version, that's already in the `CANDIDATE` phase?
     - What happens when a new AT version is added and should be considered for the results tied to a Test Plan that's already under review in the `CANDIDATE` phase?
     - What happens when a Test Plan should be drafted, after being in a `RECOMMENDED` phase? Is this _"refreshed"_ or is this a new instance, and so, the older one can be _"archived"_?

   - Generally, the questions are:

     - What should happen when new versions are expected to be included in a Test Plan that's already under review past the DRAFT phase?
     - What should happen when a new Test Plan, with an existing and `RECOMMENDED` version of that Test Plan, is newly drafted?

   - Some thoughts on these questions:

     - If the phase should be on [TestPlanGroup](#TestPlanGroup), this means that if a new [TestPlanReport](#TestPlanReport) is added for a Test Plan currently in `CANDIDATE`, this new Test Plan Report would be immediately considered as also being CANDIDATE. This would be an undercutting of the review process and potentially harmful for the credibility of the results being displayed.
     - If the phase were moved to [TestPlanGroup](#TestPlanGroup), and the user is forced to move the [TestPlanGroup](#TestPlanGroup) back to a DRAFT state if required when trying to add a newer version of a Test Plan Version, AT version or similar. Would this violate the WM?

2. Using an arbitrary _reports_ array to keep track of the TestPlanReports would also allow for admins to slot in newer versions being tested, which replaces the older ones (or upgrade the older one where applicable)

   - _Eg. Using x:y:z to mean atVersion:browserVersion:testPlanVersion, if we have \[1:1:1120, 1:2:1120, 2:1:1120], we could have a newer testPlanVersion enter to the queue as 1:2:2220 which would mean the array can now be defined as \[1:1:1120, 1:2:2220, 2:1:1120]_. This should remove the need of having to incorrectly derive which [TestPlanReport](#TestPlanReport) should be shown in this Test Plan Group.

3. In regards to the [TestPlanGroup](#TestPlanGroup) table, can we think of it as "complete" when the `recommendedStatusReachedAt` timestamp is no longer null?

4. Based on previous discussions (though not on the critical path), there could be some benefit in tracking the actions happening throughout the system; this could help for reverting changes, accountability checks or just some general reporting use case. The granularity of what events could or should be tracked is another discussion.

   - What’s been proposed is a table called **`Audit`**. The columns would be:

     - `id` (int)
     - `event` (text)
     - `metadata` (json)
     - `eventDate` (timestamp)

5. Renaming some of these entities from what they are, to more closely align with the language used in the WM currently could be quite beneficial when interacting with readers of the WM and other stakeholders, but it’s hard to judge the effort of that refactor. Especially when considering some items of the WM are still being discussed and defined, perhaps this isn't worth the effort?
