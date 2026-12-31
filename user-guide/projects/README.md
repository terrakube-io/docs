# Projects

A project groups workspaces in one organization. Give teams access to a group of workspaces, share [variable collections](../organizations/variable-collections.md) and set [workspace defaults](creating-projects.md#workspace-defaults).

{% hint style="info" %}
This guide covers the Projects features in [2.35.0-beta.7](https://github.com/terrakube-io/terrakube/releases/tag/2.35.0-beta.7). If you run beta.6, check [what changed for the default project](workspace-assignment.md#changing-the-default-project) before changing it or deleting a project.
{% endhint %}

### Finding a project

Open **Projects** in the organization. Search by name or description, then choose **Cards** for a health summary or **Compact** to compare projects in a table.

* **Needs attention** shows projects with runs or workspaces to review.
* **My projects** shows projects where one of your teams has project access.
* **Empty** finds projects without workspaces.
* **No run in 90 days** finds projects with workspaces that have no recent runs.

Sort by **Attention first**, **Name A to Z**, **Recently run** or **Most workspaces**. Save a view to reuse the search, filter and sort order in this browser.

### Project overview

Open a project's **Overview** to check recent activity, failed runs, approvals, policy violations and drift. Follow an item under **Needs attention** to investigate it. To work on several workspaces together, open **Workspaces** and use [bulk actions](workspace-assignment.md#bulk-actions).

To choose your starting tab, go to **Settings > Open every project on**. This applies to all projects in this browser. Choose **Whatever the project sets** to follow the project's **Opens on** setting, then the organization's **Settings > General > Projects open on**. The fallback is **Overview**.

### Needs attention

Open **Needs attention** to review waiting approvals, failed runs, drift and policy violations across projects. Choose one organization or **All organizations**. Use **My teams** to focus on projects owned by your teams.

Set the **Owner** in project **Settings**. Ownership helps route attention. Grant permissions separately under [Team access](team-access.md).

### Command palette

Press **Ctrl+K** or **Cmd+K** on macOS to search for an organization, project, workspace or page, or return to a recent destination. To share a project by name, send a link such as `/go/acme/projects/payments`. The recipient needs access to the project.

Outside a text field or dialog, press **G** then **I** for **Needs attention**. With an organization selected, press **G** then **P** for **Projects** or **G** then **W** for **Workspaces**.

### Managing projects

Before [moving workspaces](workspace-assignment.md#moving-workspaces) or [deleting a project](creating-projects.md#deleting-a-project), check [team permissions](team-access.md#project-roles), [shared state](workspace-assignment.md#before-assigning-or-moving-workspaces) and [where each variable comes from](../organizations/variable-collections.md#checking-the-source-of-a-value).

{% content-ref url="creating-projects.md" %}
[creating-projects.md](creating-projects.md)
{% endcontent-ref %}

{% content-ref url="team-access.md" %}
[team-access.md](team-access.md)
{% endcontent-ref %}

{% content-ref url="workspace-assignment.md" %}
[workspace-assignment.md](workspace-assignment.md)
{% endcontent-ref %}
