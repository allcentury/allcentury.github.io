---
layout: post
title: "hjkl: vim keys for Google Docs and Claude Docs"
# TODO: set published to true (or remove this line) once the Chrome Web Store URL is in below.
published: false
---

I've been customizing vim keybindings since [before this blog covered anything else](/2016/11/21/vim-timeout/), and most of my day lives in a terminal where hjkl just works. Then I open a Google Doc to write a design doc and I'm back to reaching for arrow keys and dragging a mouse to select a paragraph. So I built [hjkl](https://github.com/allcentury/hjkl), a Chrome extension that adds modal vim editing to Google Docs and Claude Docs.

![hjkl in Google Docs](/public/imgs/hjkl-demo.gif)

## What works

It's not a toy `hjkl`-only mode. Operators, motions, counts and text objects all compose the way you'd expect:

- **Modes:** normal, insert, visual (`v`) and visual-line (`V`), with a small badge in the corner so you always know which one you're in.
- **Motions:** `h j k l`, `w b e`, `0 ^ $`, `gg G`, `{ }`, `f F t T ; ,`, all with counts.
- **Operators:** `d c y > <` with any motion, doubled (`dd`, `yy`), and counts on both sides (`2d3w`).
- **Text objects:** `iw aw`, `i" a"`, `i( a(`, `ip ap` and friends. `ci"` works on Docs' curly quotes too.
- **Editing:** `o O x r J p P u`, and `.` to repeat.

`Cmd` shortcuts still go straight to Docs, so `Cmd+B` and friends work like they always did.

## The interesting part: Docs has no text

Google Docs doesn't render your document as DOM text. It draws it on a `<canvas>`, and keystrokes go to a hidden contenteditable inside an iframe. There's no paragraph element to inspect, so there's no obvious way to answer simple questions like "where does the next word start?".

hjkl works around that in two pieces:

1. **Moving** is done by translating each vim command into Docs' own shortcuts. On a Mac, `w` becomes Option+Right and `gg` becomes Cmd+Up (Ctrl+Right and Ctrl+Home on Windows), and anything in visual mode adds Shift. Docs does the actual cursor work, so it stays in sync with what you see.
2. **Reading** is the trick. To find the next `"` for `f"`, hjkl selects to the end of the paragraph and dispatches a synthetic `copy` event with its own `DataTransfer`. Docs fills it with the selected text, the extension reads it, and your real clipboard is never touched. Word motions, `f`/`t` and text objects are all built on that.

The vim engine itself knows nothing about the browser. It takes keys in and emits commands out, which made it easy to unit test: each test reads as "this text and cursor, these keys, this result".

## Claude Docs too

Claude Docs got an adapter too. Its editor is a normal contenteditable (Tiptap/ProseMirror), nested two iframes deep, so the approach is different: it moves with the browser's selection APIs instead of synthetic shortcuts. Each editor is an adapter behind the same engine, and you can add other sites from the extension's settings page.

## Free and open source

hjkl is open source, and it's free.

- **Install it:** [hjkl on the Chrome Web Store](https://chromewebstore.google.com/detail/hjkl/jloopodapmlmgleaoeilnfbkicgmeeba)
- **Read the code, file an issue or send a PR:** [github.com/allcentury/hjkl](https://github.com/allcentury/hjkl)

<!-- TODO: replace TODO-CHROME-WEB-STORE-URL above with the listing URL once the store review is approved. -->

It collects nothing and makes no network requests, and since the code is public, you don't have to take my word for it.

## Contributors wanted

I'd love help, and there's room for it at every size:

- **Try it on Windows.** Windows uses different Docs shortcuts than the Mac, and the unit tests cover both, but it could use more real-world mileage.
- **Report what feels off.** If a motion lands somewhere vim wouldn't, an issue with the text, the keys you pressed and where the cursor ended up is enough for me to write a failing test.
- **Fill in vim.** Marks, macros, named registers and `:` commands aren't there yet.
- **Add an editor.** Each editor is a small adapter behind the same vim engine ([`src/adapters/`](https://github.com/allcentury/hjkl/tree/main/src/adapters)), so supporting another web editor doesn't mean touching the vim logic.

The engine has no browser dependencies, so most changes come with a unit test you can run with `npm test`, no Chrome required.

Same as with tmux.expose, it's a small improvement to a tool I use every day, and those tend to be my favorite projects.
