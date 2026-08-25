# What AI Fun Questions Does

AI Fun Questions puts a small card on your site. It shows a technology riddle, gives the visitor a box to type an answer into, and reveals the AI's punchline once they submit. Then they can ask for another one.

That is the whole feature. What makes it worth explaining is the decision underneath it.

## There is no joke database

Most "fun" widgets ship with a hundred jokes in an array and pick one at random. Visitors see a repeat on the third visit and stop looking.

This plugin has no bank to exhaust. When a visitor opens the widget, your server asks an AI provider for one new question, right then. The question and its punchline are held in a WordPress transient for ten minutes, and then they are gone. Nothing is written to a jokes table, because there is no jokes table.

Two consequences follow, and both matter:

- **Every question costs something.** Each widget load is one API call to whichever provider you configured. On a busy page that adds up — see the cost page when it is written, and consider self-hosting with Ollama.
- **The plugin is only as good as the model behind it.** A small local model tells weaker jokes than a large hosted one. That is a knob you control.

## What the visitor sees

1. The card appears and says "Thinking of something funny…" while it fetches.
2. A question appears, with a hint underneath.
3. They type an answer and press **Submit Answer**.
4. Their answer is echoed back alongside **the AI punchline**.
5. **Next Question** fetches a fresh one.

No login, no cookie, no account. The widget works for logged-out visitors, which is the point — it is meant for public pages.

## The punchline is never in the page

This is the part worth knowing if you are wondering whether a curious visitor can just read the answer from the page source. They cannot.

When the question is delivered to the browser, the punchline is deliberately left out of the response. It stays on your server, in the transient, until the visitor posts an answer back. Only then is it released, and only once per question.

So "view source" shows a question and a hint, and nothing else. There is a dedicated page on this coming later, but that is the shape of it.

## What it never stores

- **Not the questions.** Ten-minute transient, then discarded.
- **Not the answers.** A visitor's typed answer is echoed back to them in the same response and never written anywhere.
- **Nothing that identifies the visitor.** No account, no cookie, no tracking.

The only thing the plugin writes to your database is a small rate-limiting table, which holds counters — not content, and not anything that identifies a person.

## What you need to run it

- WordPress 6.4 or newer, PHP 7.4 or newer
- An AI provider: a self-hosted Ollama instance, an OpenAI-compatible endpoint and key, or a Hugging Face token
- Somewhere to put `[ai_fun_question]`

Next: **[[Installing the Plugin]]**.
