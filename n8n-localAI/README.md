# N8N Workflows in Locally run A.I.

## Introduction: 
Originally thought as a bot to answer telegram messages, it ended up being a project easy to escalate. The published version covers from the basics of installing an AI in your own system to automatization of answers based on a spreadsheet. From the point where this ends, you should be able to understand how to automate features and interact with Google Services


### Setup
- N8N - Workflow automation
- Ollama - Local AI Model
- Ngrok - public URL (allows access to the workflow)



### Summary
The chatbot uses the workflow by connecting to n8n. In there, it will find a workflow in which its contents will be processed to generate an output. The processing is done by Ollama running llama3.2:3b model. The message first gets info from a spreadsheet to then feed it through an LLM Chain block to the model, which will produce the output with the information it needs to send to Telegram API.

### How it works
- Telegram Chatbot sends the message from its API to the workflow
- The contents of the message + the spreadsheet are fed to the LLM Chain
- The LLM Chain will process those inputs with the instructions in its configuration and generate a prompt for the model
- Ollama model will process the prompt, generate a response and send it back to the LLM Chain, from where it will go back to the Chatbot through Telegram's API
<img width="1269" height="735" alt="image" src="https://github.com/user-attachments/assets/d111921d-8acb-48fe-b746-858079aeb054" />

### Reproduce it

**Requirements:** Windows · Node.js · a Telegram account · a Google account

**1. Local AI (Ollama)**
- Install from https://ollama.com
- Pull a model: `ollama pull llama3.2:3b`
  - Use a *non-thinking* model here. A thinking model (e.g. qwen3.5) returned **empty output** once it was fed the spreadsheet data.


**2. n8n**
- Run `npx n8n` → open http://localhost:5678
- Import `workflow.json` (⋯ menu → **Import from File**) to load the full workflow.

**3. Telegram bot**
- In Telegram, message **@BotFather** → `/newbot` → copy the token.
- In n8n, create a **Telegram credential** with that token (used by the Trigger and Send nodes).

**4. Expose n8n with ngrok** (so Telegram can reach localhost)
- Install: `winget install ngrok.ngrok`, then `ngrok update`.
- `ngrok config add-authtoken <your-authtoken>` (from the ngrok dashboard).
- `ngrok http 5678` → copy the public `https` URL.

**5. Start n8n pointed at ngrok** — see **Start commands** (`WEBHOOK_URL` + `N8N_PROXY_HOPS`).

**6. Google Sheet (editable knowledge base)**
- Create a sheet with two columns: `name` and `description` (one fact per row).
- Connect Google in n8n (OAuth2):
  - Google Cloud Console → new project → enable **Google Sheets API** + **Google Drive API**.
  - OAuth consent screen → **External** → add your email as a **Test user**.
  - Create **OAuth client (Web application)** → add n8n's redirect URL under **Authorized redirect URIs** → paste **Client ID + Secret** into n8n.
- Point the **Get row(s) in sheet** node at your sheet.

### Node configuration

**1. Telegram Trigger**
- Credential: Telegram account (your bot token)
- Trigger On (Updates): `Message`

**2. Get row(s) in sheet** (Google Sheets)
- Credential: Google Sheets OAuth2
- Operation: `Get Row(s)`
- Document: `By URL` → your Google Sheet URL
- Sheet: `From list` → your tab (e.g. Sheet1)

**3. Limit**
- Max Items: `1`
  - (Collapses the sheet's many rows to one item, so the chain runs once — not once per row.)

**4. Basic LLM Chain**
- Source for Prompt (User Message): `Define below`
- Prompt (User Message):
  `{{ $('Telegram Trigger').item.json.message.text }}`
- Chat Messages → **Prompt 1**:
  - Type: `System`
  - Message:
    ```
    You are the assistant for the restaurant. Answer using ONLY this info:

    {{ $('Get row(s) in sheet').all().map(i => i.json.name + ': ' + i.json.description).join('\n') }}

    If something isn't covered, say you don't have it. Reply in Spanish, concise.
    ```
- Model: (attached sub-node) Ollama Chat Model

**5. Ollama Chat Model** (attached to the chain's Model slot)
- Credential: Ollama account → Base URL `http://localhost:11434` (no `/v1`)
- Model: `llama3.2:3b`

**6. Send a text message** (Telegram)
- Credential: Telegram account
- Resource: `Message`  ·  Operation: `Send Message`
- Chat ID:
  `{{ $('Telegram Trigger').item.json.message.chat.id }}`
- Text:
  `{{ $json.text }}`
- Additional Fields → **Append n8n Attribution: OFF**

### Walls I Hit 


### Security considerations

- **Local = private.** The model runs on my machine, so business data never leaves it.
- **The bot is publicly reachable.** Anyone with the bot's username can message it and consume my compute. A `chat.id` whitelist (an IF node after the trigger) locks it to approved users.
- **The ngrok tunnel is a public attack surface** while it's running.
- **Secrets:** never commit tokens/keys; rotate anything exposed; sanitize the `workflow.json` export and every screenshot before publishing.

### Start commands 
```powershell
ngrok http 5678
$env:WEBHOOK_URL="https://<new-ngrok-url>/"   # paste whatever ngrok gives you (changes each run)
$env:N8N_PROXY_HOPS="1"
npx n8n start
```
Run this commands one at the time

### Conclusion

