# RightsRadar for Jira

RightsRadar helps distribution teams check which parts of a film, series or trailer need attention before launch. It compares the cost of changing the edit, negotiating a licence, waiting for a new window or skipping an optional market. Estimates use whole US dollars.

## Get started

1. A Jira Cloud administrator can install RightsRadar using the Forge installation link supplied by the app owner. Review the permission request and choose Jira on the intended site.
2. In Jira, open **Apps** and select **RightsRadar**. Each user has a separate release library.
3. Choose **Load demo data** to try four fictional releases. You can explore the entire library without creating a Jira project.
4. In **Release settings**, choose an existing test project or enter its key. Select **Connect project**. Use a project where you can read and create tasks with no extra required fields. To import an upcoming release date, choose **Find versions**, select a dated Jira version, review the shifted end date and save. New tasks link to the version through Fix versions. A proposed delay is a task for the release owner. RightsRadar never edits a Jira version.
5. Use **Releases** to preview another title. Select **Make active** to use it with Jira or Rovo. Save your edits before switching.

## A two-minute walkthrough

Open **The Last Ferry**. In **Dependencies**, select a country to see why the two licences exclude it. The four flagged uses share two assets. In **Resolution plan**, check what happens if you pay for one fix per asset. The plan costs $8,000 and keeps both countries. Four separate edits across those same markets cost $14,000. In **Dependencies**, find the MUSIC-17 agreement to see the other production that uses it.

Open **Above the Ice**. In **Overview**, compare March 1 ($8,200) with March 15 ($2,560) in 2027. The later plan includes a $950 drone renewal and fourteen days at $115 per day.

All planning and Jira review steps work without chat. To test the agent, use a Jira Cloud site with Rovo enabled. An organization admin can check **AI and Rovo** then **Access** in Atlassian Administration on Standard, Premium or Enterprise. Confirm Jira is allowed and open Rovo Chat. See [Atlassian’s access guide](https://support.atlassian.com/organization-administration/docs/manage-rovo-access/). Then save a release and select **Ask RightsRadar**. Try “Which rights need attention if we delay the launch by 14 days?” Simulations leave the saved record unchanged.

**Create Jira review tasks** writes to the connected project. Confirm the project and proposed costs first. Large plans group actions into up to 20 issues. Check Jira for the review ID after a timeout. A retry can recover a matching issue. Wait two minutes before trying again if there is no match. An empty search after that delay can create a new issue, so check first. A title change alone keeps existing reviews. On confirmation, the app labels and comments on replaced reviews when permitted. If Jira disallows these edits, check the earlier reviews manually. When a review is done, record its reference, then update the licence dates or markets from the signed terms. Completing a Jira issue never grants rights.

## Enter your own scenario

Use **New release** to set dates, channels and markets. Select **Required** for any market that has to stay. Add records in **Rights registry** or use its CSV example. Use consistent country and channel names. A blank cost means a quote is missing. Enter zero only for a free option, or mark a fix unavailable. Under each licence, choose the channels where the asset actually appears. In CSV, platforms means licensed channels and usedOn lists the actual channels, separated by a vertical bar. Omit usedOn or leave it blank to check all release channels. One renewal price covers the affected uses of a record regardless of market count. Edits cost the listed amount per flagged country and channel. The shared offer comparison uses an amount you enter.

## Support

[Open an issue](https://github.com/skbgp/rightsradar-support/issues/new) with the steps to reproduce a problem using fictional data. Issues are public. Leave out names, site addresses, contracts, Jira keys, private screenshots and credentials. For a sensitive request, ask for a private follow-up without posting details.

Read the [privacy notice](PRIVACY.md). RightsRadar estimates costs from the terms you enter. A rights professional must verify any real distribution decision.
