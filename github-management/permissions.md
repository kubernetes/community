# GitHub Permissions

This document is for people requesting access to a repository or team, and for
people reviewing those requests.

GitHub provides a limited permissions model for organizations and repositories.
It lacks granularity, and for the most part is "all or nothing". This doesn't
scale well with the size and velocity of the Kubernetes project.

We have created a number of automated systems/bots to allow us to work around
these limitations. Authorized users can issue [bot commands] to execute actions
against PRs and issues without having direct GitHub access to run these
actions. [OWNERS] files are used to gate approvals to merge, and most merges are
handled by automation. This allows us the flexibility to delegate access to
small or large groups of users, without providing direct write or admin access.

That said, there are some actions that are so infrequent, or so complex that
automation isn't a good fit. There is also a need for a small set of users that
can act as a backstop for setting up and maintaining this automation, and
manual intervention if needed.

## Organization Level Permissions

GitHub provides [two access levels][org permissions] to an organization: owner,
and member.

### Owner

Organization owners have full access to the organization, including the ability
to modify billing information and even delete the entire organization.
Therefore, we are very cautious about giving more people this access than
really need it.

There are certain actions that require org owner access:
- Invite or remove members from the organization (handled by [peribolos])
- Access the organization audit log
- Create new repositories
- Transfer repositories
- Approve GitHub application integrations

In the Kubernetes project, this role is held by the
[GitHub Administration Team].

### Member

Organization members are granted "read" access to all repositories in the org,
are able to be assigned issues and PRs, and are able to mention and join
teams. This is the base level of access to an organization.

Our automation tools look for organization membership as a permissions level
for running certain bot commands. The [bot commands] list details which
commands are restricted to org members.

Org membership is granted as a part of becoming a member of the Kubernetes
community as defined in the [community membership] document.

### Organization Roles

[Organization roles], such as security manager, grant a permission across every
repository in an organization. Roles are assigned to teams, not to individuals,
and must be approved by the [GitHub Administration Team]. See
[how to assign a role][assign role] in the [kubernetes/org] config.

## Repository Level Permissions

GitHub provides several [access levels][repo permissions] to a repository. The
ones we use are described below. Request the lowest level that covers what is
needed.

### Admin

A repository admin has full access to the repository, and is able to modify any
repository-scoped setting, including renaming or deleting a repository,
manually merge code, and override/change branch protection settings. This is a
trusted role, and should only be given to a limited number of senior
maintainers of a repository.

In most cases, this level of access should not be necessary as the majority of
actions will be able to be implemented by automation. Certain actions like
creating a release may still need this level of access.

<!--- TODO(cblecker): Define specific roles that need this. -->

### Maintain

Maintain access includes write access, and also allows editing the repository's
description and topics, limiting interactions, and pushing to protected branches.
It doesn't allow managing access to the repository or deleting it.

This is not the level granted to the `foo-maintainers` teams described in
[Team Guidance](#team-guidance), which get write access.

### Write

Providing direct write access to a repository exposes a number of settings that
are not normally available, including:
- The ability to manually add and remove labels from issues/PRs
- The ability to push new branches
- Manually open and close issues/PRs

While users with write access cannot override branch protection settings and
manually merge PRs, they can manually apply labels like `lgtm`/`approve`,
bypassing normal processes. Write access is being phased out as the majority
of actions are implemented via automation.

### Triage

Triage access allows managing issues and PRs without being able to push code.
This includes assigning, labeling, and closing them. As with write access, labels
like `lgtm`/`approve` can be applied manually, so grant it with the same care.

### Read

This is the default level of access that is provided to org members on every
repo in the organization. Read access allows you to be assigned issues and PRs
in the repository, but that's about it. It is provided by default to every
member in the organization.

## Team Guidance

### Nomenclature

Each organization should have the following teams:

- teams for each repo `foo`
  - `foo-admins`: granted admin access to the `foo` repo
  - `foo-maintainers`: granted write access to the `foo` repo
  - `foo-reviewers`: granted read access to the `foo` repo; intended to be used
    as a notification mechanism for interested/active contributors for the `foo`
    repo
- a `bots` team
  - should contain bots such as @k8s-ci-robot and @thelinuxfoundation that are
    necessary for org and repo automation
- an `owners` team
  - should be populated by everyone who has `owner` privileges to the org
  - gives users the opportunity to ping owners as a group rather than having to
    search for individuals

**NB**: Not all organizations in use today currently follow this team guidance.
We are looking to coalesce existing teams towards this model, and use this model
for all orgs going forward.  Notable discrepancies at the moment:

- `foo-reviewers` teams are considered a historical subset of
  `kubernetes-sig-foo-pr-reviews` teams and are intended mostly as a fallback
  notification mechanism when requested reviewers are being unresponsive.
  Ideally OWNERS files can be used in lieu of these teams.

### Structure and Process

Guidelines on how to create and structure teams are described below:

#### Structure

**Renaming a team**:

To rename a team, add the `previously: <old-team-name>` field to the team
and rename the `name` of the team to the new name.

**Emptying a team**:

Remove a team when it has no members or child teams left, unless it is meant to
be empty between uses, such as a team that is only filled during release windows.
Say so in a comment in the config.

**Creating a team**:

- Unless a member is part of the [@kubernetes/owners] team, they needed to be
  added to the `members` list in the team. Members of the
  [@kubernetes/owners] team *must* be added to the `maintainers` list because
  of how the GitHub API works.
- The `privacy` of a team *must* be `closed`.

#### Process

A new team can be created or a member can be added to a team by
creating a PR against the [kubernetes/org] repo. The PR must say why the
change is needed, and be approved by the relevant `OWNERS` or the SIG leads.

For example, addition of a member to `foo-maintainers` must be approved
by the `OWNERS` of the repo `foo` or the leads of the SIG associated
with the repo.

[assign role]: https://git.k8s.io/org/admin/README.md#organization-roles
[bot commands]: https://go.k8s.io/bot-commands
[community membership]: /community-membership.md
[GitHub Administration Team]: /github-management/README.md#github-administration-team
[Organization roles]:
https://docs.github.com/en/organizations/managing-peoples-access-to-your-organization-with-roles/using-organization-roles
[org permissions]:
https://help.github.com/articles/permission-levels-for-an-organization/
[@kubernetes/owners]: https://github.com/orgs/kubernetes/teams/owners
[kubernetes/org]: https://github.com/kubernetes/org
[OWNERS]: /contributors/guide/owners.md
[peribolos]: https://sigs.k8s.io/prow/cmd/peribolos
[repo permissions]:
https://help.github.com/articles/repository-permission-levels-for-an-organization/
