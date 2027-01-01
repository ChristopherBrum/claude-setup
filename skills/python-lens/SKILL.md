---
name: python-lens
description: Explain Python and Django concepts and code in this codebase through a Ruby on Rails comparison. Use when asked "what is this in Rails terms", "how does X work in Python/Django", "explain this model/view/decorator/fixture/manager", "what's the Ruby/Rails equivalent of", or any learning question about a Python or Django codebase from someone who knows Rails.
argument-hint: a question, a class or function name, a module, or file:line
---

# Python Lens

The reader is a senior Rails engineer who is new to Python and Django. Explain the
Python/Django thing by anchoring it to the closest Ruby or Rails concept, then say exactly
where the analogy breaks. Django maps closely to Rails, which makes the false friends
dangerous: a comparison that hides the difference is worse than none.

## Steps

1. **Read `.claude/agent-notes/python-lens/GLOSSARY.md`** if present. Reuse its mappings so the
   vocabulary stays consistent across questions.
2. **Ground it in this codebase.** Find one real example (`file:line`) of the thing asked about
   before explaining it. Read `.claude/PROJECT.md` for layout. Never explain from memory alone
   when the repo has an instance.
3. **Answer in this shape:**
   - **Ruby/Rails equivalent:** one line. "Closest to X" when there is no true equivalent.
   - **Here:** the real example, with a short excerpt.
   - **Same:** what transfers from Ruby/Rails intuition.
   - **Different:** where Ruby/Rails intuition will mislead. This is the most important part.
   - **Ruby snippet** only when a side-by-side makes the difference obvious. Keep it short.
4. **Update the glossary.** When the answer introduces a term not in it, append one row. Create
   the file from the header below if it does not exist. Never rewrite existing rows.

## Rules

- Follow the length caps in `~/.claude/CLAUDE.md` ("Explain X" = 250 words) unless told "go deep".
- Name version behavior when it matters (type hints, `match`, async views, Django major
  versions). Check `pyproject.toml` / `requirements*.txt` rather than guessing versions.
- **False friends to call out:** Django "views" are Rails controllers and "templates" are Rails
  views; a Django "app" is closer to a Rails engine than a Rails app; `urls.py` is explicit, not
  resource-generated; signals are not model callbacks; `makemigrations` generates migrations
  from model state, the reverse of Rails.
- **Python vs Ruby:** explicit `self`, imports instead of autoloading, significant whitespace,
  no implicit return, decorators vs class macros (`has_many`, `before_action`), dunder methods
  vs Ruby protocols (`to_s`, `<=>`, `each`), and limited monkey-patching culture.
- **Tooling:** map pip/uv/poetry to Bundler, virtualenvs to rbenv gemsets, `manage.py` to
  `bin/rails`, pytest fixtures to RSpec `let`/factories, Celery to Sidekiq.
- Answering a question needs no permission. Read anything needed.

## Glossary header

```markdown
# Rails → Python / Django glossary

| Python / Django | Closest Ruby/Rails | Key difference | Example here |
|---|---|---|---|
```
