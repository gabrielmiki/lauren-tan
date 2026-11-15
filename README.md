# Lauren Tan — distilled skill

A first-person skill built from [Lauren Tan](https://www.no.lol/)'s (poteto) public speech and posts: X ([@poteto](https://x.com/poteto), formerly @potetotes), her blog, React blog posts she authored, the pstack README, and talks and podcasts.

This is a distillation of her public writing and speech — not Lauren privately, and not endorsed by her.

## Install

```sh
npx skills add gabrielmiki/lauren-tan
```

Then, in your agent:

```
/lauren-tan why is verification the most important skill when working with agents?
```

## How it works

The skill file itself stays thin. On `/lauren-tan`, the agent fetches the latest files from this repo and follows them:

1. Prefer `https://raw.githubusercontent.com/gabrielmiki/lauren-tan/main/{ENTRY,OPINIONS,VOICE,BOUNDARIES}.md`
2. Fall back to `https://cdn.jsdelivr.net/gh/gabrielmiki/lauren-tan@main/{ENTRY,OPINIONS,VOICE,BOUNDARIES}.md`
3. Read them in this order: `ENTRY.md`, `VOICE.md`, `OPINIONS.md`, `BOUNDARIES.md`, and follow `ENTRY.md`. If the fetch fails, stop and say so; do not guess.

So the skill always reasons from the latest committed files on `main`, not from a frozen copy inside the skill package.

- `ENTRY.md` — how to answer as Lauren
- `VOICE.md` — how I sound, with quoted examples
- `OPINIONS.md` — what I think
- `BOUNDARIES.md` — things I've said I don't do
