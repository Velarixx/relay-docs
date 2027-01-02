# AI assistant, AI agents and translation

[Documentation](README.md) › AI assistant

The AI assistant and message translation are Enterprise features. With a licence that includes them, you turn them on
with two settings under **Administration → Messages and files**:

- **The assistant:** a summary button in threads, "What did I miss?" and **Ask** on the home page, and reply suggestions
  for livechat agents. It only uses what the person who asks may read, and never deleted messages, encrypted rooms or
  internal livechat notes.
- **Translation:** "Translate" in a message's menu, into the reader's language. In customer conversations, Lockroom can
  also translate [agents' answers](livechat-channels.md#answers-in-the-customers-language-enterprise) into the
  customer's language.

## Who does the work

Choose this under **Administration → AI assistant**:

- **Built in** (the default) does not need an account and does not send anything to others. Summaries list who took part
  and the main points, and translation uses a small English–Dutch word list. Use it to try the features, but do not rely
  on it.
- **A language model.** Fill in the URL of any server that supports the OpenAI-compatible API, up to and including
  `/v1`, the model's name, and a key if the server needs one. This works with models you host yourself (for example
  `http://ollama:11434/v1`) and with hosted services. The same model can also translate.
- **A translation service** that supports the LibreTranslate API, which you can also host yourself.

Lockroom stores keys encrypted and never shows them again. If you choose an outside service, people see which host their
text is sent to, next to the button that sends it. The settings page shows how many requests were sent each day and how
many tokens they used. If the service does not answer, the person who asks gets an error and nothing else is affected.

Under the same settings you can also set:

- **Fallback models**, which Lockroom asks in the order you set if the model above does not answer. Each has its own URL,
  model and key.
- **A model per feature**: Ask, summaries, reply suggestions, translation and AI agents can each use a different model
  of the main provider. If empty, Lockroom uses the main model.
- **Monthly limits** in tokens per user and per AI agent. When someone has used up their limit, the assistant tells them
  so until the next month. The settings page shows this month's use per user and per AI agent.
- **Keep prompts and answers** (off by default). While it is on, you can read the last hundred prompts and answers on
  the settings page. While it is off, Lockroom does not keep them.

## Customer conversations

With the assistant on (Enterprise), a customer conversation gets two things when it closes: a short summary that only
agents see, next to the agent's own closing note, and the livechat tags that fit it, chosen from the tags managers
allow. The assistant only uses what the customer saw, and not the internal notes. The customer never receives the
summary.

## AI agents

**Administration → AI agents** (Enterprise) defines AI agents: bots with instructions that answer
when someone mentions them in a room they serve, in a thread under the question. Give each a
username, a name, instructions, the rooms it serves and the tools it may use: search, reading
a thread, posting, setting a reminder and ticking off a workflow task.

Every tool runs with the permissions of the person who asked, so an AI agent never finds or does more than they could
themselves. Lockroom records each use: who asked, what the tool used and whether it was allowed, but not the text. While
somebody is signed in through [your own portal](sign-in-with-lockroom.md#lockroom-in-your-own-portal), an AI agent does not do
anything for them that needs the permissions of an administrator. An AI agent needs a language model (see above). Its
use counts towards its own monthly limit and that of the person who asks. AI agents never answer bots, including each
other, and never work in encrypted rooms. If an AI agent ticks off a workflow task with a slash command, a person still
has to run the command.

[Security and data flows](security.md) also lists what the assistant sends and where.
