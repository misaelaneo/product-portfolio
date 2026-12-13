# Paso — client paperwork, step by step

**Customer:** a family import/export business that ran all client paperwork through WhatsApp chats.
**My role:** product definition, spec, naming and brand, design, and building it end to end.
**Status:** live at [holapaso.com](https://holapaso.com) and used by the first customer. For them it cut active client communication by 35%+ and sped up service delivery by 20%+.

![Staff dashboard](images/dashboard.png)

## The problem

From the [PRD](PRD.md), three pains came up again and again:

1. Clients send photos (PNG/JPEG) when the business needs PDFs.
2. Staff tell clients about every status change by phone or text, by hand.
3. Documents and updates get lost in WhatsApp scrollback, and nothing shows where each job stands.

## The product

- Staff build **workflows**: stages that run in order, each holding steps that happen side by side, with forks where an answer decides the path.
- Each client job follows one workflow, so staff and client see the same map.
- Clients act from **one private link with no login**, usually opened from WhatsApp. Photos become PDFs automatically and land on the right step.
- The interface is in English and Spanish. It also has voice messages and a "Listen" button for clients who don't read well.

| Workflows: each one's shape at a glance | The workflow editor |
|---|---|
| ![Workflows](images/workflows.png) | ![Workflow editor](images/workflow-editor.png) |

| A job, as staff see it | The same job as a live map |
|---|---|
| ![Shipment detail](images/shipment.png) | ![Shipment flow](images/shipment-flow.png) |

| The client's upload link (Spanish) | The client's map of their job |
|---|---|
| <img src="images/client-upload-es.png" width="300" alt="Client upload link"> | <img src="images/client-journey.png" width="300" alt="Client journey"> |

*Design boards with sample data. The live app follows this design.*

## Key product decision

The spec planned the **WhatsApp Business Cloud API** from day one. I built it and tested it, but didn't ship it in the first release. Instead, staff sent each client a private link from their own WhatsApp, with the message already written for them.

- **Why:** clients kept the number they already knew. The first release needed no Meta business verification, template approval or provider fees, and family chats on that number never touched the system.
- **Trade-off:** sending a notification took one tap instead of zero, and photos dropped straight into the chat weren't captured automatically.
- **What happened next:** the API code stayed in the repo, so once the product proved its value, automated WhatsApp notifications and reminders were an upgrade, not a rewrite. Today they go out from a consenting staff member's WhatsApp Business number, and an AI agent uses the same channel to send clients status updates and ask for the steps still missing.

## AI: Paso inside Claude (MCP server)

I built Paso an **MCP server**, so a team can run Paso from Claude: "set up a Mexico import workflow with a hazmat fork", "what's waiting on clients this week?", "approve the packing list for MX-2417". ([PRD addendum](PRD.md#addendum-ai-and-mcp-built-after-v1))

- **Two modes.** *Headless* works on the data alone. *Bridge* drives the person's open Paso window: changes appear as they happen, and Claude can see which page they're on and open one for them.
- **The whole product as tools:** workflows, stages and steps, clients and their links, jobs, and the amounts recorded on steps.
- **Safe by design:** OAuth sign-in ("paste the address, press Connect, allow it"), every tool scoped to what that person may see, and read-only tools marked as such.
- **Why MCP instead of a built-in chatbot:** owners already ask an assistant first. MCP meets them there, with no Paso-specific AI to build or maintain.

Other assistive features: a document scanner that turns photos into clean multi-page PDFs, and a **Listen** button and voice messages for clients who don't read well.

## Designing conditional workflows

Real paperwork forks: hazardous cargo needs a permit, motorcycles need different forms than trucks. I explored three ways to add conditions right on the workflow map (a plus on the line, lanes per answer, and answer "wires"), then combined lanes and wires.

![Work lanes with wires](images/conditional-logic-lanes.png)

## Naming and brand

I named the product and built its identity. **Paso** means *step* in Spanish, and it is pronounced the same in English. It says what the product does, isn't tied to shipping, fits an app icon, and comes with its own line: *"Paso a paso. Step by step."* The mark is any workflow's map tidied into stairs, and the lime square is always the next step.

| The name, and the alternatives I rejected | Mark and logo |
|---|---|
| ![Brand names](images/brand-names.png) | ![Brand mark](images/brand-mark.png) |
| **Colour, type and voice** | **In use, across trades** |
| ![Brand system](images/brand-system.png) | ![Brand in use](images/brand-in-use.png) |

## Documents

- [PRD](PRD.md): purpose, users, v1 scope and non-goals, architecture, data model, error handling, testing approach, open items
- [Product brief](product-brief.md): users, positioning, operating context and product principles
- [Go-to-market plan](GTM.md): from one family business to small service teams with client paperwork
