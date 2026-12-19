---
name: eirberg
description: "Eirberg's skills, company context and connected tools. Use when the user mentions Eirberg or @eirberg, asks to set up or check the Eirberg connection, or asks for work that one of Eirberg's skills covers."
---

# Eirberg

This plugin connects to Eirberg at https://portal.vitverk.is/o/eirberg/mcp through the MCP server named `eirberg`.
Work for Eirberg only through that server's tools. Tool names below are the server's own; a client
may add a prefix, so match each tool by the end of its name.

## Check the connection

1. Find the `eirberg` server's tools; a client may hold them back until searched for. Call
   `whoami` and check that it names Eirberg.
2. If the tools are missing or ask for sign-in, the person signs in in the browser at https://portal.vitverk.is:
   in Claude Code with `/mcp`, choosing `eirberg`; in Codex with `codex mcp login eirberg`.
   Never ask for a password, code or token in the conversation.
3. What the person may do is decided at https://portal.vitverk.is on every call. A tool that is refused stays
   refused; say so and point to https://portal.vitverk.is rather than working around it.

## Skills

Eirberg's skills in this plugin:

- `eirberg-skills` (version 10): Hjálpaðu starfsfólki Eirbergs að greina tímafrek handvirk verkefni, sýna hvernig verk eru unnin, kanna hvað má einfalda eða sjálfvirknivæða, finna og læra að nota færni (skills), breyta endurteknu verkefni í skipun, móta kennslu og framkvæmd út frá sama dæmi, búa til eða bæta skill, prófa drög og leggja til að persónuleg færni nýtist fleirum. Notaðu líka þegar spurt er „hvað eru skills og hvernig byrja ég?“, „er þegar til skill fyrir þetta?“ eða „hvernig kenni ég aðstoðarmanninum þetta?“
- `portal-documents` (version 1): How to write a document with visuals (illustrations, comparisons, charts, demonstrations) in this organization's library, and how to use one that cannot be drawn here. Use before writing or organizing documents.
- `portal-report` (version 1): Send feedback about this conversation to this organization's Feedback inbox. Use for an explicit request to report a problem, suggestion, success or evaluation.
- `portal-sites` (version 1): How to write and publish a site in this organization's look: the style kit's structure and classes, icons, charts, data from tools, built-in forms and the publishing steps. Use before writing, changing or publishing a site.
- `vorustjornun` (version 6): Notaðu þegar starfsfólk Eirbergs eða Stuðlabergs biður um vörustjórnun, skrifar /vorustjornun með eða án verkefnis eða vill læra á stærðartöflur, finna, stofna, tengja, leiðrétta eða yfirfara stærðartöflur á vörum eða kanna og laga birtingu vörumerkja, vörumerkjasíðna og lógóa á vefnum.

Eirberg may have published newer versions or new skills since. Call `skill_list` (through
`tools_read`) before following one of these, and when it shows a newer version, or a skill that
fits better and is not here, load it with `skill_load` and follow that instead.

## Context and changes

- Company documents are reached with `context_search` and `context_read`.
- Before a change, name what it changes (the document, skill, site or record) and ask when more
  than one fits.
- Several organizations may be connected. Use another organization's tools only when the person
  asks for that organization, and never mix their data.
- Reply in the language the person writes in.
