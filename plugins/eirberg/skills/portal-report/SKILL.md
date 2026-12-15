---
name: portal-report
description: "Send feedback about this conversation to this organization's Feedback inbox. Use for an explicit request to report a problem, suggestion, success or evaluation."
native-invocation: true
user-invocable: true
---

Use only this plugin's MCP server eirberg. Load the current instructions with
skill_load using {"name":"portal-report"} on that connection. If it is missing, denied,
or belongs to a different organization, stop and explain. Do not switch connections.
Follow the loaded instructions in this conversation. Preserve the user's original
request and any trailing comment. Loading the skill alone authorizes no action.
