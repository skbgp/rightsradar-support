# RightsRadar privacy notice

Effective December 13, 2026

RightsRadar is a Jira Cloud app built on Atlassian Forge. This notice describes what the app does with information when you use it.

## Release library

RightsRadar uses your Atlassian account ID to locate your records within the installation. It derives a storage key using a hash of that ID. These records are associated with your account, even though the key does not contain the plain ID.

The app stores saved release titles, dates, markets, channels, asset and deliverable names, rights windows, estimates, optional agreement references, project keys, issue links and review references with confirmation times in Forge storage. An imported CSV is read in your browser. Saving a release stores the resulting fields. Use short references and avoid entering personal or sensitive details in free text.

The app uses these fields to compare release plans, identify uses of the same agreement and track review tasks. Your release library is separate from other users’ libraries. It is not a shared project database.

## Jira and Rovo

The current release uses your Jira permissions to list available projects, connect an existing project and read upcoming version dates on request. If you link a version, the app saves its ID, name, project and release date with your release. Earlier versions could create a demo project with you as the lead. Those projects remain in Jira.

When you request review tasks, RightsRadar sends action descriptions, release details, markets, dates, channels, costs, relevant licence terms, agreement references, an app link and a generated review ID to Jira. It sets the linked version on new tasks when applicable. It stores the task summary, tracking marker and time while a write is pending. It can search by label or description to recover an interrupted request. When confirmed work replaces earlier reviews, it can label and comment on the affected Jira issues. It can also mark a restored review current again. People with access to those issues may see that information. The app retrieves issue status and the assignee’s display name from Jira for review tracking. It does not save display names in the release library.

If you use the RightsRadar agent, Atlassian Rovo processes your prompts and relevant release data, calculations or Jira review details. Rovo conversations are subject to Atlassian’s settings and policies. The agent can request creation of review tasks for the saved plan after confirmation.

The installed app uses Atlassian services for storage and processing. It has no external analytics, advertising SDK or separate model provider. It does not sell your information or send your records to this public repository.

## Retention and control

Saved records persist across sessions. You can edit them in the app. Archiving a release hides it from the active list and keeps the record for restoration. In Release settings, Delete my release library removes your saved and archived releases, licence entries, edits and connected project on that site after a typed confirmation. The app restores the original four sample titles. Separate review records, including labels, issue keys, agreement evidence, confirmation times and pending requests, remain in Forge storage. A new library identifier prevents those records from attaching to new releases. This control does not remove Jira issues or Rovo conversations.

Jira projects and issues are separate records governed by the site’s settings. Uninstalling the app does not remove those Jira records. Forge storage after uninstall is governed by [Atlassian’s hosted storage retention policy](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/).

For access, correction or deletion requests, contact your Jira administrator or [request a private follow-up](https://github.com/skbgp/rightsradar-support/issues/new) from the RightsRadar maintainer. GitHub issues are public. Do not include personal information, site URLs, account IDs, agreements, screenshots or credentials. GitHub handles information posted there under its own privacy policy.
