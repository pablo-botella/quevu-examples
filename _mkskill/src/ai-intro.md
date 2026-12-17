---
mkskill:
  pos: 5
  in: ai*
---

# quevu-examples - agent notes

Go command `github.com/pablo-botella/quevu-examples`: a demonstration
application that wires `quevu`, `quevu-sql` and `quevu-wire` together; the
other `quevu-*` modules are not used here. `main.go` is the
wiring and reads top to bottom as a worked example; `units.go` holds the
four fake pieces. It is the place to try a change to any of those three end
to end. The folder `quevuctl` is a second command: a
`quevu-wire` client shown with `quevu/qui`, the panel of an application
running in another process. The folder `quevu-http` is package `qhttp`: an HTTP
server that fits `qkernel.Unit` by having its functions; standard library
only, it must not import quevu.
