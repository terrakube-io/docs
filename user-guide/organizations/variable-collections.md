# Variable Collections

A variable collection is a reusable set of Terraform inputs and environment variables. For example, define a region once and share it with just the workspaces or projects that use it. Project and whole-organization assignments are available in [2.35.0-beta.7](https://github.com/terrakube-io/terrakube/releases/tag/2.35.0-beta.7).

Open **Settings > Variable Collections** in your organization. You need [Manage Collections](team-management.md) to change a collection or where it applies.

### Creating a collection

1. Click **Create variable collection**. Enter a name, an optional description and a [priority](#resolution-order) from 1 to 100.
2. Optionally select individual **Workspaces**. Start with a test workspace before applying shared values more widely.
3. Click **Create variable collection**, then **Add variable**.

### Variables in a collection

| Field | How to use it |
| --- | --- |
| Category | Select **Terraform variable** for a Terraform input or **Environment variable** for a run environment variable. |
| Key | Enter the variable name. |
| Value | Enter the value the run needs. |
| HCL | Select for an HCL value such as a list or map. |
| Sensitive | Hide the saved value in the UI and API. Run output can still reveal it. |
| Description | Optionally describe what the variable controls. |

Adding, editing or deleting a variable takes effect immediately. Check where the collection applies before saving changes.

### Attaching a collection to workspaces

* **Workspace** — Edit the collection, choose **Workspaces** and click **Update variable collection**. Remove a workspace from the list to end its direct assignment.
* **Project** — Open the [project](../projects/README.md) and select **Variables**. Under **Attach a variable collection**, select the collection and click **Attach**. It applies to every workspace in that project. Click **Detach** to remove the project link.
* **Organization** — Edit an existing collection, turn on **Whole organization** and confirm **Apply to organization**. This includes unassigned workspaces. To turn it off, confirm **Stop applying**. Both changes take effect on confirmation.

A collection can have several links. Removing one keeps the collection and its variables. A workspace may still receive them through another link.

### Resolution order

For each category and key, Terrakube uses the first value it finds. It checks Terraform inputs and environment variables separately.

1. [Workspace variables](../workspaces/variables.md) set directly on the workspace
2. [Organization global variables](global-variables.md)
3. Collections attached directly to the workspace
4. Collections attached to its project
5. Collections applied to the whole organization

Within a single scope, the highest **Priority** number wins. If priorities tie, the lowest collection ID wins, comparing the IDs as lowercase UUID text. Give collections different priorities when you want to control the result.

For example, a project collection with priority 10 sets `region` to `eu-west-1`. A whole-organization collection with priority 100 sets it to `us-east-1`. The project value wins. An organization global variable named `region` overrides both collections. A variable set directly on the workspace overrides all three.

{% hint style="warning" %}
Before upgrading to a build with [the collection ordering fix](https://github.com/terrakube-io/terrakube/pull/4279), check for ties using scopes, priorities, categories and keys. Compare collection IDs without copying sensitive values. Check `TERRAKUBE_ENABLE_EPHEMERAL_EXECUTOR` in particular. With no named [agent pool](../projects/creating-projects.md#workspace-defaults), a different value can change where a run executes. Confirm the source and run a plan in a test workspace first.
{% endhint %}

### Checking the source of a value

Open the project's **Variables** tab. Under **Effective variables**, choose a workspace. Find the key and look for the **env** marker on environment variables. Follow **Source** to the workspace, organization global or collection. Collection sources show the name and scope. Sensitive values appear as `(sensitive)` and keep their place in the resolution order.

<figure><img src="../../.gitbook/assets/projects-effective-variables-235.png" alt="Effective variables for ledger-db with workspace, organization global and project collection sources"><figcaption><p>The payments collection supplies region and DEPLOY_KEY. The sensitive value is hidden, but you can still follow its source.</p></figcaption></figure>

The table shows the current defaults for the selected workspace. It refreshes when you attach or detach a collection on this tab.

If a template step or its imported command sets `inputsTerraform` or `inputsEnv`, Terrakube skips collections and unmapped organization globals for that category. This also applies to an empty mapping (`{}`). For each key, Terrakube checks values set directly on the workspace first, then the imported command's mapping, then the step's mapping.

Check the run's inputs too. If you set `region` when creating a job through the API, Terrakube passes `TF_VAR_region` in place of the default Terraform input. Terraform variable files can still override it. In a CLI-driven remote plan, `-var` and `-var-file` can override matching Terraform inputs.

### Sensitive values in 2.34.0

A sensitive collection item cannot be changed back to non-sensitive. To replace it with a public value, create a new item with a value suitable for disclosure.
