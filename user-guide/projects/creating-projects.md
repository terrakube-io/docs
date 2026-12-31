# Creating Projects

You need **Manage Workspaces** in the organization to create or delete a project. Project admins can edit its settings and [team access](team-access.md).

### Creating a Project

1. Open **Projects** in your organization and click **New project**.
2. Enter a **Name** and an optional **Description**. Click **Create**.
3. Set up [team access](team-access.md) and defaults before [assigning workspaces](workspace-assignment.md).

### Editing a Project

Open the project's **Settings**. You can change its name, description, owner, opening tab and defaults. Click **Save settings**. If the organization manages these settings in code and marks them read-only, make changes in its repository.

### Workspace defaults

Under **Defaults for new workspaces**, choose a **Terraform version** and **Template**. Check these suggestions in the workspace creation form. A new workspace takes a copy of each choice. Changing the defaults or moving a workspace leaves its existing version and template in place.

**Execution mode** and **Agent pool** can stay inherited. Terrakube resolves each separately. Start at the workspace and follow the selected source.

| Where to look | Which setting applies |
| --- | --- |
| Workspace **Settings > General** | A workspace choice wins. **Project default** follows the project. An unassigned workspace can follow **Organization default**. |
| Project **Settings** | A project choice applies to workspaces that inherit it. **Organization default** follows the organization. |
| Organization **Settings > General** | **Workspaces** sets the execution mode. **Default agent pool** sets the pool. |

For example, if the organization uses the `shared` pool and the project uses `payments`, a workspace following the project uses `payments`. A workspace with its own pool keeps that choice.

<figure><img src="../../.gitbook/assets/projects-defaults-235.png" alt="Project defaults with remote execution on the payments pool and a Plan only template"><figcaption><p>The project selects the payments pool. The organization default remains shared.</p></figcaption></figure>

Check the inherited mode and pool shown under the controls. A pool override can remain even when the mode is inherited. To restore both defaults on a workspace, choose **Agent (custom)**, switch back to **Project default** or **Organization default** and save. Let active runs finish before changing the effective mode or pool.

* **Local** runs CLI plans and applies on your machine. Check the mode when creating a CLI-driven workspace in the UI. It defaults to local unless the project supplies a mode.
* **Default executor** selects execution without a named pool. A named pool sends remote jobs to its persistent executor even if `TERRAKUBE_ENABLE_EPHEMERAL_EXECUTOR` is enabled. Check the effective pool when upgrading.
* Only organization admins and platform superusers can change the organization's execution defaults. For API clients, check `inheritExecutionMode` and `inheritAgent` explicitly. Omitting both creates a workspace with its own settings.

### Default tags

In **Settings > Default tags**, choose a [tag](../organizations/tags.md), enter an optional value and click **Add tag**. Terrakube copies missing tags when a workspace is created in the project or moved into it. Existing workspace values win.

Click **Apply to existing workspaces** to preview how many tags and workspaces are affected. Click **Apply** to add only missing tags. Changing or removing a default leaves existing workspace tags in place.

The **from project** label means a tag's key and value match the current project default. A tag you added yourself can also match.

### Deleting a Project

{% hint style="warning" %}
Check the organization's **Default project** first. If it points to this project, clear it or [choose another default](workspace-assignment.md#changing-the-default-project). Since [the fix after beta.6](https://github.com/terrakube-io/terrakube/pull/4209), the dialog stops before moving workspaces or removing links from the default project. The beta.6 dialog can start those changes before deletion fails.
{% endhint %}

1. [Move workspaces](workspace-assignment.md#moving-workspaces) that need a new project first. Check team access and [state sharing](workspace-assignment.md#before-assigning-or-moving-workspaces).
2. Under **Settings**, click **Delete project**. Review the workspaces, team access, policy sets and exemptions, variable collections and default tags. If the preview cannot load, retry before proceeding.
3. Type the project name. For an empty project, select **Delete project**. If workspaces remain, you also need **Manage Policies** and **Manage Collections**. Select **Move to Unassigned, then delete** only after checking who can see unassigned workspaces.

<figure><img src="../../.gitbook/assets/projects-delete-preview-235.png" alt="Delete preview for payments showing two workspaces, three team grants, one variable collection and one default tag"><figcaption><p>Check the workspaces and links that will change before you type the project name.</p></figcaption></figure>

Terrakube keeps the workspaces, their tags, the policy sets and the variable collections. It removes the project links and project policy exemptions. Even an empty project can require permission to remove these links. If a step fails, refresh and check what changed before retrying.
