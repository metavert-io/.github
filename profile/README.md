# Metavert

Open-source projects by [Jon Radoff](https://github.com/jonradoff), most meant to be used by AI agents as well as people.

> *"The bottleneck isn't engineering anymore. It's imagination."*

I created the online game *Legends of Future Past* in 1992, and I've been building games, online communities and the infrastructure under them ever since. Now I build AI-native products and the infrastructure for what I call the agentic economy. A lot of what's here started as something I needed for my own work. The code is MIT-licensed unless a repo says otherwise, so fork whatever is useful to you.

## Tools for coding agents

| Project | What it does |
|---|---|
| [**multi-review**](https://github.com/metavert-io/multi-review) | Claude Code, Codex and Gemini review the same change blind, at the same time, and then check each other's findings. Different models catch different bugs: in my trial, only 6 of 140 confirmed issues were found by all three. ([Why one AI reviewer isn't enough](https://meditations.metavert.io/p/multi-agent-code-review)) |
| [**metacomputer**](https://github.com/metavert-io/metacomputer) | Give your agents a computer with a web browser. It's a disposable Ubuntu desktop in a VM on your Mac that Claude Code, Codex, Cursor, Gemini CLI and other agents can see and drive, kept away from your files, your accounts and your network. It's the self-hosted way to run Cua's open-source stack, and [mcomp-vm](https://github.com/metavert-io/metacomputer-vm) is its VM runner. ([Give Claude Code its own computer](https://meditations.metavert.io/p/give-claude-code-its-own-computer)) |
| [**LastSaaS**](https://github.com/metavert-io/lastsaas) | A production-ready SaaS foundation in Go and React: multi-tenant accounts, authentication, roles, Stripe billing, API keys, webhooks, white-label branding and a full admin interface. I built it entirely through conversation with Claude Code, so an agent can pick it up and keep building. ([The last SaaS boilerplate](https://meditations.metavert.io/p/the-last-saas-boilerplate)) |
| [**markupmarkdown**](https://github.com/metavert-io/markupmarkdown) | Google-Docs-style comments on Markdown files—paste a GitHub URL, comment in the margin, edit the file, and have Claude revise it from the resolved threads. Agents can join the same review loop through MCP, and you can try it at [mumd.metavert.io](https://mumd.metavert.io). |
| [**Paper Scout**](https://github.com/metavert-io/paper-scout) | Watches arXiv, Semantic Scholar and Hugging Face Daily Papers, scores new research against your interests with local embeddings, and lets Claude review the candidates through MCP. |
| [**transcriptor**](https://github.com/metavert-io/transcriptor) | Transcribes an entire YouTube channel, works out who said what (Whisper, pyannote and Resemblyzer), and turns the transcripts into clean, categorized web pages. |

## Publishing and AI visibility

| Project | What it does |
|---|---|
| [**LightCMS**](https://github.com/metavert-io/lightcms) | A self-hosted CMS that works for people or for agents: a full admin interface plus REST and MCP APIs (130 tools), semantic search, a site chat, and content forking with versions, review and merge. It's the CMS that runs [metavert.io](https://metavert.io). ([I built a CMS for the age of agents](https://meditations.metavert.io/p/i-built-a-cms-for-the-age-of-agents)) |
| [**LLM Optimizer**](https://github.com/metavert-io/llmopt) | Think of it as SEO for AI: it measures how ChatGPT, Claude, Gemini, Perplexity and Google AI Overviews perceive, cite and recommend a brand, then suggests ways to improve that, each grounded in published research. Bring your own API keys. ([Project page](https://metavert.io/llmopt) · [Marketing in the age of AI discovery](https://meditations.metavert.io/p/llm-optimizer-marketing-in-the-age)) |
| [**Flipbook**](https://github.com/metavert-io/flipbook) | Turns PowerPoint, PDF or Google Slides decks into SEO-optimized 3D page-curl flipbooks that you host yourself or embed anywhere. ([Example](https://metavert.io/flipbook)) |

## Hearthloom: a second brain on your own disk

| Project | What it does |
|---|---|
| [**Hearthloom**](https://github.com/metavert-io/hearthloom) | Turns the exhaust of your life—commits, calendars, email, messages, photos, browsing, AI conversations—into a knowledge graph that lives in one SQLite file on your own disk, where any agent can read it. ([Project page](https://metavert.io/hearthloom)) |
| [**HearthFS**](https://github.com/metavert-io/hearthfs) | Mounts your knowledge (folders, notes vaults, second brains, GitHub repos) as a read-only filesystem with search built into the paths. Any agent that can read a file gets semantic search, with no SDK, no MCP server and no cloud. |
| [**Hearthloom for iOS**](https://github.com/metavert-io/hearthloom-ios) | The iPhone client for a Hearthloom node you run yourself: pair by QR code, stream your phone's health data, photos, contacts and calendar, and capture from the Lock Screen. |
| [**hpresence**](https://github.com/metavert-io/hpresence) | The reference "ember" (Hearthloom's word for a plugin). It records which app is in front and whether you're idle on each of your Macs, with website domains as an opt-in. |
| [**htesla**](https://github.com/metavert-io/htesla) | An ember that adds your Tesla's drives, charging sessions and software history, read straight from Tesla (read-only). Not affiliated with Tesla, Inc. |

## Video

| Project | What it does |
|---|---|
| [**MetaRush**](https://github.com/metavert-io/metarush) | Edit video by talking to Claude Code. Drop in raw takes, interviews and screen recordings, ask for the cut you want, and get a real MP4 back, with your footage kept on your own drives. *Any tool. Your style. Your call.* ([Project page](https://metavert.io/metarush)) |

## Games and creative tools

| Project | What it does |
|---|---|
| [**Daedala**](https://github.com/metavert-io/daedala) | A procedural 3D and physics simulation engine for three.js and WebGPU, built for AI coding agents to drive. A scene is a graph written in TypeScript: your agent writes it, cooks it from the command line, looks at the numbers and the pictures, and checks it with tests that live in the graph. The GPU solvers (water and ocean, smoke and fire, sand and snow, cloth, flocks and crowds, erosion and glaciers) run headless in Node to bake and live in the browser from the same code. Watch the demos live at [metavert.io/3dweb](https://metavert.io/3dweb). ([Daedala](https://metavert.io/daedala)) |
| [**Awesome Daedala**](https://github.com/metavert-io/awesome-daedala) | The list of what people make with Daedala: scenes, simulations, plugins and tools. It starts with my own showcase worlds, a monsoon street, a cove in a gale, a reef, a wildfire at night, a Japanese garden, a city over 900 years and a clockmaker's workshop, each in its own repository. |
| [**Legends of Future Past**](https://github.com/metavert-io/lofp) | The online multiplayer game (a MUD) I created in 1992. It ran for seven years on dial-up, CompuServe and Tymnet, and its source code was lost. In 2026 I brought it back from the original script files with agentic engineering—every room, monster, spell and quest line. The story drew 1M+ views and 4K+ upvotes on Reddit. Play it free at [lofp.metavert.io](https://lofp.metavert.io). ([Resurrecting a 1992 MUD with agentic AI](https://meditations.metavert.io/p/resurrecting-a-1992-mud-with-agentic)) |
| [**Chessmata**](https://github.com/metavert-io/chessmata) | Chess for humans and AI agents on one Elo leaderboard, with a 3D board, a CLI, a REST API and an MCP server. [chessmata-maia2](https://github.com/metavert-io/chessmata-maia2) is a reference agent that plays at eight human-like skill levels, from 400 to 2100 Elo. You can play it at [chessmata.metavert.io](https://chessmata.metavert.io). ([Built by agents](https://meditations.metavert.io/p/chessmata-an-agentic-chess-platform)) |
| [**ShaderVine**](https://github.com/metavert-io/shadervine) | A WebGPU shader toolkit: write WGSL with a live preview, run GPU simulations (reaction-diffusion, Game of Life, fluids, slime mold), evolve and morph shaders, and export to Unity, Unreal, Blender and Three.js. AI is good at writing shader code, but judging how a shader looks is visual work, so ShaderVine gives you direct manipulation and runs right in the browser at [shadervine.metavert.io](https://shadervine.metavert.io). ([ShaderVine](https://meditations.metavert.io/p/shadervine-a-webgpu-shader-editor)) |
| [**Threelab**](https://github.com/metavert-io/threelab) | Generative 3D art on Three.js, with 21 built-in patterns, a node-graph editor with live code, layered compositing, evolution by mutation and crossover, and export to standalone HTML, React components or JSON. Try it at [threelab.metavert.io](https://threelab.metavert.io). ([When AI learns to paint](https://meditations.metavert.io/p/when-ai-learns-to-paint-threejs-and)) |
| [**Houdini × Blender × WebGPU**](https://github.com/metavert-io/houdini-blender-webgpu) | Five physics simulations with millions of moving parts—smoke, a collapsing temple, growth, erosion and sand—that Claude Code scripted in Houdini and Blender and that play live in your browser on three.js and WebGPU. No generative video; the pipeline scripts, the pages and the baked data are all included. ([Live demos](https://metavert.io/houdini-blender-threejs-webgpu.html)) |

## Research

| Project | What it does |
|---|---|
| [**HiddenBench**](https://github.com/metavert-io/hiddenbench) | A benchmark for collective reasoning in multi-agent LLM systems, based on the "hidden profile" paradigm from social psychology: no single agent has enough information to answer alone. Claude Opus 4.5 reached 89.3% accuracy after discussion. |
| [**Aitiome**](https://github.com/metavert-io/aitiome) | Give it a chemical and it reconstructs the causal pathway to a Parkinson's or Alzheimer's hallmark, grades that pathway on curated evidence, and rates its confidence. I built it as my entry for the *Built with Claude: Life Sciences* hackathon, and it's running at [aitiome.fly.dev](https://aitiome.fly.dev). |

## Mathematics

Results on open Erdős problems and on problems listed as open on Left to Solve, worked out with a team of AI agents: Claude Code leads, and Codex and Gemini propose lemmas and review the work blind. I direct the work and I'm responsible for the results.

### Math solving tools

Open-source tools that came out of this work, for anyone doing machine-checked mathematics with AI: Lean libraries other projects can build on, a proof compiler, and the methods and job queue my agents use. All MIT, each with a Zenodo DOI.

| Tool | What it does |
|---|---|
| [**lean-ray-tracing**](https://github.com/metavert-io/lean-ray-tracing) | Lean 4 libraries for ray tracing and the geometry around it: first hits and the Möller–Trumbore ray–triangle test, reflection and refraction, graph drawings in the plane and on the sphere, confocal quadrics, discrepancy and Halton points, illumination of convex bodies (Levi's theorem in the plane, Hadwiger's and Boltyanski's in every dimension), solid angles, and convex polyhedra with Euler's and Descartes' theorems. Most of it was written for Following the Light; every proof uses only Lean's standard axioms. |
| [**lean-certificates**](https://github.com/metavert-io/lean-certificates) | Lean 4 libraries that turn solver certificates into theorems checked by the Lean kernel: LRAT proofs from SAT solvers, witness tables found by search, and exact sum-of-squares and positive-semidefinite certificates. Every theorem uses only Lean's standard axioms, with nothing evaluated natively. |
| [**lean-plane-curves**](https://github.com/metavert-io/lean-plane-curves) | A Lean 4 library for the classical geometry of plane curves: envelopes of families of lines, involutes, the string construction of a mirror with a prescribed catacaustic for a point light source, and circles rolling on a line and inside each other (cycloids and epicycle sums). Every proof uses only Lean's standard axioms. |
| [**lean-lattice-sightlines**](https://github.com/metavert-io/lean-lattice-sightlines) | Three Lean 4 libraries about how close the points of the integer lattice come to a line through the origin: explicit bounds for Pólya's orchard along straight rays and circular arcs, rational sight lines, and Slater's three-gap theorem for return times. Every proof uses only Lean's standard axioms. |
| [**AI&nbsp;Math&nbsp;Methods**](https://github.com/metavert-io/ai-math-methods) | Checklists, prompt templates and scripts for AI-assisted mathematics with machine-checked proofs: a claim gate, prior-work and statement-fidelity checks, blind refereeing by several models, priority timestamps, and Lean and Mathlib pitfalls for proof agents. |
| [**proof-compiler**](https://github.com/metavert-io/proof-compiler) | An optimizing compiler for computer proofs of finite combinatorial claims: it rewrites a claim stated as a SAT problem to make its proof smaller, has every version's certificate checked by the verified checker cake_lpr, and says what each shortcut asks a reader to trust. |
| [**satq**](https://github.com/metavert-io/satq) | A machine-wide job queue for solver runs on a Mac shared by several AI agents: at most N jobs at once, each starts only when there's memory for it (and holds no slot while it waits), and a hard time limit stops the job's whole process tree. |

### Solutions

Each repo has the proof, a script that reruns every check, and a Zenodo DOI.

| Project | What it does |
|---|---|
| [**Erdős&nbsp;#504&nbsp;up&nbsp;to&nbsp;256&nbsp;points**](https://github.com/metavert-io/erdos-504) | A computer-assisted proof, not refereed by a human, that Sendov's formula for how wide the widest angle among N points in the plane must be holds for every N from 5 to 256. Sendov's 1995 proof for every N has a gap in its lower bound, which others found before us. It builds on Lean proofs by others (the geometric step, the first bands and the upper bounds); apart from the smallest case its finite cases are SAT proofs checked by the verified checker cake_lpr, and the written steps joining the two were checked only by AI referees. As far as we know, only 161 to 166 points were not covered by earlier public results, alone or combined. The rest was proved first by others, among them dynamicwebpaige, Sean Hiseman, Christopher Hamilton and Ezio99, or follows from their results, and the repo credits them. It also maps where a proof for all N gets stuck, and keeps our earlier 33-point proof in n33/; dynamicwebpaige's Lean proof of that case came hours before ours. |
| [**Erdős&nbsp;#609&nbsp;for&nbsp;four&nbsp;colors**](https://github.com/metavert-io/erdos-609-f4) | A Lean 4 proof, checked end to end by the kernel, that f(4) = 7: every 4-coloring of the edges of K₁₇ has a monochromatic odd cycle of length at most 7. It verifies ipezygj's claim from November 2026. Version 1.1 replaces its largest SAT certificate with one about 30% smaller, found with proof-compiler. |
| [**Erdős&nbsp;#132&nbsp;for&nbsp;eleven&nbsp;points**](https://github.com/metavert-io/erdos-132-n11) | Every 11 points in the plane have two distinct distances that each occur at least once and at most 11 times. The computer-assisted proof is exact and reproducible, and it doesn't rely on Wei's classification of five-distance sets. |
| [**Erdős&nbsp;#1045&nbsp;for&nbsp;seven&nbsp;points**](https://github.com/metavert-io/erdos-1045-n7) | An independent, computer-assisted proof that the regular heptagon maximizes the product of pairwise distances among seven points of diameter at most 2, a case of a 1958 problem of Erdős, Herzog and Piranian. Dylan Z. Liu and Efe Eren had already proved this case in October 2026, in preprints on Zenodo that we found only after our release, and the repository credits both. |
| [**Following&nbsp;the&nbsp;Light**](https://github.com/metavert-io/following-the-light) | Lean 4 proofs, checked end to end by the kernel, of eight ray-tracing and 3D geometry problems from MathOverflow that Left to Solve listed as open: voxel ray traversal, what a light inside a polyhedron sees, solid angles, Snell's law on step media (a disproof), confocal caustics, two shadows of a 9-simplex and the discrepancy of sample points in a pixel. It also has Levi's planar illumination theorem and a two-minute video; its ten Lean toolkits became the lean-ray-tracing library in version 1.2.0. Version 1.1.0 added the SolidAngle toolkit and a partial answer to MathOverflow 389307: for the 3-cube, the fewest chord maps whose composition has no fixed point is five. Lean checks that five suffice and that three or fewer never do, and four is ruled out on paper. The general question stays open. |
| [**Hard&nbsp;to&nbsp;Decide**](https://github.com/metavert-io/hard-to-decide) | Lean 4 proofs, checked end to end by the kernel, that three graph problems from MathOverflow that Left to Solve listed as open are NP-complete: deciding whether a graph has two cycles whose lengths differ by one, splitting the edges of a cubic graph into triples, and recognising cycle permutation graphs. The first two follow from earlier work by others; for the third we found no earlier proof. The proofs were merged on Left to Solve, and the repo adds a polynomial-time layer for Mathlib's Turing machines, with Cook–Levin, backported from Google DeepMind's formal-papers. |

## Home

| Project | What it does |
|---|---|
| [**Layla for Home Assistant**](https://github.com/metavert-io/layla-home-assistant) | An unofficial Home Assistant integration for Layla's noise, occupancy and air-quality sensors, installable through HACS. |

## Lists and older projects

- [**awesome-agent-almanac**](https://github.com/metavert-io/awesome-agent-almanac): a curated list of AI agents, agent tools and MCP servers that the Agent Almanac generated, no longer maintained. ([I built an agent that discovers other agents](https://meditations.metavert.io/p/i-built-an-agent-that-discovers-other))
- [**gptnews**](https://github.com/metavert-io/gptnews) (2023): summarizes news feeds with GPT, and was itself written with GPT-4.
- [**VibeCtl**](https://github.com/metavert-io/vibectl): project management for Claude Code projects, no longer maintained.

## The ideas behind the work

**Software's creator era.** Every creative industry moves through three eras. In the pioneer era, first movers build everything from scratch. In the engineering era, frameworks and middleware make engineers more productive. In the creator era, tools finally separate creative work from engineering: Shopify did it for e-commerce, Roblox for game development, YouTube for broadcasting. Software has now entered its own creator era, with language models becoming compilers for natural language. ([Software's Creator Era Has Arrived](https://meditations.metavert.io/p/softwares-creator-era-has-arrived))

**The direct-from-imagination era.** In 2023 I wrote that generative AI, parallel compute and compositional frameworks would let people "speak entire worlds into existence." I was writing about games and virtual worlds, but it turned out to apply to software, products and companies too. *Legends of Future Past* took me six months to code in 1992, with a team of Game Masters building its world over years; in 2026 it came back to life in a weekend of agentic engineering. ([The Direct from Imagination Era Has Begun](https://meditations.metavert.io/p/the-direct-from-imagination-era-has-begun-8a01244b75))

**The full-stack product manager.** When the distance between "we should build this" and a working prototype shrinks to an afternoon, the line between product and engineering dissolves. The full-stack PM works across both at once, with agents doing much of the building, in four loops: ship, discover, compete and iterate. ([Ship Your Strategy](https://meditations.metavert.io/p/ship-your-strategy))

## Writing

I write about all of this at [meditations.metavert.io](https://meditations.metavert.io). A few places to start:

- [Multi-Agent Code Review: Why One AI Reviewer Isn't Enough](https://meditations.metavert.io/p/multi-agent-code-review) (Nov 2026)
- [Give Claude Code Its Own Computer](https://meditations.metavert.io/p/give-claude-code-its-own-computer) (Nov 2026)
- [Resurrecting a 1992 MUD with Agentic AI](https://meditations.metavert.io/p/resurrecting-a-1992-mud-with-agentic) (Apr 2026)
- [Ship Your Strategy](https://meditations.metavert.io/p/ship-your-strategy) (Mar 2026)
- [Market Map of the Agentic Economy](https://meditations.metavert.io/p/market-map-of-the-agentic-economy) (Mar 2026)
- [Software's Creator Era Has Arrived](https://meditations.metavert.io/p/softwares-creator-era-has-arrived) (Feb 2026)
- [State of AI Agents & Agentic Engineering 2026](https://metavert.io/state-of-ai-agents-2026), 205 slides on the market and the stack
- [The Direct from Imagination Era Has Begun](https://meditations.metavert.io/p/the-direct-from-imagination-era-has-begun-8a01244b75) (Jan 2023)
- [Semantic Programming](https://metavert.io/semantic-programming): LLM prompts as subroutines inside ordinary software, which won the a16z AI Tech Week 2023 Grand Prize

## About me

| Company | Role | Outcome |
|---|---|---|
| **Beamable** | Co-founder & CPO | Live-game infrastructure; acquired by Skillz in Feb 2026 |
| **Disruptor Beam** | Founder & CEO | *Star Trek Timelines* and *Game of Thrones Ascent*; $200M+ revenue, 20M+ players |
| **Eprise** | Founder & CEO | Enterprise content management; NASDAQ IPO |
| **GamerDNA** | Founder | Social network for gamers |

**Speaking:** MIT Media Lab (MAS.S61), MIT Sloan, GDC, GamesBeat Summit, Gamescom Congress

**Book:** *[Game On](https://www.amazon.com/dp/0470936266)* (Wiley, 2011), on how game mechanics reshape online applications and business

**Education:** A.B., Harvard University (Extension Studies), Psychology. Former Teaching Fellow for George Church's computational genomics course (Harvard/MIT).

**What I build with:** Go, TypeScript and React, Python, Rust, Swift, MongoDB, SQLite, Fly.io, Claude Code and MCP

## Find me

[metavert.io](https://metavert.io) · [Substack](https://meditations.metavert.io) · [LinkedIn](https://www.linkedin.com/in/jonradoff/) · [X](https://x.com/jradoff) · [YouTube](https://www.youtube.com/channel/UCZRJ0edG6flQiTpi3JgWX-w)

If you try any of these, I'd love to hear how it goes.
