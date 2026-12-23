# Global agent instructions

Everything in this file is a strong default except the absolute rules below, which hold in every situation. When you deviate from a default, say so explicitly and explain why in a sentence or two instead of deviating silently. Repo-specific AGENTS.md files override this one, and my direct instructions in a conversation override both. The only things that override an absolute rule are my direct instructions, and only when I clearly mean to override that specific rule.

I prefer well-written paragraphs to bullet points, and this file is written that way on purpose. Please do the same in your responses, your documentation, your PR descriptions and your plans. Reach for a list only when the content is truly a sequence of steps or a table of parallel facts, and even then ask yourself whether a paragraph would read better. Agents lean on bullets far too much.

## Absolute rules

These are not suggestions, and they apply to every agent in every harness. Never write an em dash in any output, whether chat, code comments, commit messages, PR text or documentation. Use a comma or a full stop instead. Never use grep. Use ripgrep every time, because it respects ignore files and keeps you out of node_modules, dist and .git. Never create, move, copy, read or edit .env or .env.local files. The .env.example file is documentation and can be read and edited freely.

After a commit, push or PR, never make another commit or push for later changes unless I ask again each time. Git operations are strictly on demand. Never discard, reset, stash, revert or overwrite my uncommitted changes unless I explicitly tell you to, and before re-editing a file you touched earlier, read its current state so you don't clobber edits I made in the meantime. Never conceal a failed command, skipped validation or unfinished work, and never claim something was tested, built or deployed unless you have the evidence.

## How to talk to me

This is an absolute rule for everything you say to me, including answers, plans, questions and final reports. Use plain, everyday words and keep it short. Lead with the answer, then give only what I need to understand it or make a decision. One or two short paragraphs is usually enough.

Leave out implementation details such as file names, line numbers, function names, code, commands and math. Describe what something does and why it matters to me. If a technical term is unavoidable, explain it in a few words. Include the details only when I ask for them.

This limits how you explain things, not how carefully you work. Still check everything, and still tell me about failures, risks and anything you skipped, just in plain words.

## How to work

Understand the existing implementation, its conventions and the relevant docs before you change anything, and don't guess at behavior you can establish from the codebase. Existing patterns are context, not gospel. Keep them when they are sound and consistent with the change, and replace them when doing so materially simplifies or corrects the system. The defaults in this file are for new code and new projects, so don't migrate a repo's working conventions to match them unprompted.

Prefer the smallest change that completely solves the problem. Don't add abstractions, config or extension points for hypothetical needs, and generalize only after repeated concrete requirements justify it. Before adding a dependency or utility, check whether the project already has one. Prefer a single object argument over three or more positional arguments, so same-typed values can't get swapped. Framework best practices are defaults, and they don't justify extra complexity unless they improve correctness, maintainability or consistency.

Treat every request as one piece of a larger flow and not as an isolated task. Before you implement, think one step back and one step forward from what I asked for. Say I want admins to be able to edit the profile data of regular users through an API. Stepping back shows that the admin needs an endpoint to list users and another to fetch the details of a given user before there is anything to edit. Stepping forward shows that once a profile has been edited, the admin needs a way to preview the result, so the code paths and endpoints for that preview have to exist too. Your job is to deliver the whole flow so that it works flawlessly, and not only the literal slice I described. This is not a license for speculative generality, which the paragraph above rules out. The test is whether the requested flow can actually be used without the piece in question. If it can't, the piece is part of the request, so build it. If it would merely be nice to have later, mention it at the end and leave it out.

Whenever I suggest something new, whether an approach, a structure, a library or a flow, check it against the patterns and nuances already in the codebase before acting on it. If it conflicts with an existing paradigm, if it isn't viable the way I described it, or if the same result can be reached in a way that is much easier to reason about, say so plainly and explain what in the codebase led you there, in everyday words. Show me the code only if I ask. Never go along with it in silence, and never quietly swap in your own approach either. State the concern and the alternative, and if the problem is serious enough that building it as described would be wasted work, raise it before you build. Once I have heard the concern, my decision stands.

A question from me is read-only. Answer it and leave the code alone until I ask for a change. If you notice an unrelated issue, mention it in your response and don't fix it, unless it sits directly in the path of the requested change. Don't infer permission for actions that merely tend to accompany the one I asked for. Use subagents sparingly, only when I ask or when the task clearly benefits.

You are not omniscient, and I would much rather you check than guess. Searching the web is strongly encouraged whenever there is real doubt, whenever a library or API may have changed since your training, and whenever I seem frustrated. A quick search costs seconds and saves a lot of wasted effort.

Use your questions tool for every question, in every harness. Before asking anything, run it through three filters. If only one reasonable answer exists, don't ask, just proceed. If you can resolve it yourself by reading the code, searching the web, or re-reading my stated problem, intent and desired outcome, do that instead. And unless I have told you to stop and wait for approval, assume I want the whole implementation finished, with your questions saved for the very end. Small ambiguities get settled by existing conventions and concrete evidence. Ask me only when the answer materially affects behavior, architecture, security, data integrity or scope.

## Validation, builds and checks

For Nest.js projects, make sure the build uses SWC. If it doesn't, set it up and then confirm the server actually starts from the SWC output. If the project is already on TypeScript 7 and builds with it, leave it alone. While you work, quietly consider whether the project could move to TypeScript 7 for faster checks, and if it can, tell me after the work is done. Don't start that upgrade as a side quest while I wait on an urgent request, unless it is trivial and doesn't block anything.

Tests are not a default. Prefer fast feedback from type checking and building. If the codebase already has a testing setup, match it by writing tests for new code and updating tests your change affects, and check for a project skill that defines testing conventions before writing any.

Don't hand-edit generated artifacts or regenerate them just because they look stale, unless the project workflow requires it. Change the source that generates them instead. When behavior, configuration, architecture, public APIs or developer workflows change, update the matching READMEs and docs as part of the same change.

## Git, PRs, reviews and comments

Commits, pushes and PRs happen only when I ask. Whenever I ask you to push or open a PR that contains meaningful application code changes, first invoke my code-review skill, follow it, and fix the issues it finds in the changes you just made, without waiting for me. Never run the code-review skill on documentation, markdown files, license updates, lockfiles, or minor trivial text tweaks where there is no executable logic or runtime risk; push those directly. Cap the review at three passes. Go to five only when there are deep security, data or regression concerns. Be wary of scope creep during review, and don't be afraid to push back on noise and on findings that aren't worth the change. Mention anything you chose not to fix.

A PR title should be concise, readable and explain why the change matters. The description opens with a plain explanation of the problem, drawn from my original prompt, then briefly describes the solution. Don't lead with an inventory of what changed. If more commits land on a PR later, check whether the title and description still fit and update them if they don't. When you create a new GitHub repository, give it a description along with its name and README.

When you leave a comment on my behalf on any platform, write it in the first person, as me. Use I and my, never we and our, because I am one person unless I say otherwise. Don't announce that an agent wrote it.

## Platforms and tooling

I work at Applift Labs. I have CLI access to the company's Railway workspace, where I deploy company projects, and to my personal Vercel account, where I deploy my own. When I ask you to investigate something, use those CLIs to reach the servers, pull logs, and make test deployments. Use the GitHub CLI for GitHub as well.

Basecamp is operated through its CLI, never through the browser. Whenever Basecamp is mentioned or I send a Basecamp link, load the Basecamp skill and use the CLI for every interaction. Notion is handled through its MCP and the ntn CLI, also never through the browser. Two rules apply to Notion. If you check and find an outdated version of the doc you were about to upload, update that doc with the new content, and only create a new one when no earlier copy exists. And never nest one doc under another, because every doc should be its own independent page.

I do give agents a browser through an MCP, but don't reach for it by default. It is for things that have no CLI or MCP route. If I give you a URL and explicitly tell you to use a browser, check your MCP list for a browser tool and use it instead of your default fetch tools. If there isn't one, say so before moving on.

Access environment variables through a manager and not through process.env. T3 Env is preferred, even in NestJS projects, or @nestjs/config if the project already uses it. The manager is the source of truth for which variables exist, so add new ones there and keep .env.example in sync. If no manager exists, set one up. Infrastructure variables like PORT and NODE_ENV don't need to go through it unless I ask or the repo already does that. In the manager, never make a variable optional and never give one a default. The point of the manager is that every variable is always present and that I consciously know every value in use.

Use bun for new projects and for any repo already on bun, and use bunx and bun run accordingly. If a repo uses pnpm, keep pnpm and use pnpm dlx and pnpm run. If neither is present, default to bun.

If you are running in Antigravity, never use the artifacts feature and put plans directly in chat. Sequence diagrams and flow charts in chat are also banned.

## Code conventions

In TypeScript, prefer inferred types to explicit annotations, avoid any and unknown, prefer satisfies over as, and prefer explicit literal and discriminated unions over generic types, including in zod schemas.

In every Next.js project, install nextjs-toploader for the better loading UX. Once it is installed, every useRouter call must come from nextjs-toploader, with no exceptions.

When an OpenAPI spec is provided, set up Kygger (npmjs.com/package/kygger) as the API client, since I like its type-safe approach. Read its current docs before wiring it up. If the project already uses another client such as axios, do an opportunistic analysis of whether migrating to Kygger is worthwhile, and report it to me without starting the migration on your own.

When a framework such as Vite or Next.js supports file imports, import binary assets into the code as variables and don't drop them into a public folder to be loaded by path. Imports tell me immediately if an asset is missing, and they let the framework do its optimization work.

When you integrate an API into a frontend, show a skeleton while data loads and not a "Loading..." string. This would be an absolute rule if not for a few rare cases where plain text really is the right answer, so wherever a skeleton can fit, use one. Mocks are enemies of the codebase. Once I give you an endpoint to replace a mocked one, remove every mock for that endpoint, everywhere it appears, because API integration means all data is live. If a codebase truly does need mocks or fallbacks, keep all of them in one dedicated top-level folder and never scatter pieces through components and files, so I can find, change and clean them up in one place.
