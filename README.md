# n8n-nodes-hitl-stack-agent

An [n8n](https://n8n.io) community node that sends an AI agent's answer to
**Cerebro** for **human-in-the-loop review** — without pausing your workflow.

When this node runs, it sends the agent's answer (and, optionally, the upstream
question and context) to Cerebro, which turns it into a **review case** for a
human to approve or correct. The workflow **continues immediately** — the
execution is never parked — so the review happens out-of-band rather than
blocking the run.

[Installation](#installation) · [Quick start](#quick-start) ·
[Credentials](#credentials) ·
[Operations](#operations) · [Node parameters](#node-parameters) ·
[Output](#output) · [Example workflow](#example-workflow) ·
[Compatibility](#compatibility) · [Resources](#resources)

---

## Installation

Follow the
[community node installation guide](https://docs.n8n.io/integrations/community-nodes/installation/)
in the n8n docs.

**In the n8n UI (self-hosted):**

1. Go to **Settings → Community Nodes** and click **Install**.
2. Type the exact package name `n8n-nodes-hitl-stack-agent` into **npm Package Name**.
   There is no search box: n8n installs by name. (The **Browse** button only opens
   npm's website in a new tab.)
3. Tick **I understand the risks of installing unverified code from a public
   source** and click **Install**.

Only the instance owner or an admin can install community nodes, and community
nodes must be enabled on your instance.

**Manually (npm):**

```bash
npm install n8n-nodes-hitl-stack-agent
```

After installation the **HITLStackAgent** node appears in the nodes panel.

## Prerequisites

- A running n8n instance (self-hosted, or n8n Cloud once the node is verified).
- A **Cerebro** account with an API gateway Base URL, an API key, and at least
  one agent configured to route answers to human review. Refer to your Cerebro
  documentation for how to set up an agent and enable reviews.

## Quick start

A complete walk-through, from creating an agent in Cerebro to a human reviewing
an answer from n8n. It takes about ten minutes.

### Part 1 — Get your Cerebro agent, URL and API key

The node sends every review to a Cerebro **agent**, so you need an agent, your
gateway's **Base URL** and an **API key** before you set up n8n.

Cerebro has two addresses. Do not mix them up:

| What | URL | Used for |
| --- | --- | --- |
| **Cerebro review app** (web UI) | https://hitl-frontend.icydesert-76825898.southindia.azurecontainerapps.io | Sign in here in a browser to create agents and API keys and to review answers (Parts 1 and 3). |
| **Cerebro URL** (API gateway) | `https://cerebro-stg-apim.azure-api.net` | The **Base URL** in the n8n credential (Part 2). |

#### Step 1. Create the agent

Open the Cerebro review app at
https://hitl-frontend.icydesert-76825898.southindia.azurecontainerapps.io, sign in, and open the **Agents** tab, which lists every agent in your
organisation. Click **+ Onboard agent**.

![Cerebro Agents tab listing agents with a + Onboard agent button](https://raw.githubusercontent.com/agentstackai/n8n-nodes-hitl-stack-agent/main/docs/images/agent-0-agents-tab.jpg)

Enter an **Agent Name** (it must be unique in your organisation), set **API** to
**OTLP/HTTP (recommended for n8n)**, and click **Create Agent**. OTLP/HTTP agents
are set up automatically, so there is no trace to upload and no fields to
configure. The new agent then appears in the **Agents** tab with status **Ready**.

![Cerebro Agent Onboarding with the name and OTLP/HTTP selected](https://raw.githubusercontent.com/agentstackai/n8n-nodes-hitl-stack-agent/main/docs/images/agent-1-details.jpg)

#### Step 2. Use the Cerebro URL

The Cerebro URL (the **Base URL** in the n8n credential) is:

```
https://cerebro-stg-apim.azure-api.net
```

This is the Cerebro API gateway, not the web address of the review app.

#### Step 3. Create an API key

In the Cerebro review app open **Settings → API keys** and click **+ Create key**. Give the
key a name (for example `n8n`). Under **Agents**, tick the agent you created, or
leave all unticked to allow every agent. Click **Create key** and copy the key
straight away. You enter it in n8n in step 5, and you can create a new one at any
time.

![Cerebro Create API key dialog with a name and agent selection](https://raw.githubusercontent.com/agentstackai/n8n-nodes-hitl-stack-agent/main/docs/images/agent-2-api-key.png)

### Part 2 — Set up the node in n8n

#### Step 4. Install the node

In n8n go to **Settings → Community nodes → Install a community node**. Type the
package name `n8n-nodes-hitl-stack-agent`, tick the acknowledgement box and click
**Install**.

![Install community nodes dialog with the package name entered](https://raw.githubusercontent.com/agentstackai/n8n-nodes-hitl-stack-agent/main/docs/images/01-install.jpg)

#### Step 5. Create the Cerebro credential in n8n

You need the Cerebro URL from step 2 and the API key from step 3.

1. In n8n open **Overview** and select the **Credentials** tab.
2. Click **Create credential**.
3. In the search box type `Cerebro` and choose **Cerebro API**, then click
   **Continue**.
4. Fill in the form:
   - **Base URL**: `https://cerebro-stg-apim.azure-api.net`
   - **API Key**: paste the key you copied in step 3. n8n hides it as you type.
5. Click **Save**. n8n tests the connection straight away and shows
   **Connection tested successfully** when the URL and key are right. If the test
   fails, check the Base URL has no extra path and that the key has not been
   revoked, then use **Retry**.
6. Optionally rename the credential at the top (for example `Cerebro account`), then
   close the dialog.

You can also create the credential from the node itself: open **HITLStackAgent**,
click the **Credential** field and choose **Create new credential**. The form is
the same.

![Cerebro API credential form with Base URL and API Key fields](https://raw.githubusercontent.com/agentstackai/n8n-nodes-hitl-stack-agent/main/docs/images/02-credential.jpg)

#### Step 6. Build the workflow

Create a workflow with three nodes in a row:

**Chat Trigger → AI Agent (with a chat model) → HITLStackAgent**

Add **HITLStackAgent** after the AI Agent: click the **+** on the AI Agent's
output and search for `HITLStackAgent`. The AI Agent produces the answer; the
HITLStackAgent node sends it to Cerebro.

![Workflow: When chat message received, AI Agent with Anthropic Chat Model, HITLStackAgent](https://raw.githubusercontent.com/agentstackai/n8n-nodes-hitl-stack-agent/main/docs/images/03-workflow.jpg)

#### Step 7. Configure HITLStackAgent

Double-click the HITLStackAgent node and set:

1. **Credential** — the Cerebro credential from step 5.
2. **Operation** — leave as **Send for Review**.
3. **Agent Name or ID** — pick your agent from the list (loaded live from
   Cerebro). Reviews are grouped under this agent.
4. **Include Upstream Context** — keep this on, so the reviewer sees the
   question as well as the answer.
5. **Context Depth** — leave at `2`.

![HITLStackAgent settings: credential, operation, agent, context options](https://raw.githubusercontent.com/agentstackai/n8n-nodes-hitl-stack-agent/main/docs/images/04-node-settings.jpg)

#### Step 8. Run it

Open the chat (**Open chat**) and ask the agent something, for example
*"In one sentence, what is an exchange policy?"*. The AI Agent answers and
HITLStackAgent sends the question and answer to Cerebro. **The workflow does not
wait for the review**; it carries on straight away.

Open HITLStackAgent in the execution to check the result. `status: pending` means
Cerebro accepted the answer and a review case was opened. Note the `traceId`; it
identifies this case in Cerebro.

![HITLStackAgent output showing the answer and a review object with status pending](https://raw.githubusercontent.com/agentstackai/n8n-nodes-hitl-stack-agent/main/docs/images/05-node-output.jpg)

If `status` is `unconfirmed` or `failed`, see [Output](#output).

### Part 3 — Review the answer in Cerebro

#### Step 9. Open the review queue

Open the Cerebro review app
(https://hitl-frontend.icydesert-76825898.southindia.azurecontainerapps.io), sign in
and open **Review Queue**. Click **Pending** to
list cases waiting for a decision. The case from step 8 is there. The **Agent
Name** column shows the agent you picked in the node, the **User Question** column
shows the question that was asked, **Time** shows the date and time, and its
**Trace ID** matches the `traceId` from the n8n output. Use the **All Agents**
dropdown to show only one agent's cases.

![Cerebro Review Queue filtered to Pending cases](https://raw.githubusercontent.com/agentstackai/n8n-nodes-hitl-stack-agent/main/docs/images/06-review-queue.jpg)

#### Step 10. Open the case

Click the case ID. The **Action Detail** page shows:

- **Agent Name**, **Trace ID**, and the date and **Time** of the case.
- **User Question** — what the user asked the agent.
- **Agent Answer** — the answer from your AI Agent, which is what you are
  reviewing.
- **Agent Action** — the type of review case.
- **Field Review** — everything the node sent, including the agent name, the
  question (`user_query`) and the agent's answer (`gen_ai_completion`).

![Cerebro Action Detail page showing the user question and the extracted fields](https://raw.githubusercontent.com/agentstackai/n8n-nodes-hitl-stack-agent/main/docs/images/07-review-case.jpg)

#### Step 11. Make a decision

Read the **Agent Answer**. Optionally add feedback next to any
field, then choose **Approve Action**, **Reject Action** or **Request Changes**.
The decision is recorded in Cerebro against the trace.

![Cerebro case with the agent answer and the Approve, Reject and Request Changes buttons](https://raw.githubusercontent.com/agentstackai/n8n-nodes-hitl-stack-agent/main/docs/images/08-review-decision.jpg)

> The review happens outside n8n. The node never pauses the execution and does
> not receive the decision back; use Cerebro to see what was approved or
> rejected.

> Screens in Parts 1 and 3 come from the Cerebro review app and may look different in
> your Cerebro deployment.

## Credentials

This node uses a single credential type: **Cerebro API** (`cerebroApi`).

| Field | Required | Description |
| --- | --- | --- |
| **Base URL** | yes | Root of your Cerebro API gateway. No default — set it explicitly so your key and review data are never sent to an unintended environment. |
| **API Key** | yes | Your Cerebro API key. |

The credential test verifies that the Base URL and API key are valid. The key
is only used to authenticate with your Cerebro gateway; it is never forwarded to
agents or included in the node output.

## Operations

The node has a single behaviour: **send the current item to Cerebro for review
(non-blocking)**. It does not pause or resume the execution.

- It must receive **exactly one input item** per execution. To review a batch,
  put a **Loop Over Items** node upstream.
- The agent's answer is read from the item's `output` field; the question shown
  to the reviewer is taken from the upstream context (see parameters below).

## Node parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| **Agent Name or ID** | options (loaded from Cerebro) | – | Which Cerebro agent the review belongs to, so cases can be grouped per agent. Choose from the list, or supply an ID via an expression. Required. |
| **Include Upstream Context** | boolean | `true` | Also look back at the preceding nodes so the reviewer sees the **question**, not just the answer. |
| **Context Depth** | number | `2` | How many nodes back to walk when context is enabled. `2` covers an AI Agent and whatever fed it. Higher values include more of the workflow. |

## Output

The node passes the input item through and adds a `review` object describing what
was sent:

```json
{
  "output": "…the agent answer…",
  "review": {
    "mode": "cerebro",
    "status": "pending",
    "agentId": "ag_...",
    "traceId": "…correlation id…",
    "delivered": true,
    "acceptedSpans": 1
  }
}
```

- `status` is `"pending"` only when Cerebro accepted the answer for review.
  `"unconfirmed"` means the gateway timed out (502, 503, 504 or a timeout), so a
  review case may or may not exist — check Cerebro before assuming it was lost.
  `"failed"` is a definite error. A delivery problem never reads downstream as
  "awaiting human input".
- `delivered` / `acceptedSpans` reflect Cerebro's response. Delivery is
  best-effort: a transport error is reported on the item (with `error`) rather
  than throwing, so a telemetry hiccup doesn't fail your workflow item. The node
  waits up to 60 seconds for Cerebro and does **not** retry, because a retried
  trace could open a duplicate case.
- `traceId` lets you correlate the n8n run with the Cerebro review case.

## How it works

```mermaid
flowchart LR
  A[Upstream AI Agent] -->|answer| B(HITLStackAgent)
  B -->|answer + question| C[Cerebro Services]
  B -->|item + review marker| D[Next node]
  C -.->|opens a case| E[Human reviewer]
```

The node collects the agent's answer (and, optionally, the upstream question and
context) and hands it to **Cerebro**, which handles reviewing internally and
opens a case for a human. How Cerebro processes and routes that data is its own
concern — this node treats it as a black box and does not wait for the review.

## Example workflow

```
Chat Trigger → AI Agent (+ chat model) → HITLStackAgent → (next steps)
```

1. The AI Agent produces an answer on `output`.
2. **HITLStackAgent** (with an Agent selected and *Include Upstream Context* on)
   sends the question + answer to Cerebro and continues.
3. A reviewer sees the case in Cerebro; your workflow proceeds in parallel.

## Compatibility

- Requires n8n `1.x` or newer (`n8nNodesApiVersion: 1`).
- Node.js `>=20`.
- No run-time dependencies — the node uses only the `n8n-workflow` peer API and
  Node's built-in `crypto`.

## Limitations

- Handles one item per execution (use **Loop Over Items** for batches).
- The agent's answer must be on the item's `output` field.
- The question shown to the reviewer is read from an upstream item (within
  **Context Depth**) that has a `chatInput`, `input`, `query` or `question` field,
  as a Chat Trigger provides. If the question exists only in the AI Agent's own
  prompt setting, the reviewer sees the answer without the question.
- Model name and token usage are not captured in an *AI Agent + chat-model
  sub-node* topology, because n8n does not expose sub-node output to downstream
  nodes.

## Resources

- [n8n community nodes documentation](https://docs.n8n.io/integrations/community-nodes/)
- [Creating nodes](https://docs.n8n.io/integrations/creating-nodes/)

## License

[MIT](LICENSE.md)
