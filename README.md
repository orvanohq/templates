# Orvano templates

The starter apps `orvano init --template <name>` writes, exactly as the Orvano CLI 0.3.0-alpha.4 embeds them. Each
release of the CLI publishes this repository again and tags it with its version, so `v0.3.0-alpha.4` here is what
`orvano` 0.3.0-alpha.4 writes.

| Folder | What it is |
| --- | --- |
| `next/` | A Next.js app that signs users up and in with Orvano |
| `flutter/` | A Flutter app that signs users up and in with Orvano |
| `dart/` | A Dart command line app that signs users up and in with Orvano |
| `agent/` | The `AGENTS.md` block `orvano init --agent` writes |

A name starting `dot_` is written with a leading dot, and a `.tmpl` file has its `{{placeholders}}` filled.
Use the CLI rather than copying by hand: `orvano init --template next` links the folder to your project and fills in
its address. These files are generated from https://github.com/orvanohq/orvano; change them there.
