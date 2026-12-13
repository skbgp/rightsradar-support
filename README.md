# RightsRadar for Jira

RightsRadar helps distribution teams check which parts of a film, series or trailer need attention before launch. It compares the cost of changing the edit, negotiating a licence, waiting for a new window or skipping an optional market. Estimates use whole US dollars.

## Get started

1. A Jira Cloud administrator can install RightsRadar using the Forge installation link supplied by the app owner. Review the permission request and choose Jira on the intended site.
2. In Jira, open **Apps** and select **RightsRadar**. Each user has a separate release library.
3. Choose **Load demo data** to try four fictional releases. You can explore the entire library without creating a Jira project.
4. In **Release settings**, choose an existing test project or enter its key. Select **Connect project**. Use a project where you can read and create tasks with labels and no extra required fields. To import an upcoming release date, choose **Find versions**, select a dated Jira version, review the shifted end date and save. RightsRadar never edits a Jira version.
5. Use **Releases** to preview another title. Select **Make active** to use it with Jira or Rovo. Save your edits before switching.

## A two-minute walkthrough

Open **The Last Ferry**. In **Dependencies**, select a country to see why the two licences exclude it. The four flagged uses share two assets. In **Resolution plan**, check what happens if you pay for one fix per asset. The plan costs $8,000 and keeps both countries. Four separate edits across those same markets cost $14,000. In **Dependencies**, find the MUSIC-17 agreement to see the other production that uses it.

Open **Above the Ice**. In **Overview**, compare March 14 and March 15, 2027 on the date slider. Waiting one more day opens the wildlife footage window. The later plan still budgets for a drone licence renewal.

If Rovo is enabled, save a release and select **Ask RightsRadar**. Try “Which rights need attention if we delay the launch by 14 days?” Simulations leave the saved record unchanged.

**Create Jira review tasks** writes to the connected project. Confirm the project and proposed costs first. Large plans group actions into up to 20 issues. When a request times out, check Jira and refresh before trying again. When a review is done, record its reference, then update the licence dates or markets from the signed terms. Completing a Jira issue never grants rights.

## Enter your own scenario

Use **New release** to set dates, channels and markets. Select **Required** for any market that has to stay. Add records in **Rights registry** or use its CSV example. Use consistent country and channel names. A blank cost means a quote is missing. Enter zero only for a free option, or mark a fix unavailable. The planner checks every listed channel and market for each record across the full date range.

## Support

[Open an issue](https://github.com/skbgp/rightsradar-support/issues/new) with the steps to reproduce a problem using fictional data. Issues are public. Leave out names, site addresses, contracts, Jira keys, private screenshots and credentials. For a sensitive request, ask for a private follow-up without posting details.

Read the [privacy notice](PRIVACY.md). RightsRadar estimates costs from the terms you enter. A rights professional must verify any real distribution decision.
