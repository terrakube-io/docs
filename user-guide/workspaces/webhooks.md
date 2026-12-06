# Webhooks

{% hint style="info" %}
**Manage Workspaces** permission is required to perform this action, please check [team-management.md](../organizations/team-management.md "mention") for more info.
{% endhint %}

Webhooks let a Version Control workflow workspace react automatically to activity in its git repository: kicking off a plan/apply job on a push, or posting plan and apply results as comments on a pull request. This page covers the **Webhook** tab inside a workspace's settings. For connecting Terrakube to your VCS account in the first place, see [VCS Providers](../vcs-providers/ "mention").

### Enabling the webhook

Open a workspace, go to **Settings > Webhook**, and turn on **Enable VCS Webhook?**. Once enabled, Terrakube registers a webhook with your VCS provider and shows its remote ID.

If several workspaces use the same repository, tick **Share one webhook across this repository** when enabling (GitHub, GitLab, Azure DevOps and Azure SP/MI) so Terrakube registers a single webhook for all of them. An existing workspace can use **Migrate to shared webhook** and **Switch to a webhook for this workspace** to move either way. If a shared webhook is deleted on the provider, Terrakube recreates it.

Changing the workspace's repository or VCS provider removes its webhook first, because the old webhook belongs to the old repository. Set it up again afterwards from this page.

### Webhook events

Each row in the events table matches a specific kind of repository activity to a template:

| Field         | Description                                                                                                                                                     |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Priority      | Events are checked top to bottom and the first match wins. Use the arrows to reorder; the order is saved as priority 1, 2, 3. |
| Event         | `Push`, `Pull Request`, or `Release`. See provider support below — not every VCS supports every event type.                                                    |
| Branch/release | One chip per branch or release pattern (a regex), each validated on its own. **Any branch** matches everything. Use **Test patterns** to try a sample branch or path.                                                |
| Path Type     | `Pattern` for simple wildcards like `terraform/*` or `modules/**`, or `Regex` for full regular-expression matching against changed files. Branch/release matching always uses regex regardless of this setting. |
| File          | The pattern or regex list (depending on Path Type) that changed files must match for the job to run. Useful for monorepos so unrelated changes don't trigger a run. |
| Template      | The [template](../organizations/templates/ "mention") to run when this event matches.                                                                          |

### Posting plan and apply results on pull requests

For `Pull Request` events, two independent switches control an Atlantis/TFE-style PR comment workflow:

| Toggle                         | Effect                                                                                                                                                                                 |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Post Plan on PR**              | Terrakube posts the plan output as a comment on the pull request, and accepts `terrakube plan` PR comments to re-run the plan.                                                        |
| **Allow Apply via PR Comment**   | Accepts `terrakube apply` PR comments to run the workspace's default template with `auto-apply`. Only selectable once **Post Plan on PR** is enabled.                                 |

If **Allow Apply via PR Comment** is off, the plan comment shows a notice instead of the apply instructions, and a `terrakube apply` comment gets a reply explaining apply is disabled rather than being silently ignored:

{% hint style="info" %}
Ask a workspace admin to enable **Allow Apply via PR Comment** in the Webhook settings, or apply the plan from the Terrakube UI.
{% endhint %}

**What a plan comment looks like:**

* A header with the workspace name, status, and a link back to the run in the Terrakube UI.
* A status icon (✅ / ❌ / ⚠️) and a one-line summary (e.g. `Plan: 2 to add, 0 to change, 0 to destroy.` or `No changes.`).
* The full plan output in a collapsible, diff-highlighted block.
* A footer inviting `terrakube apply` (only when enabled) and `terrakube plan` to re-run.

**Replans update the existing comment.** Pushing new commits to the same PR edits the existing plan comment in place instead of posting a new one every time — if the edit fails (for example the original comment was deleted), Terrakube falls back to posting a new comment. Apply results always post as their own separate comment, so the apply history is never overwritten.

**Command acknowledgment.** As soon as Terrakube recognizes a `terrakube plan` or `terrakube apply` comment, it reacts to that comment with 👀 so you know it was seen. Once the triggered job finishes, the reaction updates to ✅ (success) or ❌ (failure). Bitbucket has no comment-reaction API, so acknowledgment is a no-op there — Bitbucket users still get the plan/apply result comment itself.

<figure><img src="../../.gitbook/assets/webhook-pr-comment-github.png" alt=""><figcaption><p>GitHub pull request with a Terrakube plan comment</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/webhook-pr-comment-gitlab.png" alt=""><figcaption><p>GitLab merge request with a Terrakube plan comment</p></figcaption></figure>

### Who may apply from a comment in 2.35.0

A `terrakube apply` comment starts the default template with `auto-apply`, so the template's approval step does not stop it. From 2.35.0 Terrakube checks the comment's author against the repository before it starts anything:

| Provider | The author needs | Checked with |
| -------- | ---------------- | ------------ |
| GitHub, GitHub Enterprise | Write access or more (`write`, `maintain` or `admin`) | `GET /repos/{owner}/{repo}/collaborators/{username}/permission` |
| GitLab, GitLab EE/CE | The Developer role or more in the project, inherited memberships included | `GET /projects/:id/members/all/:user_id` |
| Bitbucket Cloud | Write access or more (`write` or `admin`), through a group or the project included | `GET /workspaces/{workspace}/permissions/repositories/{repo_slug}`, filtered by the author's UUID |
| Azure DevOps | Not checked yet: comments work as before, and Terrakube logs a warning | – |

Repository write access is not the same as the template's approval team: someone who can push to the repository can apply from a comment even if they are not on that team. To also require an approved pull request, see [Require an approved pull request](#require-an-approved-pull-request-in-2350).

A refused comment starts no job and does not lock the workspace. Terrakube replies on the pull request and reacts to the comment with 👎 on GitHub or ❌ on GitLab.

**The VCS connection's token must be able to call the endpoint above.** If it cannot, Terrakube cannot check the author, and every `terrakube apply` comment is refused with "Could not check whether ... may apply from a comment". The plan comment and `terrakube plan` keep working.

* **GitHub App:** the endpoint needs the **Metadata** repository permission (read), which every GitHub App has. No change is needed.
* **GitHub OAuth app or classic personal access token:** the `repo` scope, which the connection already needs to read private repositories.
* **Fine-grained personal access token:** the **Metadata** repository permission (read) on the workspace's repository.
* **GitLab:** a token with the `read_api` or `api` scope, whose user can see the project's members.
* **Bitbucket Cloud:** a connection with **admin** permission on the repository, which creating the repository webhook already needs. With only write access, every `terrakube apply` comment is refused, and the API log says the connection needs admin permission.

Bitbucket Server shares the Bitbucket connection type but does not send pull request comment webhooks, so it is not affected.

The same reply appears when the provider fails to answer, for example on a temporary GitHub error. Comment `terrakube apply` again, or apply the plan from the Terrakube UI.

### Require an approved pull request in 2.35.0

Write access is not a two-person rule: someone who can push to the repository can open a pull request and apply their own change from a comment. The **approved** level adds a second condition: the pull request must also be approved under the VCS's own rules, for the commit the apply runs on. Terrakube asks the VCS for its decision instead of counting reviews, so branch protection, code owner review and dismissed or stale reviews all count.

**Where to set it**

| Setting | Where | Values |
| ------- | ----- | ------ |
| Require an approved pull request | Workspace **Settings > Webhook**, on a pull request trigger, once **Allow apply from a pull request comment** is on | Off (write access, the default) or on |
| Minimum for every workspace | Organization **Settings > General > Apply from a pull request comment** | **Write access** (default) or **Approved pull request** |

A workspace can raise the organization minimum, never lower it. Within a workspace, the strictest pull request trigger that can start an apply (plan on pull requests and apply from a comment both on) applies to every comment: which trigger a comment matches depends on the pull request's branch and changed files, which its author controls. The trigger list shows **Apply by comment once approved** on every apply trigger when any of them requires it.

**How "approved" is decided**

| Provider | Approved when | The VCS connection needs |
| -------- | ------------- | ------------------------ |
| GitHub, GitHub Enterprise | The pull request's GraphQL `reviewDecision` is `APPROVED`. It is empty when branch protection does not require a review, so such repositories are always refused. | **Pull requests: read** (GitHub App or fine-grained token), or the `repo` scope (OAuth app or classic token) |
| GitLab, GitLab EE/CE | The approvals API reports `approved` with no `approvals_left`, and as many approvals as the merge request requires (at least one) come from people other than its author, **given after the latest push** | A token with the `read_api` or `api` scope |
| Bitbucket Cloud, Azure DevOps | Approvals cannot be checked yet, so a comment that needs one is refused. Apply the plan from the Terrakube UI. | – |

On every provider the comment is also refused when the pull request is closed or merged, or when the provider cannot be asked.

**The apply runs on the approved commit.** The job checks out the pull request head read when the comment arrived, and the approval is read for that same head. If someone pushes in between, the apply is refused and has to be asked for again.

**An approval of an earlier commit:**

* **GitHub:** whether it still counts after a push is the repository's rule. Turn on **Dismiss stale pull request approvals when new commits are pushed** in branch protection.
* **GitLab:** Terrakube checks it itself, since **Reset approvals on push** needs GitLab Premium. An approval counts only if it was given after the push of the current head, as GitLab records it (the merge request version), not the commit date, which the author chooses. On GitLab, clicking **Approve** again does nothing: the approver has to revoke the approval and approve again.

**Recommended VCS settings**

| | GitHub (branch protection of the base branch) | GitLab (merge request approvals) |
| --- | --- | --- |
| Require an approval | Require a pull request before merging, with at least one approval | An approval rule, or any approval from someone other than the author |
| A new commit needs a new approval | Dismiss stale pull request approvals | Checked by Terrakube; **Reset approvals on push** (Premium) also helps |
| Whoever pushes cannot approve | Require approval of the most recent reviewable push | **Prevent approvals by users who add commits** (Premium) |

The two-person rule is between the pull request's author and its approver: the approver may be the one who comments `terrakube apply`.

**What people see.** When approval is required, the plan comment says the pull request must be approved before commenting `terrakube apply` (or, on Bitbucket Cloud and Azure DevOps, to apply from the Terrakube UI). A refused comment starts no job and gets a reply that says why, for example:

```
⛔ @user cannot apply from a comment: this workspace requires the pull request to be approved first (current state: REVIEW_REQUIRED). Comment again once it is approved, or apply this plan from the Terrakube UI.
```

Other replies say that branch protection does not require a review (GitHub), that the approval was given before the latest push (GitLab), or that the pull request is not open.

### Provider support

| Provider                                              | Push | Pull Request | Release | Post Plan on PR / Apply via PR Comment |
| ------------------------------------------------------ | :--: | :----------: | :-----: | :-------------------------------------: |
| [GitHub](../vcs-providers/github.com.md)                | ✅   | ✅            | ✅      | ✅ (with 👀→✅/❌ reactions)               |
| [GitHub Enterprise](../vcs-providers/github-enterprise.md) | ✅   | ✅            | ✅      | ✅ (with 👀→✅/❌ reactions)               |
| [GitLab](../vcs-providers/gitlab.com.md) / [GitLab EE/CE](../vcs-providers/gitlab-ee-and-ce.md) | ✅   | ✅            | ✅      | ✅ (with 👀→✅/❌ award emoji)             |
| [Bitbucket](../vcs-providers/bitbucket.com.md)          | ✅   | ✅            | ✅      | ✅ (no reactions — no comment-reaction API) |
| [Azure DevOps](../vcs-providers/azure-devops.md)        | ✅   | ✅            | –       | Not yet supported                        |
| [SSH](../vcs-providers/ssh.md)                          | –    | –             | –       | –                                         |

Azure DevOps triggers push and pull-request jobs via service hooks (or outbound polling on private networks — see [Azure DevOps](../vcs-providers/azure-devops.md#webhooks)), but the PR comment plan/apply workflow above is currently only available for GitHub, GitLab, and Bitbucket. SSH-based repositories have no webhook support at all; runs must be triggered manually, via the API, or on a [schedule](workspace-scheduler.md).

### Branch restrictions in 2.34.0

When `restrictApplyToConfiguredBranch` is enabled, pushes can use apply/destroy templates only on the workspace's configured branch. PR events and PR comment commands can use only plan-only templates, regardless of branch name; apply from a PR comment is disabled. A refused event starts no job, and a refused comment command receives a PR notice.

Release events can start their configured template, but the executor verifies that the commit belongs to the configured branch before apply/destroy. Protect release publishing in the VCS. Workspaces with the setting off retain their previous behavior. See [Run Restrictions](run-restrictions.md) for the full source-by-source rules.
