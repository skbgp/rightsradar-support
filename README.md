# RightsRadar for Jira

RightsRadar helps distribution teams check which parts of a film, series or trailer need attention before launch. It compares the cost of changing the edit, negotiating a licence, waiting for a new window or skipping an optional market. Estimates use whole US dollars.

## Five-minute test

For the agent, use the Rovo-enabled Codegeist site recommended in the [event updates](https://codegeist2026.devpost.com/updates). If you need a demo site, sign in with the Forge CLI and run `forge site provision`. [Atlassian’s setup guide](https://developer.atlassian.com/platform/forge/provision-a-demo-development-site/) explains how to get the site address. Use the supplied production link to install the app. The Jira walkthrough below also works without chat.

1. A Jira Cloud administrator opens the installation link, chooses **Get app**, selects the test site and chooses **Install**.
2. In Jira, open **Apps** and choose **RightsRadar**. Collapse the sidebar if it covers the page. Choose **Load demo data** to add four fictional titles to your own library.
3. In **Release settings**, choose an existing test project or enter its key. Select **Connect project**. You need permission to read and create tasks without extra required fields. On an empty site, first create a test space in Jira. We verified the flow with a restricted blank service space.
4. Open **Resolution plan** for **The Last Ferry**. Four edits cost $14,000. One song renewal and one footage replacement cost $8,000 and retain both markets.
5. Choose **Create Jira review tasks**. This writes two real issues visible to project members, including relevant terms, references and costs. Expand the reviews and open the two $4,000 issues. Check MUSIC-17 on the song review and follow the link back to RightsRadar.

Refresh to check the same work. Keep the library if you repeat the demo. Deleting it disconnects old reviews and creating the same plan again can duplicate work.

## Other examples and options

Use **Releases** to preview a different title. Select **Make active** to use it with Jira or Rovo. Save your edits before switching.

To import an upcoming release date, choose **Find versions** in **Release settings**, select a dated Jira version, check the shifted end date and save. New tasks link to the version through Fix versions. A proposed delay is a task for the release owner. RightsRadar never edits a Jira version.

Open **The Last Ferry**. In **Dependencies**, select a country to see why the two licences exclude it. The four flagged uses share two assets. In **Resolution plan**, check what happens if you pay for one fix per asset. The plan costs $8,000 and keeps both countries. Four separate edits across those same markets cost $14,000. In **Dependencies**, find the MUSIC-17 agreement to see the other production that uses it.

Open **Above the Ice**. In **Overview**, compare March 1 ($8,200) with March 15 ($2,560) in 2027. The later plan includes a $950 drone renewal and fourteen days at $115 per day.

All planning and Jira review steps work without chat. To test the agent, use a Jira Cloud site with Rovo enabled. An organization admin can check **AI and Rovo** then **Access** in Atlassian Administration on Standard, Premium or Enterprise. Confirm Jira is allowed and open Rovo Chat. See [Atlassian’s access guide](https://support.atlassian.com/organization-administration/docs/manage-rovo-access/). Then save a release and select **Ask RightsRadar**. Try “Which rights need attention if we delay the launch by 14 days?” Simulations leave the saved record unchanged.

## Jira review history

Large plans group actions into up to 20 issues. Each confirmation handles up to eight reviews, including changes to older issues. If a batch stops early, check what remains and confirm again. Completed reviews with recorded evidence are left alone.

The app checks saved keys in Jira before reporting reuse. A missing issue can also mean restricted access. Ask the project admin to verify the deletion. Only then expand the missing review in **Resolution plan**, confirm the deletion and choose **Replace**. The replacement gets its own review ID. The previous evidence stays in the history.

 Check Jira for the review ID after a timeout. A retry can recover a matching issue. Wait two minutes before trying again if there is no match. An empty search after that delay can create a new issue, so check first. A title change alone keeps existing reviews. On confirmation, the app labels and comments on replaced reviews when permitted. If Jira disallows these edits, check the earlier reviews manually. When a review is done, record its reference, then update the licence dates or markets from the signed terms. Completing a Jira issue never grants rights.

## Enter your own scenario

Use **New release** to set dates, channels and markets. Select **Required** for any market that has to stay. Add records in **Rights registry** or use its CSV example. Use consistent country and channel names. A blank cost means a quote is missing. Enter zero only for a free option, or mark a fix unavailable. Under each licence, choose the channels where the asset actually appears. In CSV, platforms means licensed channels and usedOn lists the actual channels, separated by a vertical bar. Omit usedOn or leave it blank to check all release channels. One renewal price covers the affected uses of a record regardless of market count. Edits cost the listed amount per flagged country and channel. The shared offer comparison uses an amount you enter.

## Delete a release library

On a saved active title, go to **Release settings**, expand **Delete my release library** and read the confirmation. This permanently replaces your saved and archived releases, licence entries and project connection with the original four demos. Jira issues, Rovo conversations and separate review records remain. The new library will not reconnect old approvals. Check the project before creating more tasks.

## Support

[Open an issue](https://github.com/skbgp/rightsradar-support/issues/new) with the steps to reproduce a problem using fictional data. Issues are public. Leave out names, site addresses, contracts, Jira keys, private screenshots and credentials. For a sensitive request, ask for a private follow-up without posting details.

Read the [privacy notice](PRIVACY.md). RightsRadar estimates costs from the terms you enter. A rights professional must verify any real distribution decision.
