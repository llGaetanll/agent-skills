# Comments

## Writing code

An agent writing or changing code writes no comments: none at the top of a
file, above a function, on a field, or inside a function body.

If a change makes an existing comment false, delete it. Rewriting it is the
commenting pass's job.

## The commenting pass

Comments are added in a separate pass, by an agent whose only job is the
comments, and only when the user asks for one.

- **Concise.** A comment says what the code does, in as few words as that
  takes.
- **Behavior, not intent.** Describe what happens, not why the author wanted
  it to.
- **Inside a function, very rarely.** Only where the code cannot be made to say
  it on its own.
- **A field comment is one or two lines.**
