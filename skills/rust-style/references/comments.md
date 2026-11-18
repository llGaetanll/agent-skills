# Comments

## Writing code

An agent writing or changing code writes no comments: none at the top of a
file, above a function, on a field, or inside a function body.

If a change makes an existing comment false, delete it. Rewriting it is the
commenting pass's job.

## The commenting pass

Comments are added in a separate pass, by an agent whose only job is the
comments, and only when the user asks for one.

- **A comment on a type or function says what it is.** What a struct
  represents, what a function returns. It has room to be a few sentences,
  and says what a caller needs that the signature does not.
- **Everything else is concise:** what the code does, in as few words as
  that takes. A field comment is one or two lines, with a blank line above
  it.
- **Not intent or history.** Describe the code as it stands, not why someone
  wanted it that way or what it replaced.
- **Inside a function, very rarely.** Only where the code cannot be made to
  say it on its own.

A commented field is spaced off from what precedes it:

```rust
struct Conn {
    /// The socket the peer is read from.
    sock: TcpStream,

    /// Bytes read but not yet framed.
    pending: Vec<u8>,
}
```
