# Fieldnotes

Turn photos and notes from something that happened into a LinkedIn post that sounds like you.

Most post generators start from a topic and give you an essay. Fieldnotes starts from your moment. It looks at
your photos and notes, then writes the post. To make it more yours, it can ask three questions first:

1. **The moment:** one specific second, based on what is in your photos.
2. **The turn:** what changed or surprised you.
3. **The meaning:** what it was really about for you.

## What it does

- Photos, notes and an event link go in. You pick the shape and the length.
- You copy a prompt into the AI you already use (Claude, Grok, any of them) and paste back a short profile, so
  the post sounds like you.
- You get three suggested posts, each built on a different idea it found in your story, with that idea spelled
  out. Each one is complete: headline, body, closing question and hashtags. You can edit, make one stronger, shorten it, make it more personal or try another opening.
- Each draft flags phrases that are not in your material, so you confirm them or cut them.
- It suggests a photo order and says why. Drag to change it.
- The feed preview shows desktop and mobile, with the "see more" cut.
- It searches the web for similar public posts and links to them.
- You copy the draft and post it yourself. Nothing is published for you.

## Run it

You need Node 20+ and [Claude Code](https://code.claude.com) installed and signed in. There is no API key and
nothing to install.

```
npm start
```

Open http://localhost:4321.

## How it works

`index.html` is the interface and `server.mjs` is a small local server. Each step sends your material to Claude
Code in headless mode with a JSON schema, so the answer always has the shape the page expects. The prompts only
allow facts from your photos, notes, profile and answers.

Your work is saved in your browser. Photos and text go to Claude when you press a button, and "Find similar
posts" also runs a web search. The server only accepts requests from your own computer, because every call uses
your Claude plan.

## Limits

- It runs locally. A hosted version needs an API key and accounts.
- Up to 6 photos, no video yet.
- Similar posts come from web search, because LinkedIn has no public search API. Some searches find nothing.
