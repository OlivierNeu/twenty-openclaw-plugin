---
title: Implementation reference
aliases:
  - twenty-openclaw-plugin reference
tags:
  - reference
  - openclaw
  - twenty
  - crm
---

# Implementation reference

This document is the reference for what the plugin does. A change of behaviour
starts here, then reaches the code. The table under
[Reference implementation](#reference-implementation) is checked against the
code on every change.

## Role

The plugin lets an OpenClaw agent read and change the content of a Twenty CRM:
people, companies, opportunities, notes and tasks, custom objects and their
fields, dashboards, and workflows.

It is meant for an operator who wants an agent to work in the CRM without
giving it free rein. The agent only reaches the workspaces the operator has
listed, and a person approves each destructive operation before it happens.

## How it works

1. The operator declares the address of the Twenty server, an access key, and
   the list of workspaces the agent may use. One of them is the default. A
   default that is not in the list is refused when the plugin starts.
2. The agent calls one of the operations the plugin offers. Each operation
   states whether it only reads or also changes data.
3. Before any request leaves, the plugin checks the target workspace against
   the list. A workspace that is not listed is refused without contacting the
   server.
4. When the read-only switch is on, every operation that changes data is
   refused in the same way.
5. For an operation on the approval list, the plugin asks OpenClaw to obtain
   the approval of a person. The request shows what is about to be done. It is
   refused if nobody answers within ten minutes. By default the list covers
   every destructive operation and the execution of workflows.
6. The request is sent to Twenty and the result is returned to the agent in a
   uniform shape.

The operator can change the approval list, or empty it to turn approvals off.

## Interfaces

The place of this repository among the other systems is described in the
internal architecture notes (private).

The plugin receives:

- from OpenClaw: its configuration, the calls made by the agent, and the
  decision of the person who approves or refuses an operation;
- from the Twenty server: the records, the data model, the dashboards and the
  workflows of the allowed workspaces.

The plugin provides:

- to the agent: operations to read, create, update and delete CRM content;
- to OpenClaw: approval requests for the operations on the approval list;
- to the Twenty server: authenticated requests limited to the allowed
  workspaces.

## Reference implementation

| Identifier | Element | Locations |
| --- | --- | --- |
| `twenty-openclaw-plugin#config.workspace-allowlist` | Configuration resolution, with the list of allowed workspaces and its default | `src/config.ts` |
| `twenty-openclaw-plugin#client.guard` | Twenty client that refuses unlisted workspaces and writes in read-only mode | `src/twenty-client.ts` |
| `twenty-openclaw-plugin#approval.hook` | Human approval before an operation on the approval list | `src/hooks/approval.ts` |
| `twenty-openclaw-plugin#tools.factory` | Common construction of the operations offered to the agent | `src/tools/_factory.ts` |
| `twenty-openclaw-plugin#tools.metadata` | Operations on the data model: objects and fields | `src/tools/metadata.ts` |
| `twenty-openclaw-plugin#tools.dashboards` | Operations on dashboards, tabs and widgets | `src/tools/page-layouts.ts` |
| `twenty-openclaw-plugin#tools.workflows` | Operations on workflows | `src/tools/workflows.ts` |

## Detailed documentation

| Element | Document |
| --- | --- |
| Configuration and allowed workspaces | [README, "Configuration"](../README.md#configuration) |
| Approval | [README, "Approval gating"](../README.md#approval-gating-before_tool_call) |
| List of operations | [README, "Tools"](../README.md#tools) |
| Data model operations | [README, "Twenty Metadata API"](../README.md#twenty-metadata-api-10) |
| Dashboards | [README, "Dashboards"](../README.md#dashboards-12-tools) |
| Workflows | [README, "Workflows"](../README.md#workflows-25-tools) |
| Twenty API descriptions used as reference | `twenty-core-openapi.json` and `twenty-metadata-openapi.json`, in this folder |
| History of changes | [CHANGELOG](../CHANGELOG.md) |

## Known gaps

Recorded on 2026-12-10. These documents are listed, not corrected, by the
change that introduced this reference.

- The README announces "Twenty 2.1" as the tested server version, while the
  CHANGELOG entry for 0.8.4 states compatibility with Twenty v2.2 to v2.4. The
  version actually tested today is not stated in one place.
- The README gives the OpenClaw compatibility as 2026.4.0 and later, while
  `package.json` requires 2026.5.0 and later.
- Before this change, `docs/` held only two API descriptions in JSON and no
  written documentation. Nothing states which Twenty version they come from.
- `package.json#files` lists an `examples` folder that does not exist.
- The CHANGELOG mixes English and French entries.
- `package-lock.json` is out of step with `package.json` for the `openclaw`
  development dependency: `npm ci` fails and the workflows fall back to
  `npm install`. The installed `openclaw` version therefore varies: the
  workflow installed 2026.12.7 on 2026-12-10 and passed, while a local install
  that resolved 2026.6.35 failed `npm run typecheck` and `npm run build` on
  the plugin entry point (TS2742).
- The workflows reference actions by version tag, not by commit hash.
