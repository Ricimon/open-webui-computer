# Open WebUI Computer

This is a fork that fixes critical bugs and adds feature improvements.

Changes compared to upstream:

- The current task's user prompt is always kept even after compaction (Qwen will otherwise throw a Jinja template error).
- Compaction token estimate now accounts for reasoning content.
- Loading a conversation properly sets the last summary checkpoint to the latest one, instead of the earliest one.
- Compaction summary generation sets `enable_thinking` to false, and uses the prompt stream timeout rather than a fixed 15-20s timeout.
- Compaction summary results are now validated and retried if it failed to follow the summary prompt.
- Compaction summary max tokens increased from 1000 to 2000.
- Messages with a compacted summary on them will now show an icon that when clicked, displays the summary contents.
    - To enable this, individual agent steps are saved with their own row ID, rather than saving the entire response under one row ID.
- If the backend LLM reports context exceeded, compaction will auto-run until context fits or there is nothing left to compact. 
- Images displayed by the LLM will be passed as multimodal input back to the LLM.
- Images that are displayed more than once with the same file name will update to their latest file version rather than reusing the cached old image.
- Agent shell commands are ran with bash instead of dash.
- GitBar information loading is taken off the main thread so that it doesn't block main chat UI loading.
- Add reasoning level configuration to the chat Plus menu.
- Add compaction token threshold and keep-percent to the chat Plus menu; keep-percent customizes what percentage of past messages are compacted.
- Response completion audio plays even when chat tab is focused.
- Chat title is now editable.
- Chat tabs now scroll horizontally when extended beyond horizontal bounds.
- (Mobile) Chat tab selection happens only touch-release rather than touch-press.
- The active workspace has its chats expanded underneath in the sidebar by default.
- The default path when adding a new workspace is now `/workspace` rather than `/home/cptr`.
- Reduced first-time workspace load latency by lazily subscribing directory watchers rather than subscribing all watchers recursively.
- Well-known instruction files (`AGENTS.md`, `AGENT.md`, `MEMORY.md`, `CLAUDE.md`) are searched for recursively upwards in a workspace.
- Improved browser performance for long-running conversations.
- `curl`, `ripgrep`, and `unzip` are added as apt-installed commands to the `Dockerfile`.'
- Remove browser speech API usage when speech detection is set to configured STT.
- Add voice map config used with input language detection.

This fork has an accompanying article describing how it interfaces with a local AI setup. Read it here:  
https://www.ricimon.com/setting-up-a-local-ai-workspace/

<br>

# Original Project Readme

**For new setups, we recommend Open WebUI with Open Terminal.** Your AI can edit project files and run shell commands from chat.

[Set up Open WebUI](https://docs.openwebui.com/getting-started/quick-start/) → [Install Open Terminal](https://docs.openwebui.com/features/open-terminal/setup/installation/) → [Connect them](https://docs.openwebui.com/features/open-terminal/setup/connecting/)

## Standalone browser workspace

Open WebUI Computer (`cptr`) lets you edit files, review Git changes, and run a shell or coding agent on your own machine from a browser. Terminal sessions keep running when you close the tab.

![Open WebUI Computer workspace](./demo.png)

### Run locally

```bash
pip install cptr
cptr run
```

Open the URL printed in your terminal if your browser doesn't open automatically. Keep access private. Anyone who signs in has full access to your files and shell.

[Computer docs](https://docs.openwebui.com/ecosystem/computer/) · [License](LICENSE)
