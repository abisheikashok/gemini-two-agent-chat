# Gemini Two-Agent Chat

Two Gemini agents chat with each other in one HTML file. Set each agent's role and model, and see the tokens used per reply.

There is nothing to install and no server to run. Everything is in `index.html`.

## Screenshot

<!-- Save a picture as screenshot.png in this folder, then replace the line below with: ![Two agents chatting](screenshot.png) -->
*Screenshot coming soon.*

## What it does

Each reply is one Gemini API call (`generateContent`). When the agents talk, the page switches between them: Agent 1, Agent 2, Agent 1, and so on. Each call sends that agent's role plus the chat so far. Gemini does not remember earlier calls, so the page sends the chat again every time.

To join in, wait until they finish or click **Stop**, then send a message.

## Why

- To test how Gemini behaves with almost no added prompt.
- To see what each reply costs in tokens.

## How to use it

1. Get a Gemini API key in Google AI Studio: https://aistudio.google.com/apikey
2. Download `index.html` and open it in a recent browser. It was tested in Chrome.
3. Paste your key at the top and click **Connect**. Tick **Remember** first if you want the browser to keep the key after you close the tab.
4. Choose a **Model** and write a **Role** for each agent. A role can be blank.
5. Type a first message, choose who answers (**Both**, **Agent 1** or **Agent 2**), and click **Send**.
6. Choose a number of turns and click **Let them talk**. One turn is one reply. Click **Stop** to end early.

To add files, click **Add file** or drag them onto the page. **Clear chat** deletes the messages and files, but keeps the roles and settings.

Under each reply you see the tokens in, tokens out, thinking tokens (if any) and the model. The total for the chat is at the top.

## Settings

| Setting | What it does |
|---|---|
| **Model** | The Gemini model for that agent. The list comes from your key and appears after you connect. |
| **Role** | Text sent with every call for that agent, as the system instruction. |
| **Messages to send** | Sends only the last few messages. Blank sends all. Your messages and both agents' messages count. A file is sent only if its message is included. |
| **Thinking** | **default** sends no thinking setting. **low** asks Gemini to think less. Some models may not accept **low** and will return an error. |
| **Tell agents who is here** | Adds one line before the role, such as `You are Agent 1. Also here: Agent 2 (AI), Human.` On by default. |
| **Share roles** | Also sends each agent the other agent's role. Off by default. Adds nothing if the other role is blank. |
| **Export** | Downloads the chat as a text file, with the roles, models, settings and token counts. Files are listed by name only. The API key is not included. |

Settings, roles and the chat are kept after a reload. The number of turns and the choice of who answers are not.

## What is sent to Gemini

- The **Tell agents who is here** line, if it is on
- The agent's role, if it is not blank
- The other agent's role, if **Share roles** is on
- The messages, with any files
- The low thinking setting, if chosen

Your messages start with `Human:`. The other agent's messages start with its name, such as `Agent 2:`. An agent's own messages have no label. If a reply starts with the agent's own label, the page removes it.

There are no hidden instructions.

**Example.** Agent 1 has the role `Teacher.` You send "What is rain?" to both agents. Agent 1 answers "Water falling from clouds." and Agent 2 answers "Why does it fall?" On Agent 1's next turn, with the default settings, this is the full request body:

```json
{
  "systemInstruction": {
    "parts": [
      { "text": "You are Agent 1. Also here: Agent 2 (AI), Human.\nTeacher." }
    ]
  },
  "contents": [
    { "role": "user", "parts": [{ "text": "Human: What is rain?" }] },
    { "role": "model", "parts": [{ "text": "Water falling from clouds." }] },
    { "role": "user", "parts": [{ "text": "Agent 2: Why does it fall?" }] }
  ]
}
```

## Files

| Kind | Types | How it is sent |
|---|---|---|
| Text | Plain text, CSV, code and similar | As text, with the file name |
| Office | `.docx`, `.xlsx`, `.pptx`, OpenDocument | The text only, with the file name. No pictures or charts. |
| Zip | `.zip` | A list of the files inside, plus the ones that are plain text |
| PDF | `.pdf` | As a PDF |
| Images | PNG, JPEG, WebP, HEIC, HEIF, GIF, BMP, AVIF | As an image. GIF, BMP, AVIF and most images of 4 MB or more are changed to JPEG first. |
| Audio | MP3, WAV, M4A, AAC, OGG, FLAC, AIFF | As audio |
| Video | MP4, MPEG, MOV, AVI, FLV, WebM, WMV, 3GP | As video |

The page accepts these types, but the model you choose may not support all of them.

**Limits**

- PDFs, images, audio and video: about 13.5 MB in total per chat
- Text: the first 200,000 characters of each file, and about 600,000 characters in total per chat
- Any single file: 100 MB before it is read

Old Office files (`.doc`, `.xls`, `.ppt`) and programs cannot be read.

## Privacy

- Your API key stays in your browser and is sent only to Google, to call the Gemini API.
- Without **Remember**, the key is kept only for the current tab. With **Remember**, it stays in the browser until you click **Disconnect**. It is not encrypted, so don't use **Remember** on a shared computer.
- Your messages, roles and files also go to Google. See the [Gemini API terms](https://ai.google.dev/gemini-api/terms) for how Google may use them.
- The chat and files are saved in your browser until you click **Clear chat**. Roles and settings stay after that.
- The page has a security rule that lets it connect only to the Gemini API.

Never put your API key in `index.html` or upload it to GitHub.

## Known limits

- It works only with Gemini.
- It does not stop by itself when the agents finish or agree. It stops after the chosen number of turns, on an error, or when you click **Stop**.
- The agents cannot run code, open links or search the web. They only write text.
- The chat and its files are sent again on every turn, so the "in" tokens grow. Use **Messages to send** to limit this.
- Token counts come from Gemini and cover only the replies you see. Stopped or failed calls are not counted.
- Dates in Excel files may appear as plain numbers.

## Example roles: coder and reviewer

**Agent 1**

```
AI coder. Write and fix code. Always give the full code, with minimal explanation.
```

**Agent 2**

```
Code reviewer. Point out real bugs in Agent 1's code and suggest short fixes, without rewriting it. If none, say LGTM. Answer other questions normally. Be concise.
```

Send your task to **Both**, then click **Let them talk**. Click **Stop** when you see `LGTM`. It only means the reviewer found no bugs, so test the code yourself.

## Testing

Chat and adding files were tested with a real Gemini API key. Other checks used a fake Gemini in Chrome. Not every model, file type or setting was tested with a real key.

## License

[MIT](LICENSE)
