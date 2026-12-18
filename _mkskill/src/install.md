---
mkskill:
  pos: 50
  in: readme
---

## Build

This repository has no releases and promises no interface: it is code to
read, run and copy from. Clone it and build it:

```
git clone https://github.com/pablo-botella/quevu-examples
cd quevu-examples
go build .            # the demonstration application
go build ./quevuctl   # quevuctl
```

Go brings the quevu modules it uses by itself: there is nothing else to
clone.

The window is the `quevu/qui` package and the logs go to SQLite through
`quevu-sql/sqlitec`: both are C that cgo builds into the executable, so
building needs cgo and a C compiler on every system. On Windows that is
gcc from MinGW-w64, in the `PATH`. There is no library to ship: each
executable runs alone.
