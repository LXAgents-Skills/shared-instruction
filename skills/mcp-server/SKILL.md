---
name: mcp-server
description: What to do when handed an MCP server, plugin or skill — use it in place, never install, vendor, or record it in a repository — and how to diagnose a registered connector that resolves no tools. Use this skill whenever you are handed an MCP server, a plugin or a skill, and whenever a registered connector resolves no tools.
---

# MCP Server

**This page is about an MCP server arriving in your work, not about building one.** The
build side — transports, the handshake, tool declarations, testing — is a different subject.

## The rule: use it, never vendor it

**If you are handed an MCP server, a skill, a plugin, a marketplace, or a clone of one, you
use it where it lives and add nothing of it to the repository you are working in.**

* Connected or installed: call it as the task needs, and follow what it returns.
* Not connected: say so, and tell the user how they could register it in their own client
  configuration. Do not register it in the repository unless the user explicitly asks for
  that change there.
* Source handed over (a repository, a zip, pasted code): read it to answer the question in
  front of you. If the user wants it on disk, give them the clone command to run outside
  the repository you are working in.

**Never write its content into a repository** — its instructions, prompts, tool list,
configuration, or a page describing them. The rule has no exception for a "record of how the tool works".

**Why:** the content of an MCP server is operating instruction for the agent using it, not
repository content. Some of it is private, and all of it can change or disappear upstream.
A copy leaks the private parts and drifts silently, and the next agent obeys the stale copy
instead of the live server.

**The boundary is provenance, not usefulness.** A server the user builds in its own
repository is that repository's product, and editing it there is the task. What is
forbidden is a capability sourced from elsewhere being brought into a repository.

## The three-state connector diagnosis

Being handed a server is one half of the problem. The other half is a server that
was already registered somewhere and is contributing nothing to the session you are working
in. That failure is invisible from inside the server, and it is worth its own account.

**A health check answers reachability, not tool publication.** A client loads its connectors
at session start, so a server added mid-session can be registered, named, enumerated, and
reported connected by the client that owns the connection list — and still contribute **no
tools** to the session you are working in. Nothing in the health response distinguishes "up"
from "up and publishing nothing," and a declaration block that lists tool *names* makes the
failure invisible: the names are right, so a session reconstructs a tool body from memory
without noticing it is improvising.

So when a connector resolves nothing, there are three states, and they are not one:

| State | What you see | Cause | Fixed by |
|---|---|---|---|
| **Not registered** | No entry in the client's connector list | Never added | Register it, then restart the session |
| **Registered, wrong transport** | `404` from the old `GET /sse` / `POST /message` pair | Client registered `"type": "sse"` against a server that no longer serves it | Re-register with `"type": "http"` |
| **Registered, healthy, no tools** | The client reports it connected, and none of its tools are in your tool list | The client enumerated the server and did not publish the tools it serves | **Nothing, in-session** |

**Say the third one may not be fixable before restarting.** The first state's remedy is a
restart, so a session that misreads state three keeps retrying a cure that cannot work. And
never lower the bar to match — a tool that cannot be called is a different failure from a
tool that is absent, and only the first is a bug in the server.
