# Team Access

A team’s project role applies to every workspace in that project, including workspaces added later. Set up access before [moving workspaces](workspace-assignment.md#moving-workspaces).

### Permission Hierarchy

Permissions add up across three levels. A more restrictive project role leaves the team's other grants in place.

1. **Organization** grants come from [Team Management](../organizations/team-management.md).
2. **Project** grants come from the project's **Team access** tab.
3. **Workspace** grants come from the workspace's [Team Access](../workspaces/team-access.md) tab.

On the project page, open your role next to **New workspace** to see which teams grant access and which actions you can take.

{% hint style="info" %}
Organization team members can see unassigned workspaces. After assignment, a team needs project access, a direct workspace grant or **Manage Workspaces** in the organization. Check who gains or loses access before a move.
{% endhint %}

### Project Roles

| Role | What it grants in this project |
| --- | --- |
| Read | View the project and its workspaces. |
| Plan | Read access and permission to start plans. |
| Write | Plan access plus creating and managing workspaces, managing state, approving runs and destroying resources. |
| Admin | Write access plus editing project settings and managing team access. |
| Custom | Choose **Manage workspaces**, **Manage state**, **Plan runs**, **Approve runs** and **Destroy runs** individually. |

[Deleting a project](creating-projects.md#deleting-a-project) requires **Manage Workspaces** in the organization, even for a project admin. Attaching or detaching [variable collections](../organizations/variable-collections.md) requires **Manage Collections**.

### Adding a Team

1. Open **Team access** as a project admin or with **Manage Workspaces** in the organization.
2. Under **Add Team**, select the team. The role starts on **Write**, which includes permission to destroy resources. Choose the least privilege the team needs.
3. For **Custom**, check each permission individually. Click **Add Team** and verify the permissions in the table.

<figure><img src="../../.gitbook/assets/projects-team-access-235.png" alt="Team access for payments showing the permissions of Admin, Plan and Read teams"><figcaption><p>The payments-devs team can plan. Its project role gives it no approval or destroy permission.</p></figcaption></figure>

### Changing a Team's Role

Click **Change** on the team's row. Select the new role and check individual permissions for **Custom**. Click **Save**. Before reducing access, review any grants the team also has at organization or workspace level.

### Removing a Team

On the team's row, click **Remove** and confirm **Yes**. This removes that team's project grant. Check any organization or workspace grants that still apply.

### Destroy and approval controls in 2.34.0

The `destroyJob` flag for Custom access defaults to **true** in 2.34.0, including for migrated entries. Review **Destroy runs** after upgrading. Admin and Write allow destroy. Plan and Read do not. A destroy approver also needs permission to destroy.

Enable the workspace's `requireApproveToApply` setting to require approval permission when starting an apply without an approval step. Project plan and approval rights also apply through the Terraform-compatible API. See [Run Restrictions](../workspaces/run-restrictions.md).
