# Workspace Assignment

A workspace can belong to one project in its organization or stay unassigned. Its project can change who has access, which policies and variables apply, and where runs execute.

### Before assigning or moving workspaces

State can contain secrets. Open **Settings → State shared** on the workspace you're moving to see who can read its state.

1. Review [Organization access](../workspaces/share-workspace-state.md) and **Project access**. If you leave **Project access** on, every workspace in the destination project can read this state, including workspaces added later. Clear any unwanted access and click **Save settings**.
2. With **Organization access** off, check **Workspaces with access**. Individual grants survive a move. To revoke one, match the workspace ID, click the trash icon on that row and confirm **Remove access**. This takes effect immediately. Access through the project or organization can still apply.

To check which states the moving workspace can read, review the same settings on the workspaces that share state in the old and new projects.

### Assigning a Project when Creating a Workspace

Click **New workspace** in a project to start with that project selected. If you start from the organization, the creation form preselects the organization's default project when available. Check **Project** and the [workspace defaults](creating-projects.md#workspace-defaults) before creating the workspace. Select **(No project)** to leave it unassigned.

When creating a workspace through JSON:API, omitting the project relationship uses the organization default if one exists. To leave the workspace unassigned, include this fragment in the request's `data` object. Keep the other required relationships alongside `project`.

```json
{
  "relationships": {
    "project": { "data": null }
  }
}
```

This syntax is specific to JSON:API. GraphQL rejects an explicit `project: null`.

### Changing the default project

{% hint style="warning" %}
[The default project fix](https://github.com/terrakube-io/terrakube/pull/4209) landed after 2.35.0-beta.6 and is included in beta.7. Changing the default on beta.6 can move workspaces out of other projects. Wait for existing migrations to finish and upgrade every API worker before changing the default. When upgrading from 2.34, [stop all 2.34 API replicas before starting 2.35](https://github.com/terrakube-io/terrakube/blob/2.35.0-beta.7/docs/contributing/vcs-oauth-recovery.md#upgrade-to-2350).
{% endhint %}

1. Record the **Unassigned** workspaces and their access rules. Compare the destination project's [team access](team-access.md), policies, [variables](../organizations/variable-collections.md#checking-the-source-of-a-value), execution settings and tags. Test the change in a separate organization first.
2. Open the organization's **Settings > General**, choose **Default project** and click **Update organization**.
3. Refresh the workspace list. Compare it with the recorded assignments and check the effective settings after the moves finish.

Saving a new default schedules a background move for workspaces that were unassigned when you saved. Workspaces already in a project stay there. A manual assignment made before the worker runs wins. If a move would change the execution mode or agent pool during an active run, Terrakube defers it and retries later.

Clearing the default leaves completed moves in place. To undo a move, [change the workspace's project](#changing-a-workspaces-project) and check for copied tags.

### Moving workspaces

Project admins and people with **Manage Workspaces** in the organization can open bulk actions. Check permissions in both projects and review [state sharing](#before-assigning-or-moving-workspaces) first.

1. In the source project's **Workspaces** tab, select workspaces and click **Move to project**. To bring in unassigned workspaces, open the destination project's **Workspaces** tab and click **Add unassigned**.
2. Review changes to team access, policy sets, variable collections and tags. If details are unavailable, ask someone with access to check them. Compare the execution mode and pool separately. Let active runs finish if either would change.
3. Confirm the move and check each result. Verify team access, [effective variables](../organizations/variable-collections.md#checking-the-source-of-a-value) and execution settings at the destination.

A move keeps direct workspace access and existing tags. Old project grants stop applying. The new project's defaults can add missing tags. Check for old values or missing tags after the move. To fill gaps, preview [Apply to existing workspaces](creating-projects.md#default-tags) first.

### Changing a Workspace's Project

For one workspace, change **Settings > General > Project** and save. To unassign it, choose **(No project)**. Removing a workspace from its project requires **Manage Workspaces** in the organization. Check [team access](team-access.md) first. Unassigned workspaces can be visible to more organization members.

### Bulk actions

Select workspaces on the project's **Workspaces** tab. The page checkbox or **Select this page** on a phone selects only the current page. Use **Select all … matching** to include other pages, up to 500 matches. Narrow the filters for larger groups.

* **Plan** starts one plan per workspace on its own branch. Choose a plan-only template.
* **Approve** lists waiting runs. Review every plan, especially any missing from the totals. Acknowledge listed destroys only after checking them. Open runs held back for policy violations individually.
* **Move to project** opens the move preview.
* **More** lets you add a tag, lock or unlock workspaces, or remove them from the project.

Check each result. If some actions fail, retry only the failed ones.

### Filtering Workspaces by Project

On the organization's **Workspaces** page, filter by **Project**. Select **(Unassigned)** to find workspaces without a project. On wide screens, sort the compact list by **Version** or **Source**. Select the tag count to see tag details.

### Project Badge on Workspace Cards

A badge on the workspace card shows its project. Unassigned workspaces have no project badge.
