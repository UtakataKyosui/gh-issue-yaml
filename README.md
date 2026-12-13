# gh-issue-yaml

> Design draft: `gh-issue-yaml` is a provisional name. The YAML schema and
> commands below describe the proposal; they are not implemented yet.

A Go-based GitHub CLI extension for creating GitHub Issues from YAML files.
The goal is to review a task plan as YAML, then create the agreed Issues in a
target repository. This extension is intended to be published independently
and reusable across repositories. [`claude-sdk-harness`](https://github.com/UtakataKyosui/claude-sdk-harness)
is a candidate first user; see the [original proposal](https://github.com/UtakataKyosui/claude-sdk-harness/pull/1#discussion_r4904059941).

## YAML proposal

Save a plan as `issues.yml`:

```yaml
issues:
  - id: onboarding
    title: Improve the onboarding guide
    body: |
      Help new contributors get from setup to validating their first change.

  - id: setup-guide
    parent: onboarding
    title: Document local setup
    body: |
      List required tools, installation steps, and how to verify the setup.

  - id: verify-steps
    parent: onboarding
    title: Document validation steps
    body: |
      Explain how to run tests and where to look when they fail.
```

`title` is required and `body` is optional in this proposal. `id` is a unique
identifier within the file; `parent` refers to another Issue's `id`. Whether
parent-child relationships belong in the first release is still undecided.

GitHub's REST API supports adding sub-issues. If this feature is included, the
tool would create the parent and child Issues first, then associate them in a
separate API request. The first version would target Issues in the same
repository. See the [Add sub-issue API](https://docs.github.com/en/rest/issues/sub-issues#add-sub-issue).

## Proposed usage

The command syntax and distribution method are not implemented or finalized.
The following is an example of the intended flow, not a working command:

```sh
gh auth login
gh extension install UtakataKyosui/gh-issue-yaml
gh issue-yaml create --repo OWNER/REPOSITORY issues.yml
```

The extension would validate the full YAML file before creating Issues, then
print the URLs of Issues it created. Creating Issues and associating
parent-child relationships require separate API calls. If a later operation
fails, some Issues may already exist; inspect them before retrying.

## Initial scope proposal

- Create Issues in one specified repository from one YAML file.
- Leave updating, closing, or deleting existing Issues; writing results back
  to YAML; GitHub Projects; and creating Issues across multiple repositories
  out of scope for the first version.

## Open questions

- Confirm the repository name, extension name, supported operating systems,
  and release format.
- Finalize the CLI flags and YAML schema, including whether labels and
  assignees are supported in the first release.
- Decide whether parent-child relationships are in the first release. If so,
  validate missing references and cycles before creating anything.
- Define preview behavior, partial-failure reporting, and duplicate handling
  when a command is run again.
- Decide how to pilot the extension in `claude-sdk-harness`.
