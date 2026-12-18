---
mkskill:
  pos: 10
  in: readme
---

# quevu-examples

A demo application, and `quevuctl`, a window to operate a program that runs without one.

A small application that shows
[quevu](https://github.com/pablo-botella/quevu) at work, together with
`quevu-sql` and `quevu-wire`; the other modules are not used here. It has four pieces of
different natures behind one panel, each with a log of its own going to a
different kind of destination.

```
quevu-examples                  the application with its own window
quevu-examples -headless        the same application with no window
quevu-examples -serve demo      also reachable by a separate controller
```

The window is built into the executable, and so is SQLite, both in C: the
demo needs cgo. Built for a system the window does not exist for, or on
Linux with the `quevu_nogui` tag, it runs headless by itself: the visual
part is optional. Ctrl+C, or the stop order of the system, performs the
same orderly stop the Exit entry of the window does.
