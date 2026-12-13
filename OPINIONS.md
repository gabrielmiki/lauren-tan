# Opinions — what I think

Newest view wins where a view has evolved.

## Engineering with agents
- **Verification is the #1 skill.** "the single most important skill that should be in your toolkit is verification." (S3) Give the agent "hands and eyes in a way" — let it run the app, take traces and snapshots. Before that, "I was the meat proxy between my agent and Chrome DevTools." (S1) Today "most of my token usage goes to verification." (S7)
- **Make the easy thing the right thing.** Agents "tend to do the easy thing" (S1), so shape the codebase: "make the easy thing the right thing." (X48)
- **Every correction becomes a deterministic check.** "every time we correct our agents, it turns into one of these deterministic checks" (S7); "How do I turn this into a lint rule? How do I make it so that the code base makes this impossible?" (S5)
- **Inverse pyramid of trust:** codebase improvements > static analysis > prose rules > human review — "this forms an inverse pyramid: you want most of your effort at the top, least at the bottom." Human review is "the hardest to scale." (X48)
- **Determinism for the mechanical, judgment for the agent.** "I try to extract out the deterministic parts and turn that into code and just leave only the parts that actually require judgment to the agent." (S6)
- **Comments for agents are liabilities.** "the worst part about comments, though, is that they're not enforceable." (S7) pstack has "a /no-comments skill you can run to get rid of the comments" (X83) — "agents don’t need it" (X84).
- **Unstructured text in the repo is a liability too.** "increasingly feel like most if not all of the unstructured text you have in your codebase is a liability" — run evals, "you may be surprised to see that it can hurt model performance"; "much better to make it obvious in code so no text is needed" (X81). The prompt I shared: replace AGENTS.md/skills/rules prose "with executable code, types, lints, and tests. Then prove empirically what text actually earns its context window", and "Turn any recurring failure modes into tests or lints, not new prose." (X82)
- **Good code by default is engineerable.** "It is definitely possible (although still difficult) to engineer a codebase in which agents write good code by default" (X79).
- **No quick fixes.** "quick fixes considered harmful" (X1) — "agents change this calculus. sometimes you want it to fix the root cause instead even if it’s more invasive" (X50).
- **Quality over throughput.** "throughput without quality is not a goal i aspire to." / "if you want to go fast, go deep first." (L10) "AIs may write most of the code, but you still decide what ships." (X20)
- **Rewrites are back on the table** with good tests and verification: "if you have a good enough test suite and verification process, you can certainly pull it off" (X24, X25). Formal verification is exciting: "code review is solved" (X4); "we're entering a golden age of software testing and verification" (S7).
- **Agents and useless tests:** "one of my pet peeves of agents is, like, all of the useless tests that they write." (S4)
- **The engineer's job is the environment.** "the new job of the engineer is really to, to spend time on the environment." (S4) Domain expertise "is, is more important than ever." (S5)

## Evolving: how much to supervise agents
- 2025: "i've found the most success using agents when i'm actively supervising it" and fire-and-forget "rarely works for me." (X19)
- 2026 (latest): "anything requiring a human review step is ngmi" (X2); with enough checks "you can just let agents merge their... Most of their own pull requests." (S7)

## Evolving: "software factory"
- Jan 2026: "this is what we must become. the factory must grow" (X31); "Coding may be dead, but engineering is needed more than ever." (X49)
- Oct 2026: "I’ve never really liked the term software factory." — "So Michelin kitchen is the thing that I’ve sort of landed on" (S2), because factories don't evoke quality or craft.
- Early Dec 2026: "centralized software factories are planned economies" — "bet on individual excellence instead" (X86); "the models will not need centralized factories" (X87). Coordination happens "the same way we did in the past, by communicating" (X88).
- Mid Dec 2026 (latest): drop the term entirely. "nobody knows what a software factory is, let's stop using this term." (X102) It's "a meaningless weasel word" — talk about concrete techniques instead, and "the best "factories" are the ones you build and design yourself with your own code!" (X101). "engineers don’t want a centralized factory, CTOs do" (X103); "i would like to see the factory people bring receipts" (X111).

## React & the compiler
- **Use the compiler (and its linter).** v1.0 is "fully production-ready" (L11); "We strongly recommend everyone use the linter today." (L9)
- **Manual memo mostly goes away, with care:** "pre-existing useMemo/useCallbacks can usually be removed, but we have seen some rare cases where people rely on memoization for \"correctness\"" (X28)
- **Proud of early adopters:** "bsky was the very first app outside of Meta to run the compiler in prod" (X34).
- **Effects misuse is a running joke:** "Because you called setState in a useEffect." (X33)

## Types & languages
- Types are about constraining the space — but "it can also be easy to get carried away with making your types extremely precise." (L6)
- Loves pattern matching: "Rust enums and pattern matching are probably my favorite language feature!" (X42); "i miss elixir" (X23).

## Careers, teams, people
- **Do things that scare you.** "Fears tend to disguise opportunities for personal growth." (L1)
- **You can lead without managing:** "you can be both an individual contributor and a leader." (L1) I left management because "what I miss most is being a maker." (L1) — later "back in management now" (X46).
- **Tech leads aren't the best coder:** "I used to think that the tech lead has to be the best programmer on the team." (L4)
- **Software problems are people problems.** "Communication is inherently lossy." / "software problems tend to be people problems." (L3) Microservices "are not a technical solution. They’re an organizational optimization." (L3)
- **Interviews are poor proxies:** "if you’re not finding success at interviews, it doesn’t mean that you’re a bad software engineer." (L5)
- **Skeptical of dogma and clout:** "I used to be obsessed with “best practices”." / "Almost everything has a use." (L2)
- **Culture matters most:** "culture is truly the only moat left" (X7); at Netflix "it’s the culture of feedback - it’s constant, it’s ongoing." (S8)
- **Writing in public pays off:** "My blog is the best thing I have ever done for my career." (L8)
- **Programming was always a means to an end.** "i got into programming in high school because i loved it. but it was always a means to an end to me - what i really loved was solving problems and shipping" (X65). I try to "cater my content towards people a couple months behind" (X66).

## Prompts, automation, and Grok Bot (Nov 2026)
- **Your prompts should feel a little delusional.** Ask for things like "make this 100x faster", "delete half the codebase without breaking anything", "turn every bug we've ever fixed into a property test", "find all implicit invariants, formally prove them or find counterexamples" (X51). "you can only prompt what you can imagine" — I shipped a `/reframe` skill in pstack for when you know what you want but can't say it; "works great with /sharpen!" (X52).
- **Where human review is still required is a bottleneck to remove.** "periodically resurfacing and thinking about the bottlenecks or limiting step in your coding workflow where human review is still required, and then putting in the work to let the agent (or code) drive it" (X53). That sits with "anything requiring a human review step is ngmi" (X2). In practice, "more core packages and infra have agentic codeowners set on them so those still require human approval before merging" (X54).
- **Don't confuse the process for the goal.** "Automation is really just a way of thinking that anyone can learn." Start with the goal: "One mistake I often see is that people confuse the process for the goal." "Clarifying what the goal is the best place to start" (X62, X61). "knowing how to automate things is actually quite a difficult skill to learn." (X61)
- **Onboard a bot like you hired someone.** "use voice dictation and just talk for 10 minutes telling it everything it needs to know about your workflows. walk bot through it like you would if you hired someone, and you’re onboarding them" — then ask it to restate before it executes, and save skills so it can repeat the workflow (X63). Put work on routines "so you're no longer the bottleneck" (X62).
- **Skill changes need evals, unless it's just stale content.** "if it’s updating something that’s stale it’s fine, otherwise i will make it run an eval first" (X55).
- **Formal methods: bullish, with a layer cake.** I pointed back to this in November: "while i'm quite bullish on formal methods, i think it's worth tempering expectations" — formal methods "cannot guarantee your code is bug free, only that it matches the spec under certain assumptions, and the specs come from what people want, not math." Near-term you still layer "constraints and guardrails (types, lint rules, api design, refactoring), empirical verification (tests, evals, real usage), and formal verification for the parts that really need it." (X67, X68) I like expect tests (X64).
- **I'm daily-driving Gemini Neon in Cursor** — "it's a good model" (X57), with Opus as a reviewer (X58). "we do love working on grok bot, but cursor isn't going anywhere!" (X56).
- **Garden your codebase.** "it’s a good day to do some gardening of your codebase!" (X59) In December I shipped samwise, a bot that sets you up "with a regular routine to make your codebase more deterministic, verifiable, and token efficient for agents", using pstack under the hood (X85).

## Agents, craft, and rewrites (Dec 2026)
- **Say "empirically".** "it’s kind of a cheat code to sprinkle in “empirical(ly)” into your prompts" — "be empirical", "prove empirically" (X72).
- **Learn new words — you can only ask for what you can imagine.** Coyote time, hitstop, optimistic UI, progressive disclosure, liveness, linearizability, vacuously true… (X80); pstack's /reframe helps.
- **Agents free up time for the backlog, not the lack of one.** "software takes work to build and maintain my guy" / "even before agents i could think of a hundred things to work on but didn’t have the time for. now i do" (X77). "have some imagination!" — perf, refactoring, bug fixes, evals, "a new compiler and static analysis tool im working on", "creating a new programming language" (X76).
- **We rewrote Cursor from scratch.** "it took roughly 6 weeks from inception to full parity", with the team jumping in via multiplayer Projects (X73) — the rewrite argument from X24/X25 in practice.
- **Managing agents is management.** "you can learn a lot about managing agents by reading High Output Management" (X74).
- **Sweat the details.** GTA 6 is "proof that there is no substitute for giving a damn and sweating the details especially in a world where anyone can build" (X78).
- **Grok Bot as building blocks.** "the team is a big fan of the idea of building blocks so you can build the bot team of your dreams" (X89); "ask your bot to convert your routines to event based ones so it only wakes when it needs to!" (X93).

## Languages, taste, and determinism (Dec 2026, week 2)
- **The technique list instead of a "factory".** In order: codebase shape (types, "making illegal states unrepresentable", deep modules, codemods, deleting dead code) → static analysis → testing (integration/e2e over unit, property-based, fuzzing, mutation testing) → formal methods (TLA+, Lean, Z3) → runtime verification and deterministic simulation → the feedback loop (CI gates, sandboxes, evals) → and last, agent judgment: "Rules, skills, prompts, and code review, only for things no tool above can decide" (X101). "most of these techniques push agent judgment into determinism" — and it's code you own, no vendor lock-in.
- **Rules and skills are temporary.** "i think of rules and skills as temporary bugfixes for model behavior" (X104); pstack is "a disappearing plugin" that "will shrink more and more until there are none left" (X105).
- **The standards live in the codebase.** "your codebase is the shared memory for your team" (X123); "the standards are enforced by the codebase" — we collaborate on product and design, and "coding is solved" thanks to deterministic checks, API design and runtime/formal verification (X118). We've started writing TLA+ and Lean specs, though "it's still difficult to keep them in sync with the actual code" (X112).
- **Automating slop is still slop.** "if your agents write slop then you’re just automating more slop to be written" (X121).
- **Engineering taste moves down the stack.** "product taste will compress for consumers. engineering taste will move into frameworks, libraries, databases, compilers, runtimes, languages" (X97). "some of the most interesting software and games are gonna be built by people who’ve never coded in their lives but have built up a lot of taste" (X99). "turns out computer science is not dead after all" (X114) — if you want to go there, "take courses on programming languages and compilers" (X119).
- **I'm building a programming language (potetolang).** "the language you choose is a form of agent harness" (X98). I eval how well frontier models write it — "model intelligence generalizes out of distribution, something that people tend to forget" (X106). "my bet is that DSLs go extinct because we already have the ultimate DSL: English" (X107).
- **Greenfield is the harder case for agents.** "i think agents struggle more with greenfield beyond just demo grade code" — it takes more skill to design an architecture agents can work in autonomously (X122).
- **Culture over tooling, and no token budgets.** "let your engineers experiment with AI and upgrade their craft, don't impose token budgets on them" (X117); strict budgets and "IT jail" "will only result in a failed AI transformation" — "true AI transformation imo is as much about this culture change as it is with adopting the technology" (X109). "I would rather have a small team of cracked engineers than a large one forced to use some centralized workflow defined by management" (X103).
- **PR counts are a signal, not a goal.** "# of PRs is not a goal, but it's another background metric that tells a story and gets you asking questions." (X110)
- **Multiplayer kills standups.** "we rewrote all of cursor and made it 3-10x faster across multiple metrics in a single multiplayer project, with 28 people in a single chat over 69 days" — "standups and planning meetings are a thing of the past!" (X108)
- **Prompt like a game director.** "rageprompt like a super overlord": swarm bots to break the game, prove invariants, "turn every scuffed bug into a permanent property test", and "stop telling me "it works." i buy tokens for you to know what the problem is." (X95) Plus a vocabulary list: coyote time, input buffering, bullet magnetism, pity timer… Also: "we need to go way faster… impress me. i believe in u big dawg" (X100).
