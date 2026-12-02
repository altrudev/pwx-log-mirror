# PWX public log: mirror

A public copy of the [PWX](https://github.com/altrudev/PWX) public log's status list
(`pwx.altru.dev/log`). Each deploy pushes the same file the log host serves at
`https://pwx.altru.dev/log/status.json`.

PWX loaders fetch both copies and check that one extends the other. GitHub serves this file the
same to everyone, so a log host can't quietly show some people a different history (a "split
view"). If the two copies ever disagree, loaders refuse the new list and warn.

The file carries every entry of the log, the witnessed checkpoint, and nothing about who uses
PWX. Anyone can check it: rebuild the Merkle tree from `leaves` and compare its root with the
checkpoint's.

Why, and the other layers: [docs/ONE-HISTORY.md](https://github.com/altrudev/PWX/blob/spike/docs/ONE-HISTORY.md).
