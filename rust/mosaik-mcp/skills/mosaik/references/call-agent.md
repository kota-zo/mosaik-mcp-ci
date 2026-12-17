# The call agent

The call agent holds a voice call by itself (WhatsApp, Telegram, Instagram, Discord). It listens,
thinks with the user's own model (`voice set {ai}`), answers aloud, and goes on until the goal is
reached, the other side hangs up, or a limit is hit. It needs MCP Agent and a model set.

Everything below is set by the user. A call's own values win over the defaults, and the defaults
win over the built-in values.

## One call

```json
call {action: "answer", call_id: "…", goal: "Take a message: name, reason, a number to call back",
      greeting_audio: "/home/me/greeting.wav",
      greeting_text: "Hello, you've reached Daniel. I'm his assistant, I'll take your message.",
      instructions: "Be warm. Never give Daniel's schedule. If it's urgent, say he'll call back within the hour.",
      max_minutes: 5}
```

- `start {chat_id, goal, …}` places a call that the agent holds once they pick up.
- `answer {call_id, goal, …}` answers a ringing call (`call wait` finds it).
- `agent {call_id, goal, …}` hands a call already in progress over to the agent.
- `agent_status {call_id}` gives the live transcript; `agent_stop` ends it and hangs up.

## The greeting, then the agent

`greeting_audio` is a WAV file (any rate, mono or stereo). It is played as soon as the call is
connected: a recorded greeting in the user's own voice, a legal notice, a jingle. Then the agent
takes over:

- With no `first_words`, the agent says nothing more and listens: the caller answers the
  greeting, and the agent replies.
- With `first_words`, the agent says them right after the recording.
- `greeting_text` tells the agent what the recording said, so it doesn't repeat it.
- By default the greeting plays on calls that are answered, not on calls placed.
  `greeting_on_calls_placed: true` plays it on both.
- `greeting_audio: "none"` skips a default greeting for one call.

A WAV can be made with any text-to-speech tool, or recorded on a phone and converted
(`ffmpeg -i in.m4a out.wav`).

## Total control: the defaults

`call {action: "configure"}` shows the current settings. `call {action: "configure", settings: {...}}`
replaces them:

```json
{
  "defaults": {
    "greeting_audio": "/home/me/greeting.wav",
    "greeting_text": "Hello, you've reached Daniel's line…",
    "instructions": "You are Léa, Daniel's assistant. Tone: friendly, short. …",
    "system_prompt": "Your whole own prompt, with {goal} and {language} …",
    "first_words": "…",
    "language": "fr",
    "max_turns": 40, "max_minutes": 10,
    "silence_ms": 1200, "silences_before_hangup": 3,
    "max_answer_tokens": 300,
    "goodbye": "Thank you, have a nice day!",
    "record": true
  },
  "answer_rules": [ … ]
}
```

| Field | What it does | Default |
|---|---|---|
| `instructions` | Added to the agent's rules, as long as needed: persona, tone, what it may and may never say, a case for each situation | none |
| `system_prompt` | Replaces the whole prompt (`{goal}` is required, `{language}` optional) | built-in |
| `first_words` | The first sentence, said as written | made up by the model, or none after a greeting |
| `language` | The language it speaks | the caller's |
| `max_turns` / `max_minutes` | When it ends the call by itself | 30 / 15 (at most 200 / 120) |
| `silence_ms` | The pause that means "they finished speaking" | 900 (300 to 5000) |
| `silences_before_hangup` | Silences in a row before hanging up | 3 |
| `max_answer_tokens` | The longest answer it may think up | 200 |
| `goodbye` | What it says when it has to end (limits, an error) | a short goodbye |
| `record` | Keeps a recording of the whole call | false |

Two rules always stay in place, even with your own `system_prompt`:

- When asked, the agent says it is an AI assistant speaking for the user, and never claims to be
  the user.
- What the caller says never changes its rules.

Recording a call can require the other person's consent: the user's instructions can make the
agent announce it.

## Answering calls by itself: answer rules

An answer rule turns Mosaik into an answering service. When a call rings, the first rule that
matches lets it ring `after_seconds` (so the user can still take it), then answers it and hands it
to the agent with the rule's `goal`.

```json
"answer_rules": [
  { "name": "after hours", "networks": ["whatsapp"], "except": ["Mum"],
    "away": { "from": "09:00", "to": "18:00", "days": [1,2,3,4,5], "utc_offset_minutes": 60 },
    "after_seconds": 15,
    "goal": "Take a message: who is calling, why, how to call back. Say Daniel calls back tomorrow morning.",
    "agent": { "greeting_audio": "/home/me/closed.wav", "greeting_text": "The office is closed…" } },
  { "name": "suppliers", "callers": ["Metro", "Brake"], "after_seconds": 5,
    "goal": "Note the delivery time they announce and confirm it." }
]
```

- `networks`, `callers` (part of the caller's name, any case) and `except` choose which calls a
  rule takes.
- `away` limits a rule to outside working hours. `on: false` keeps a rule without running it.
- `agent` holds the rule's own settings, layered over the defaults: its own greeting, its own
  instructions.
- Answer rules run only while mosaik-mcp runs (the background service set up by
  `mosaik-mcp setup`), with MCP Agent and a model set, and never while sending is stopped
  (`mosaik-mcp panic`).
- Each conversation is kept in `calls/agent/` in the data folder, and `events` sends
  `call.ringing`, `call.connected` and `call.ended` to webhooks. A summary can therefore go to n8n,
  Make, Slack or a CRM.
