# SynaptaGrid for Claude and Codex

Work in your SynaptaGrid workspace from your AI app: find and change records, set up record types, build and run workflows, see why a run failed, and decide the tasks that wait for you.

This plugin adds two things:

- the **SynaptaGrid connector**, which signs in with your own account
- a **skill** that tells the app which tool to use for what

## Before you start

You need a SynaptaGrid account. [Start a free trial](https://www.synaptagrid.io/pricing) if you have none.

## Install

**Claude Code**

```
claude plugin marketplace add djokodonev/synaptagrid-plugin
claude plugin install synaptagrid@synaptagrid
```

Then type `/mcp`, choose `synaptagrid` and sign in.

**Claude, ChatGPT, Codex, VS Code and others:** follow the steps for your app at https://www.synaptagrid.io/docs/connect.

## Try it

- Which record types do I have in SynaptaGrid?
- Which workflow runs failed this week, and why?
- Create a record type for supplier contracts with a start date, an end date and a contact. Show me the plan first.

## Access and data

- The app works with your account. It can't see or do anything you can't.
- Members can read through the app. An administrator has to allow a member to make changes from it.
- It reaches only the workspaces you belong to. A request for another organization's workspace is refused before any data is read.
- What it does appears in your workspace's audit history under your name.
- Your AI app's permission settings decide whether it asks before it changes data, and it may not ask. In Claude, set the tools to
  'Always ask' to be asked every time. If you also want SynaptaGrid to ask, an administrator can switch off Use MCP
  client approvals in the portal, under AI > Assistants & tools. Changes that need approval then wait for a SynaptaGrid
  prompt; an app that cannot show it cannot run them.
- Deleting a record is different. By default SynaptaGrid asks first, and an app that cannot show that question does not get
  the tool. An organization can allow deleting for connected apps; then SynaptaGrid does not ask.
- It can't change your plan or payment details.
- What the app reads is handled by the app's provider under your agreement with them.

Disconnect at any time: in the SynaptaGrid portal, click your name, then My profile > Security > Connected applications.

[Privacy](https://www.synaptagrid.io/privacy) | [Terms](https://www.synaptagrid.io/terms) | [Security](https://www.synaptagrid.io/security)

## Help

Write to support@synaptagrid.io. Please don't post workspace data in a public issue.

## License

The files in this repository are under the Apache License 2.0. The SynaptaGrid service has its own terms.
