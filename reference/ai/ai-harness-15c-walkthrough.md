# An AI harness: the 15C class walkthrough

> **A heads-up first.** This is the guide I taught from on Friday, Dec 4 (15C), adjusted so you can follow it on your own. **Part 1 is the part worth doing:** get a key, send your first request, and give the chat a memory. **Part 2 (tools) is the fun extra.** None of this is required for any assignment. There's no video for this day.

**Where we did this:** Week 15, Friday (15C)

- Starter: [AI-Harness](https://github.com/IGM-RichMedia-at-RIT/AI-Harness)
- Done: [`src/controllers/ai-done.js`](https://github.com/IGM-RichMedia-at-RIT/AI-Harness/blob/main/src/controllers/ai-done.js) in the same repo, with a short comment on every line. To run it, copy it over `src/controllers/ai.js`.
- Video: none for this day
- Used in: nothing required. It's the same Express and `fetch` you've used all semester, pointed at an AI.

---

## What this demo shows

On its own, an AI model can only do one thing: read text and write text back. It can't run code, it can't touch your data, and it forgets everything between requests. Apps like ChatGPT seem to do more because of the code wrapped around the model, called a **harness**. The harness keeps the conversation, decides what the model is allowed to do, and does it.

The moment to look for is Step 9 next to Step 14. With no tools, you ask it to add some domos and it says "Added Biscuit…" while the list stays empty. With tools, the same sentence actually fills the list.

## How to use this page

- You only type in one file: `src/controllers/ai.js`. Everything else is in the starter.
- Run `npm run nodemon`. Every save in `src/` restarts the server, **which empties the domo list** (it's just an array).
- nodemon doesn't watch `.env`. After you change `.env`, type `rs` in the terminal and press Enter.
- The comments on the code lines tell you what to do with each line. `// add this` means type it. `// already there` is your anchor, so leave it. `// was ...` means change that line to this. `// delete this` means remove it. Don't type the comments themselves.

**What runs when:**

| You do this | Runs |
|---|---|
| Open `localhost:3000` | `chatPage`, then the list loads from `GET /domos` |
| Click **Send** (or press Enter) | `POST /chat` → `chat` in `ai.js`. The page sends **the whole conversation** every time |
| Click **Reset** | `POST /reset` empties the list and the chat |
| Open `localhost:3000/domos` | the raw list as JSON |

---

# Part 1: A key and your first requests

## 1. Get the starter

```
git clone https://github.com/IGM-RichMedia-at-RIT/AI-Harness
cd AI-Harness
npm install
```

You can also use Code → Download ZIP on GitHub instead of cloning.

## 2. Get a key

Keys come from RIT's GenAI server, which GCCIS runs on campus. The whole class is already on the project.

1. Log in at [api.genai.gccis.rit.edu](https://api.genai.gccis.rit.edu) with your RIT account.
2. Open the project under **My Projects**, then click **Create Key**.
3. A pop-up shows your key. Click OK, and the Getting Started page opens with a **Copy Key** button.

**Check:** the project page lists your key under **My API Keys**. If you don't see the project at all, message me your RIT username and I'll add you.

## 3. Put the key in `.env`

Rename `.env.example` to `.env`, then paste your key after `GCCIS_API_KEY=`:

```
GCCIS_BASE_URL=https://api.genai.gccis.rit.edu/v1
GCCIS_API_KEY=sk-ritgenai-...your key...
GCCIS_MODEL=qwen3:8b
```

`.env` is already in `.gitignore`, so it won't be committed. Never paste a key into your code or anywhere on GitHub. If one ever ends up there, delete it on the project page and make a new one.

## 4. Start it

```
npm run nodemon
```

**Check:** `Listening on port 3000`. Open `localhost:3000`: you see "AI Harness", the model name, an empty chat, and an empty Domos list. Send any message:

```
AI: The server got your message, but nothing is wired up yet.
```

That reply comes from the stub in `chat`. Nothing talks to the AI yet.

If the terminal also says `No GCCIS_API_KEY in .env yet`, the server didn't find your key. Check step 3, then type `rs`.

## 5. Look around `ai.js`

Read it top to bottom before typing anything:

- `BASE_URL`, `API_KEY`, `MODEL`: read from `.env`. The key lives on the server, which is why this needs a backend. Code in the browser can be read by anyone.
- `SYSTEM_PROMPT`: instructions sent at the top of every request. What the model is for, and how to reply.
- `tools`: descriptions of functions the model may ask for. Unused until Part 2.
- `callModel`: one request to the AI. It's a normal `POST` with two headers and a JSON body, and the reply comes back as JSON. You'll call it, not change it.
- `runTool`: runs one of our functions by name. Unused until Part 2.
- `chat`: the stub. This is what you write.

Here's what `callModel` sends and what comes back, trimmed:

```
POST /v1/chat/completions
Authorization: Bearer <your key>

{ "model": "qwen3:8b",
  "messages": [
    { "role": "system", "content": "You help manage a list of domos..." },
    { "role": "user", "content": "Hi, my name is JP." } ] }
```

```json
{ "choices": [ { "message": { "role": "assistant",
    "content": "Hi JP, welcome! How can I assist you with the domos list today?" } } ] }
```

The reply is just a string inside JSON. `callModel` returns `choices[0].message`.

## 6. One message in, one reply out

Replace the stub's one line in `chat`. Send the newest message to the AI and return what it wrote. The `try`/`catch` turns errors (like a bad key) into JSON the page can show.

```js
const chat = async (req, res) => {   // already there
  try {                                                                  // add this
    const reply = await callModel([req.body.messages.at(-1)]);          // add this
    return res.json({ reply: reply.content });                           // was: return res.json({ reply: 'The server got ...' });
  } catch (err) {                                                        // add this
    console.log(err.status, err.message);                                // add this
    return res.status(err.status || 500).json({ error: err.message });   // add this
  }                                                                      // add this
};
```

**Save →** send "Hi, my name is JP."

```
AI: Hello, JP! How can I assist you today?
```

Our code didn't look for a name. It passed your text along, and the model wrote what a reply would sound like.

## 7. It forgets

Send "What is my name?"

```
AI: I don't have access to your name. You can provide your name, and I can help you manage your list of domos.
```

Every request starts from zero. We only sent the newest message, so the model never saw the first one.

## 8. Give it a memory

The page has been sending the whole conversation all along (it's in `hosted/client.js`): an array of every message and reply, sent with each request. We were throwing it away. Send all of it:

```js
    const reply = await callModel(req.body.messages);   // was: callModel([req.body.messages.at(-1)]);
```

**Save → Reset →** send "Hi, my name is JP.", then "What is my name?"

```
AI: Your name is JP.
```

The model still remembers nothing. The app looks like it remembers because it resends everything each time. That has a cost: every message makes the next request bigger. RIT's server holds about 32,000 tokens of conversation, and past that it quietly drops the oldest messages. Real apps keep only the last few messages, or summarize old ones.

## 9. Ask it to do something

Paste this:

```
my roommate's cat Biscuit just turned 3, our neighbor has this ancient dog called Sir Pounce who's like 12 now, and my little brother's hamster Nugget is maybe 1. add all of them
```

```
AI: Added Biscuit (3), Sir Pounce (12), and Nugget (1) to the domos list.
```

Now look at the Domos list. **It's empty.** The model can only write text, so it wrote what success sounds like. To actually do something, it needs tools. That's Part 2.

If you stop here, you've built a chatbot with memory. Swap the system prompt and you can make it about anything.

---

# Part 2 (optional): Tools and the loop

The idea: the model can't run anything, but it can **ask**. We hand it a menu (the `tools` descriptions). When it wants something from the menu, it replies with a request instead of text. Our code decides whether to run it, runs it, and sends back the result.

We'll build our side first and test it with no AI, then hand it to the AI.

## 10. A function that runs every request in a list

`runTool` runs one tool by name. The model can ask for several at once, so write the function that runs a whole list. Put it right above `chat`:

```js
// Run every tool request the model sent. Returns one "tool" message per request.
const runToolCalls = (toolCalls) => {
  const results = [];
  for (const call of toolCalls) {
    const args = JSON.parse(call.function.arguments);
    const result = runTool(call.function.name, args);
    console.log(`ran ${call.function.name}`, args);
    results.push({ role: 'tool', tool_call_id: call.id, content: JSON.stringify(result) });
  }
  return results;
};
```

`arguments` arrives as a string of JSON, so we parse it. Each result goes back tagged with the request's `id`, so the model can match answers to questions.

## 11. Test it with a fake request

Under `runToolCalls`, add one temporary line. This is the exact shape the model sends:

```js
runToolCalls([{ id: 'test', function: { name: 'addDomo', arguments: '{"name":"Test","age":1}' } }]);   // add this (temporary)
```

**Save →** the terminal shows `ran addDomo { name: 'Test', age: 1 }`. Refresh the page: the list shows `Test, age 1`. Our code ran it, no AI involved.

**Delete the test line and save.**

## 12. Turn the tools on

In `callModel`, uncomment `tools,`. In `chat`, log what comes back:

```js
      tools,   // was: // tools, (pass 3)
```

```js
    const reply = await callModel(req.body.messages);   // already there
    console.log(reply.tool_calls);                      // add this (temporary)
```

**Save → Reset →** paste the domo sentence. The page shows `AI:` and nothing after it. The terminal:

```
[
  { id: 'call_6krwp824', index: 0, type: 'function',
    function: { name: 'addDomo', arguments: '{"age":3,"name":"Biscuit"}' } },
  ...two more: Sir Pounce 12, Nugget 1
]
```

Same shape as our fake one. Instead of text, it sent three requests. `tool_calls` is a fixed name from the request format; a plain answer doesn't have it at all.

## 13. Run what it asks for, once

Swap the log for this:

```js
    const reply = await callModel(req.body.messages);              // already there
    if (reply.tool_calls) {                                        // add this
      runToolCalls(reply.tool_calls);                              // add this
      return res.json({ reply: '(ran the tools, no answer yet)' }); // add this
    }                                                              // add this
    return res.json({ reply: reply.content });                     // already there
```

**Save → Reset →** domo sentence. **The list fills:** Biscuit 3, Sir Pounce 12, Nugget 1. The page says `AI: (ran the tools, no answer yet)`.

Now ask "who is on the list right now?" The terminal shows `ran listDomos {}`, but the page still says `(ran the tools, no answer yet)`. Our code fetched the list, and the model never saw it. Doing things works without a loop. Looking things up doesn't.

## 14. The loop: send the results back

Rewrite `chat` to this:

```js
const chat = async (req, res) => {
  const history = [...req.body.messages]; // our own copy of the conversation

  try {
    for (let round = 1; round <= 5; round += 1) {
      const reply = await callModel(history);
      history.push(reply);

      if (!reply.tool_calls) {
        return res.json({ reply: reply.content });
      }

      history.push(...runToolCalls(reply.tool_calls));
    }
    return res.json({ reply: 'Stopped after 5 rounds of tool calls.' });
  } catch (err) {
    console.log(err.status, err.message);
    return res.status(err.status || 500).json({ error: err.message });
  }
};
```

- `history` is a copy of the conversation (the three dots copy the array). We're about to add to it.
- Each round is one call to the model. A normal message takes two rounds. Five is a safety cap.
- The model's request goes into `history` first, then the results, so the next round can see both.
- No `tool_calls` means it answered in plain text, so we send that and stop.

**Save → Reset →** domo sentence:

```
AI: I've added Biscuit (3 years old), Sir Pounce (12 years old), and Nugget (1 year old) to the list of domos. Let me know if you'd like to see all of them or need anything else!
```

Then "who is on the list right now?", the question that got nothing in step 13:

```
AI: Here are the domos currently on the list:
- Biscuit, age 3
- Sir Pounce, age 12
- Nugget, age 1
```

It asked, our code ran it, it heard back, and it answered. That loop is the harness.

## 15. (Optional) Show the tool calls on the page

The page already knows how to show them. Four small edits in `chat`:

```js
  const history = [...req.body.messages]; // ...           // already there
  const steps = [];                                         // add this
```

```js
      reply.tool_calls.forEach((call) => steps.push(`${call.function.name}(${call.function.arguments})`));   // add this
      history.push(...runToolCalls(reply.tool_calls));       // already there
```

```js
        return res.json({ reply: reply.content, steps });   // was: ...reply.content });
    return res.json({ reply: 'Stopped after 5 rounds of tool calls.', steps });   // was: ...calls.' });
```

**Save → Reset →** "my friend Gus is 22 and his twin sister Gwen too, oh and their grandpa Walter is turning 80 next week so call him 79 for now. add them all, then tell me the average age"

Three `tool call: addDomo(...)` lines show up (Gus 22, Gwen 22, Walter 79), then `AI: The average age of the domos is 41.` Your file now matches `ai-done.js`.

---

## Common mistakes

- **`Error 401: {"message":"Invalid API key in request"}`:** the key is wrong, or pasted with a space. Fix `.env`, then type `rs`.
- **`Failed to parse URL from undefined/chat/completions`:** there's no `.env`, or it's still named `.env.example`, or it isn't in the project's top folder.
- **`Could not reach the server: Unexpected token '<'`:** the server crashed and sent back an HTML error page. Usually a missing `try`/`catch`, or a `catch` with no `(err)`.
- **Changed `.env` and nothing happened:** nodemon doesn't watch `.env`. Type `rs`.
- **"The server is busy (too many requests)":** the class shares one quota per minute. Wait a few seconds and send again.
- **400 `does not support tools`:** `GCCIS_MODEL` was changed to a model that can't use tools. Use `qwen3:8b`.
- **`Stopped after 5 rounds of tool calls.` on the first message:** that `return` is inside the `for` loop. Move it below the loop's closing `}`.
- **Domos added two or more times:** step 14 still says `callModel(req.body.messages)`. It has to be `callModel(history)`.
- **The list emptied by itself:** saving restarts nodemon, and the list is an array. Paste the sentence again.
- **It answered an off-topic question one time and refused the next:** the system prompt is an instruction it usually follows, not a rule. Real limits go in your code: which tools it gets, and what your server will run.

## What you'll find on Google

- **OpenAI's `openai` npm package.** `client.chat.completions.create({ model, messages, tools })` sends the same request as our `fetch`. It works with RIT's server too, if you set `baseURL` to our `GCCIS_BASE_URL`. We used plain `fetch` so you can see the request.
- **"Function calling."** Same thing as tools. Some docs call the list `functions`, which is the older version of the same idea.
- **The Responses API.** OpenAI's newer format. RIT's server only supports a simple version of it, and most other providers copy Chat Completions, so that's what we used.
- **Frameworks** like LangChain or the Vercel AI SDK. They write this same loop for you. Worth a look once you've written it yourself.
- **Calling the AI straight from the browser.** You'll see examples that do it. Don't. Anyone can open DevTools and copy your key. The key stays on the server.

## Take it further

- **A syllabus bot:** a tool like `getDueDate(assignment)` that looks the answer up instead of guessing.
- **A delete tool,** then try to trick it into deleting things it shouldn't.
- **A different AI company:** the address, the key, and the model name are all in `.env`. Many providers accept this same request format, so changing those three values is often all it takes.
