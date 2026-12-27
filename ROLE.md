# The role of the knowledge base

One application of [Constellate](https://github.com/Atomtomate/constellate) with three jobs: the
collector, the owner's collection, and the list of things and their ids.

**It holds**

- what the owner drops in, with the context they give it: a link, a picture, an article. Bookmarks
  are part of this;
- the collection: the entries the owner chose, with their rating, note and themes. Each kind of
  entry has fields of its own;
- the list of things, loosely described, and their permanent ids.

**It leaves to others**

- What another project knows about a thing, and which project that is: an app asks all connected
  apps about an id.
- An app's own id for a thing, and a note on that app's own thing, such as an event or a contact.
- Information on artists, albums and songs: Music collects it on its own (the owner, 2026-12-27).
- The history files of what was played: Constellate's, stored apart from the collection.

**It offers** a permanent id for a thing. How an app asks for one is not designed yet.

**It uses** nothing of another project yet.

**Must read**, of Constellate's
[shared design](https://github.com/Atomtomate/constellate/blob/main/docs/design/README.md):

- always: [the general design](https://github.com/Atomtomate/constellate/blob/main/docs/design/general.md)
  and [how it changes](https://github.com/Atomtomate/constellate/blob/main/docs/design/changes.md);
- before the first piece is planned: [the projects](https://github.com/Atomtomate/constellate/blob/main/docs/design/apps.md),
  for its notes on this one;
- before the first code: [the app framework](https://github.com/Atomtomate/constellate/blob/main/docs/design/app-framework.md);
- before giving out an id: [the exchange](https://github.com/Atomtomate/constellate/blob/main/docs/design/exchange.md);
- before the first interface: [the hub](https://github.com/Atomtomate/constellate/blob/main/docs/design/hub.md).

**Open**

- Whether the way in stays an existing tool, which is on trial since 2026-12-27, and which kinds follow artists and channels.
- How the collection's data is structured, and where the title and creator of an entry come from:
  Q-I and Q-H of Constellate's
  [open questions](https://github.com/Atomtomate/constellate/blob/main/docs/08-open-questions.md).
- Whether the knowledge base or the owner's notes tool owns the notes.
- What happens when a new thing may be one the list already has. For the collection a program never
  guesses; whether that holds for the list of ids too is not decided.
- How knowledge is best shown, and whether collecting and displaying are one interface.

Follows the shared design up to change 4.
