# AI Lead Qualification Workflow (n8n)

An n8n workflow that collects leads from a web form, validates them, uses an AI model to classify each lead as **hot** or **cold**, saves every lead to Google Sheets, and sends the right emails automatically. It also includes an **evaluation (eval) setup** to measure how accurately the AI classifies leads.

---

## How it works

```
On form submission
      │
  Edit Fields  (name, email, message)
      │
     IF  (message not empty, email valid)
   ┌──┴───────────────┐
 true                false
   │                   │
Edit Fields1        Edit Fields2 → Google Sheets (priority = invalid)
   │
Text Classifier (AI via OpenRouter)
   ├── hot  → Google Sheets (priority = hot)
   │          → Gmail: welcome email to the lead
   │          → Gmail: hot-lead alert to the owner
   │
   └── cold → Google Sheets (priority = cold)
              → Gmail: soft welcome email
              → Wait
              → Gmail: follow-up email
```

### Lead types

| Type | When | What happens |
|---|---|---|
| **Hot** | Clear need: specific project, budget, deadline, or asks for a call/quote | Saved to sheet, welcome email sent, owner gets an instant alert |
| **Cold** | Vague, general question, just browsing | Saved to sheet, soft welcome email, follow-up email after a wait |
| **Invalid** | Empty message or invalid email | Saved to sheet with `priority = invalid`, no emails |

---

## Nodes

| Node | Purpose |
|---|---|
| **On form submission** | n8n Form Trigger with fields `name`, `email` (type Email), `message` (Textarea) |
| **Edit Fields** | Maps form data into clean fields |
| **IF** | Checks the message is not empty and the email is valid |
| **Edit Fields1 / Edit Fields2** | Prepare data for the valid and invalid paths |
| **Text Classifier** | AI node that routes each lead to the `hot` or `cold` output |
| **OpenRouter Chat Model** | LLM used by the classifier (e.g. `gpt-oss-120b`) |
| **Append row in sheet** (x3) | Saves hot, cold and invalid leads to Google Sheets |
| **Send a message** (Gmail) | Welcome, alert and follow-up emails |
| **Wait** | Delay before the cold-lead follow-up email |

---

## Setup

### 1. Import the workflow
1. In n8n, create a new workflow.
2. Click the **⋯** menu (top right) → **Import from File**.
3. Select the workflow `.json` file from this repo.

### 2. Add credentials
You need three credentials in n8n:
- **Google Sheets OAuth2**: connect your Google account
- **Gmail OAuth2**: connect the Gmail account that sends emails
- **OpenRouter API key**: get one from [openrouter.ai](https://openrouter.ai). You can swap in OpenAI or Google Gemini instead.

Open each Google Sheets, Gmail and model node and select your credential.

### 3. Create the leads sheet
Create a Google Sheet with these headers in row 1:

| name | email | message | status | priority |
|---|---|---|---|---|

Then select this sheet (and `Sheet1`) in all three **Append row in sheet** nodes.

### 4. Configure the Text Classifier
**Text to Classify** (expression):
```
Name: {{ $json.name }} | Message: {{ $json.message }}
```

**Categories**

| Name | Description |
|---|---|
| `hot` | The lead has a clear need: mentions a specific project, a business problem, a budget, a deadline, or asks for a call, demo, or price quote. |
| `cold` | The lead is just exploring or asking a general question. The message is vague, very short, or has no clear need (like "hi", "test", or "just checking"). |

**Options → System Prompt Template**
```
You are a lead qualification assistant for a business that builds AI chatbots and automation solutions.

Read the lead's name and message, then classify the lead into exactly one of these categories: {categories}

Rules:
- "hot": the lead has a clear need, such as a specific project, a business problem to solve, a budget, a deadline, or a request for a call or quote.
- "cold": the lead is just exploring, asks a general question, writes something vague, or the message is very short or meaningless (like "hi", "test", "just checking").
- If you are unsure, choose "cold".
- Judge only from the message content, not the name.

Don't explain your answer. Only output the JSON, following the formatting instructions below.
```
> Keep `{categories}`. n8n fills it in automatically.

### 5. Update the emails
- In the **hot-lead alert** Gmail node, set **To** to your own email.
- Change the app name and links in the HTML email templates.
- In the follow-up email, the lead's name and email come from the cold sheet node, for example:
  `{{ $('Append row in sheet1').item.json.name }}`

### 6. Set the Wait time
For testing, the Wait node uses a few seconds. **Before going live, change it to 3 days** (or whatever you prefer).

### 7. Go live
1. Click **Publish / Activate** (top right).
2. Open the Form Trigger node and copy the **Production URL**.
3. Share that link or embed it on your website.

> The test URL only works while you click "Execute workflow". Long waits only run when the workflow is active.

---

## Evaluation (testing the AI)

The workflow includes an eval setup that checks how accurately the Text Classifier labels leads.

### Eval flow
```
When fetching a dataset row (Evaluation Trigger)
      │
Text Classifier
   ├── hot  → Check If Evaluating
   │            ├── Normal     → regular hot path (sheet + emails)
   │            └── Evaluation → Set Outputs (actual = hot) → Set Metrics (Categorization)
   └── cold → Check If Evaluating
                ├── Normal     → regular cold path
                └── Evaluation → Set Outputs (actual = cold) → Set Metrics (Categorization)
```

**Check If Evaluating** makes sure test rows never send real emails or touch the real leads sheet.

### Eval dataset
Use `Lead Classifier Eval Data.xlsx` (import it into Google Sheets). Columns:

| name | message | expected | actual |
|---|---|---|---|
| Ahmed | I need a WhatsApp chatbot for my clinic, budget around $500... | hot | *(filled by n8n)* |
| Ayesha | hi | cold | *(filled by n8n)* |

The dataset has 12 rows (5 hot, 7 cold), including tricky cases like "Do you guys make chatbots? Just curious." which should be **cold**.

### Eval node settings
- **Evaluation Trigger**: select the eval sheet → `Sheet1`
- **Set Outputs**: same sheet, output `actual` = `hot` (or `cold`)
- **Set Metrics**: metric **Categorization**
  - Expected Answer: `{{ $('When fetching a dataset row').item.json.expected }}`
  - Actual Answer: `hot` (or `cold`)

### Run the eval
1. Open the **Evaluations** tab (next to Editor / Executions).
2. Click **Run Test**.
3. Each row gets a score of **1** (correct) or **0** (wrong), plus an overall accuracy.

Re-run the eval whenever you change the system prompt, categories or model. If the score drops, the change made the classifier worse.

> If results look outdated, open the Evaluation Trigger and remove any **pinned** data, then run again.

---

## Debugging
Use the **Executions** tab to see every run: when it ran, whether it succeeded, and the exact input and output of every node.

---

## Tech stack
- [n8n](https://n8n.io): workflow automation
- OpenRouter (`gpt-oss-120b`): AI classification
- Google Sheets: lead storage and eval dataset
- Gmail: emails and alerts
