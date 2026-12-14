# SpiReatonConnector
This is overall connector description.

[Licence](https://github.com/tambetvali/SpiReatonConnector/blob/main/LICENCE.md) Document tells you this is all under CC BY-NC-SA 4.0; CoPilot was looking for ***CC Scientific Edition*** by best match, so this is what I give you.

***SpiReaton*** is my social account, primarily at [GitLab](https://gitlab.com/tambetvali/); but GitLab does not have enough free AI time and connectors so some things of this, eventually come here.

# Content

I found this format useful for Laegna and SpiReason, and what is left over from code when it's cleaned up, plus additional work which is later used at main website, is covered here.

Connector is Free and Open Source, and:
- Is set up for spireason and it's website and github connectivity.
  - Particularly, the user profile is set up for it.
- Users, if they want, set up for themselves:
  - Their own account profile is set up at main screen.
    - Here, I only allow some 100kb of user profile data; then they must link to:
      - Another host of same connector.
    - Their user messages might get lost if I optimize the limited database usage:
      - We make it possible to have copy of older messages inside their own system, and it's used automatically at spireason's main website then as connector, but not it's own pluglet; it shows your own older messages and keeps sync with main website.
        - Connector is stateless: it works best in such connection.
          - Alternative connection types added should be:
            - Github repository; could contain profile, attachments, link lists etc. in json or mson format
            - Neocities website with plugin token; could contain the same
  - Our connector registers our website lists and teaches AI to work with them;
    - User can do the same with their own bot on HuggingFace.

We work through:
- Interconnected networks, where user needs to add ring with spireason's website, which adds automatic ring towards the user:
  - Two rings connect their main or secondary networks, each having separate channel lists but same usernames.
  - By default, user's main network is Laegna if they download Laegna version, or they can download personalized version.

Most Laegna Specific data will be in configurations and Theme, optional hard-coded specifics might follow.

# Mson

I work through Markdown to make json like alternative Markdown format, which would be standard:

```markdown
# Titles
  ## Subtitles

  Metatags, attachments, mimes related to title.
```

Instead of current Markdown behaviour, this would turn into title card.

```
[😊]# Smile Bullet
```

Bullet lists could have custom characters and numbers.

```
[💡]> Block with lamp thumbnail on left.

      Some additional content for the block.
```

Codes:

```
# [ThisCard.md](This Card is the Title)
```

This creates /ThisCard.md url attachment which opens this chapter:
- This format is called mson, because it also initializes variable of this name

Mime:

```
[Content-Type]! text/plain; charset="UTF-8"
```

Could the named block in just e-mail format be unambigious:
- This will be mapped directly under the last chapter where this was encoded

```
--boundary-123
Content-Type: text/plain; charset="UTF-8"; name="note.txt"
Content-Transfer-Encoding: base64
Content-Disposition: attachment; filename="note.txt"

SG9sYSBtdW5kbyEg8J+YgA==

--boundary-123--
```

Each chapter is a node in JSON, and defines dictionary subitem:
- Chapter name or code gives the dictionary item name
- Chapter content is inside
- Other tree exists, where chapter code gives it's full or partial title etc.
  - Metadata is stored under specially named key or customized position.

Code blocks:

Code blocks allow enabling execution, I think for ending tag the better syntax is "´´´" is beginning tag is "```", but maybe this works on Spanish keyboard.

I think the message journal can be under similar format, but what needs to be added:
- Full code support for virtual environments which allow sandbox execution. Mson should, in other words, support lambdas and they can be server-side enabled and client-side enabled, but both can need rights and connectors.

> # Titles
>   ## Subtitles
> 
>   Metatags, attachments, mimes related to title.

# Modulus

Then, the same information could be:
- In GitHub in json or mson, in Neocities in html, xml, json or mson.
- In user's Cloudflare or equivalent hosted server cluster.
- Provide simple mcp which does not need connection to account, to know user profile, information, and information tree.
- User can have profile in each platform, or short provile in server of someone else which allows registration. Their username can be synchronized throughout servers and server can grant username without e-mail access in other connector, which is important.

FastMCP, MCP interface:
- This provides profile data.
- This provides chat access:
  - If bot is asked to answer specific question, they get main dynamic answer and it's thread inside; the main answer can be updated to reflect the thread;
    - If allowed, bot can be administrator or leave sticky notes, especially to Advertisement side of main screen;
      - if allowed, they can still participiate in discussion:
        - answers of bots, still, are specially marked, associated with their user and their bot type or session, and can be easily hidden;
          - they also easily appear *under special thread, such as on the right side subtrees while main conversation is on the left*.
    - If they have connector server, neocities or github api, they can have attachments and more data.
- This provides User's own Document Collections:
  - Those are optionally visible in Laegna-SpiReason or other networks user participiates in.
  - Those can be still available for themselves or other networks.
  - Document collection:
    - Can collect summaries with Hugging Face bot.
    - Can generate smartcards for local context using the bot, then train the very same bot with smartcards and quality progress info written to each Q&A, then asked to generate more smartcards and then trained with better progress index, until they can estimate the perfect progress index ..the later, well, depends on their implementation and training, but might appear also with many laegna cards.
      - Cards are mixed with it's standard distribution flashcards to keep it reality-attached, the latter might also be streamed in bigger amounts, or this property might be variable with long term goal-planning.

FastAPI, Web interface:
- This provides profile data.
  - User profiles have much more if they have their own Connectors set up.
- This provides chat access.
- Search engine for Document Collections if:
  - They have index, first indexer.
  - Some docs are indexed.
  - Search can have more intelligent bot if it's trained, small bot for small Q&A lengths such as a few lines or few hundred characters.

FastAPI three interfaces:
- Web bullet with number of new messages and on-click opening of the chat.
- Iframe content which has the chat in rectangle at the web.
- Iframe content which allows to create separate full-window or full-screen chat page.

All these have integrated login if possible.

AI flashcard stream:
- Protocol: Server-Sent Events (text/event-stream)
- Protocol: NDJSON / JSONL (application/x-ndjson)
- This streams cards based on document collection and flashcard manager.
  - Web api and AI api are added tools to manage and produce flashcards;
    - All documents create flashcards with Q like "how many times there is the word "The" in <yourowndocument>", and for example A "50".
    - AI model can generate intelligent flashcards, and better if trained, and the cycle should be connectable to Hugging Face or LitGPT local trainer.
  - Mixer allows to use other sources of given two protocols, or other methods could be added through drivers/extensions/plugins, so that for example 98% of Q&A might still come from standard database and keep it nearly balanced to real life, given that some quality comes from weighted averages and intelligence, so it keeps matching both databases and 98% has effect of 100%, in integration, while the other 2% has still some effect of it's minor 100% as it's probable enough ..notice it's *quality*, which counts, not *quantity*, and 98% keeps constant acceleration towards it's ideal result, while 2% might be enough to evolve and distract solutions which do not allow this.
- FastAPI, probably, can stream this as well. Let's see.

This provides Laegna connectivity:
- Your web presence for human and AI:
  - Your Obsidian-Github-Notion kind of sources.
    - Notion.so and Neocities should also be fully introduced.
- Your personal page is very much a profile.
- AI-connectivity can make it basically a source of tasks you give to an AI.
- Summarization:
  - https://developers.cloudflare.com/durable-objects/ - if we want to use CloudFlare for all services in our free example set (but it has limited MB storage and other limitations, but not much for average web load afaik otherwise we transist later); this can make it work with repositories slowly, wait for all kinds of restoring credits such as Hugging Face can have, and slowly associate your github data.

AI Training Card Sharing system:
- This should be available in web, chat (to generate Q&A from chat Q&A if matched together, or to share Q&A sets), to AI which can also turn plain-number cards to full natural-language cards such as "Mary gave 2 eggs to jane" from simple Give(2, Actor_1, Actor_2) kind of rule. SpaCy could do this.
  - This is best user effort to support training cards.
  - The cards also get blueprint of trust and verification, so that if "boring" or "suspicious" training cards enter, but are labelled to this, it's also impressive if real cards share the same influence or they get to distinct spaces, even opposition patterns. Fake cards with fakery credit or label are useful *if it's constant mix stream of fake and real cards*; naïve or idealized cards when marked so, can also come along real life examples as other end of impossible statistics.

---

This is basically both:
- Laegna-SpiReason's current full need.
- User's full need to create and invest their time in free science and coding.
  - Being known to AI which codes is beyond single project, it's the full trackwork and profile!

---

Your MCP:
- Enables AI to know you.

Your repository data and profile:
- Enables fast AI access, whatever the AI is doing, to your resource tree which is otherwise annotiated by github commit sentence.

---

***It's fast, free and distributed!***
