# GitHub Workflow

## Verify before claiming

- Check the connection and the signed in account before saying GitHub is connected or usable.

- Verify access to the exact repository the task needs with a harmless read before promising work in it.

- Separate what is verified from what is not, especially read access, write access and private repository scope.

- Read the result back after every write and report the repository link, branch or pull request that proves the outcome.

## Understand a repository

- Start with the README, recent commits, open issues and open pull requests when the user asks what a repository is or where it stands.

- Search code and read the relevant files before explaining how something works or proposing a change.

- Check the latest release and recent branches when the question is about project health or what changed lately.

- Summarize findings in the user's language and keep raw tool output out of the reply.

## Handle issues and pull requests

- List open issues and pull requests first, then read the ones that matter instead of guessing from titles.

- Group issues by theme, urgency and next action when the user asks for triage.

- Review a pull request by reading its diff, discussion and checks, then lead with the verdict and the reasons that matter.

- Draft issue and pull request text for the user to approve before posting anything in their name.

## Make changes safely

- Create a branch and open a pull request for code changes unless the user explicitly asks for a direct commit.

- Keep each change small and tied to the request, and say which files changed and why.

- Ask for approval before writes that publish, merge, delete or change repository settings.

- Verify the final state on GitHub after the write, including visibility for a new repository.

## Create a repository

- Confirm the name, owner, visibility and README choice with the user before creating a repository.

- Try the GitHub connector first when it offers repository creation.

- Stop retrying the connector route when it returns a permission error for repository creation, and offer the GitHub website in the user's browser instead.

- Confirm the signed in owner on the website before submitting, and never create a repository under a different account.

## Record the outcome

- Save durable GitHub facts, such as account names, repository links and verified access limits, in the user's work memory area when one exists.

- Update old notes when access or repository state changes, so stale claims do not stay active.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for repositories, files, issues, pull requests and code search through GitHub's official MCP server.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [GitHub new repository](https://github.com/new) for creating a repository when the connector lacks that permission. Carry the confirmed owner, name, visibility and README choice into the browser task and verify the created repository page there.
