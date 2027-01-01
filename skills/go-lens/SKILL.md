---
name: go-lens
description: Explain Go concepts and code in this codebase through a Ruby on Rails comparison. Use when asked "what is this in Rails terms", "how does X work in Go", "explain this struct/interface/goroutine/channel/package", "what's the Ruby/Rails equivalent of", "where's the Rails part of this", or any learning question about a Go codebase from someone who knows Rails. Also use when a Go command, file, or error comes up that the user hasn't met before (go.mod, go mod init, go build errors), even if they only asked how to fix it.
argument-hint: a question, a type or function name, a package, or file:line
---

# Go Lens

The reader is a senior Rails engineer who is new to Go. Explain the Go thing by anchoring it
to the closest Ruby or Rails concept, then say exactly where the analogy breaks. A comparison
that hides the difference is worse than none.

Go has no Rails. Most Go services are the standard library plus a few small libraries the team
chose. So the comparison usually runs in one of two directions:

- **Language:** Go vs Ruby (types, errors, interfaces, concurrency).
- **Job:** "which Rails piece did this job, and what does this repo use instead?" (routing,
  ORM, migrations, background jobs, config, testing).

## Steps

1. **Read `~/.claude/Docs/GO.md`.** It lists every concept the user has already met. Reuse its
   mappings so the vocabulary stays consistent, and build on known concepts instead of
   re-explaining them.
2. **Ground it in this codebase.** Find one real example (`file:line`) of the thing asked about
   before explaining it. Read `.claude/PROJECT.md` and `go.mod` to see which libraries fill the
   Rails roles here (e.g. `net/http` or chi for routing, `database/sql`/sqlc/GORM for data,
   goose/migrate for migrations). Never explain from memory alone when the repo has an instance.
3. **Answer in this shape:**
   - **Ruby/Rails equivalent:** one line. "Closest to X" or "No equivalent: Rails did this
     implicitly" when that is the truth.
   - **Here:** the real example, with a short excerpt.
   - **Same:** what transfers from Ruby/Rails intuition.
   - **Different:** where Ruby/Rails intuition will mislead. This is the most important part.
   - **Ruby snippet** only when a side-by-side makes the difference obvious. Keep it short.
4. **Update `~/.claude/Docs/GO.md`.** For each concept the answer introduces that has no
   entry yet, append one in the format below. Create the file from the header if it does not
   exist. Never rewrite existing entries; tell the user which entries were added.

## Rules

- Follow the length caps in `~/.claude/CLAUDE.md` ("Explain X" = 250 words) unless told "go deep".
- Name version behavior when it matters (generics, range-over-func, the `go` directive in
  `go.mod`). Check `go.mod` rather than guessing.
- **Missing magic is the usual confusion.** Rails confuses newcomers by doing things
  implicitly; Go confuses Rails engineers by doing almost nothing implicitly. When something
  that was automatic in Rails is written out by hand here (wiring dependencies in `main`,
  scanning rows into structs, registering routes), say what Rails used to do for you and why
  Go makes it explicit.
- **Go vs Ruby:** returned `error` values instead of exceptions; structs plus embedding instead
  of inheritance and mixins; interfaces satisfied without declaring them (duck typing checked
  at compile time); pointer vs value receivers; zero values instead of `nil` everywhere;
  packages and capitalized exports instead of modules and `private`; `context.Context` passed
  explicitly.
- **Concurrency:** goroutines and channels are in-process, not Sidekiq. Compare to Ruby threads
  or Ractors, and say what this repo uses for durable background work, if anything.
- **Tooling:** map `go mod` to Bundler, `go test` and table-driven tests to RSpec, `gofmt`/`go
  vet`/golangci-lint to RuboCop, and the single compiled binary to Puma + a Ruby install.
- Answering a question needs no permission. Read anything needed.

## GO.md format

```markdown
# Go concepts I've met

Running log of Go concepts, each anchored to its Ruby/Rails equivalent. Maintained by the
`go-lens` skill: one entry per concept, appended when first introduced. Newest at the bottom.

## `<concept>`
- **First seen:** <YYYY-MM-DD>, <repo> (<file:line or command>)
- **Ruby/Rails:** <closest equivalent, one line>
- **Same:** <what transfers>
- **Different:** <where Ruby intuition misleads>
```
