# Nithila's 40-Hour AI Mastery Plan

> **"Master the Machine. Create with Intent. Understand the Brain Behind It."**

A personalized 40-hour learning journey split into two milestones — from AI productivity and building real things, to understanding the neural architecture that makes it all possible.

## What This Repository Is

This is Nithila's AI learning repository: the full 40-hour curriculum plan, progress tracking, and all the hands-on notes, exercises, and projects produced while working through it. It's designed to be cloned fresh and understood without any prior context — everything you need is below.

- **The plan** (this README) is the curriculum itself: two milestones, five phases, 40 hours, each with a goal, activities, and a deliverable.
- **`trackers/`** holds progress checklists for the plan, one file per phase (see [trackers/README.md](trackers/README.md)).
- Hour-by-hour work (notes, exercises, projects) lives in pre-scaffolded folders — every hour 01-40 already has a `notes.md` template and its working subfolder, ready to be filled in as each hour is actually worked through.

---

## Repository Structure

```
AI-learning/
|
|-- README.md                              # This file — the full curriculum plan
|
|-- trackers/                              # Progress checklists, one file per phase
|   |-- README.md                          # Tracker conventions + status table
|   |-- phase-1-foundations.md
|   |-- phase-2-building.md
|   |-- phase-3-agentic-ai.md
|   |-- milestone-2-neural-networks.md
```

### Hour-by-hour content layout

Every hour folder below already exists with a `notes.md` template and its working subfolder — fill them in as you go, in whatever order suits you.

```
|-- milestone-1-ai-productivity/           # Hours 01-30
|   |
|   |-- phase-1-foundations/               # Hours 01-10: AI Productivity & Creation
|   |   |-- 01-ai-mindset/
|   |   |   |-- notes.md                   # Neural networks vs human logic overview
|   |   |   |-- exercises/                 # Hands-on: compare AI vs human problem-solving
|   |   |
|   |   |-- 02-prompt-engineering/
|   |   |   |-- notes.md                   # PCTC Framework deep-dive
|   |   |   |-- prompt-library/            # Your personal prompt templates
|   |   |
|   |   |-- 03-ai-research-studies/
|   |   |   |-- notes.md                   # Research workflows, citation tools
|   |   |   |-- workflows/                 # Saved research workflow templates
|   |   |
|   |   |-- 04-ai-productivity/
|   |   |   |-- notes.md                   # Timetables, study planners, task management
|   |   |   |-- templates/                 # Productivity prompt templates
|   |   |
|   |   |-- 05-creative-writing/
|   |   |   |-- notes.md                   # Co-authoring, world-building, story continuity
|   |   |   |-- projects/                  # Writing projects with AI
|   |   |
|   |   |-- 06-visual-design/
|   |   |   |-- notes.md                   # Midjourney, generative art, brand design
|   |   |   |-- assets/                    # Generated posters, logos, flyers
|   |   |
|   |   |-- 07-video-motion/
|   |   |   |-- notes.md                   # HeyGen, Runway, CapCut AI
|   |   |   |-- projects/                  # Video projects and exports
|   |   |
|   |   |-- 08-event-planning/
|   |   |   |-- notes.md                   # AI-powered event planning workflows
|   |   |   |-- templates/                 # Event planning templates and checklists
|   |   |
|   |   |-- 09-posters-flyers/
|   |   |   |-- notes.md                   # Designing print & digital media with AI
|   |   |   |-- assets/                    # Final poster/flyer designs
|   |   |
|   |   |-- 10-ethics-safety/
|   |       |-- notes.md                   # Deepfakes, bias, digital footprint
|   |       |-- case-study.md              # The Turing Test analysis
|   |
|   |-- phase-2-building/                  # Hours 11-20: Building & Implementing with AI
|   |   |-- 11-vibe-coding-101/
|   |   |   |-- notes.md                   # v0.dev, generating UI components
|   |   |   |-- projects/                  # Generated web components
|   |   |
|   |   |-- 12-personal-website/
|   |   |   |-- notes.md                   # Landing pages, bio-links, deployment
|   |   |   |-- site/                      # Your personal site files
|   |   |
|   |   |-- 13-chatbot-building/
|   |   |   |-- notes.md                   # Building personality bots, knowledge grounding
|   |   |   |-- bot-configs/               # Bot configuration files
|   |   |
|   |   |-- 14-web-apps/
|   |   |   |-- notes.md                   # Replit Agent, app logic, state management
|   |   |   |-- daily-planner/             # Daily Planner app project
|   |   |
|   |   |-- 15-knowledge-base-rag/
|   |   |   |-- notes.md                   # RAG foundations, document Q&A
|   |   |   |-- knowledge-base/            # PDFs and documents for RAG experiments
|   |   |
|   |   |-- 16-notebooklm/
|   |   |   |-- notes.md                   # Google NotebookLM workflows
|   |   |   |-- notebooks/                 # NotebookLM project exports
|   |   |
|   |   |-- 17-llm-wiki-obsidian/
|   |   |   |-- notes.md                   # Building a personal LLM knowledge wiki
|   |   |   |-- vault/                     # Obsidian vault structure for AI knowledge
|   |   |
|   |   |-- 18-data-intelligence/
|   |   |   |-- notes.md                   # Pattern recognition, data analysis with AI
|   |   |   |-- datasets/                  # Practice datasets
|   |   |
|   |   |-- 19-data-visualization/
|   |   |   |-- notes.md                   # Charts, dashboards, visual insights
|   |   |   |-- visualizations/            # Generated charts and reports
|   |   |
|   |   |-- 20-milestone-showcase/
|   |       |-- notes.md                   # Portfolio compilation checklist
|   |       |-- portfolio/                 # Completed deliverables for review
|   |
|   |-- phase-3-agentic-ai/               # Hours 21-30: Agents, MCP, & Advanced Systems
|       |-- 21-prompt-chaining/
|       |   |-- notes.md                   # System prompts, multi-step logic, self-checking loops
|       |   |-- chains/                    # Prompt chain examples
|       |
|       |-- 22-building-ai-agents/
|       |   |-- notes.md                   # What agents are, architectures, tool-use
|       |   |-- agents/                    # Agent project files
|       |
|       |-- 23-mcp-servers/
|       |   |-- notes.md                   # Model Context Protocol, server setup, tool exposure
|       |   |-- mcp-projects/              # MCP server implementations
|       |
|       |-- 24-agent-skills/
|       |   |-- notes.md                   # Teaching agents domain-specific skills
|       |   |-- skill-configs/             # Skill definition files
|       |
|       |-- 25-context-engineering/
|       |   |-- notes.md                   # Context windows, memory management, token strategy
|       |   |-- experiments/               # Context engineering experiments
|       |
|       |-- 26-agent-plugins/
|       |   |-- notes.md                   # Extending agents with plugins, tool ecosystems
|       |   |-- plugins/                   # Plugin implementations
|       |
|       |-- 27-workflow-automation/
|       |   |-- notes.md                   # Zapier, n8n, connecting AI to real services
|       |   |-- workflows/                 # Automation workflow configs
|       |
|       |-- 28-api-integration/
|       |   |-- notes.md                   # OpenAI/Gemini/Claude API, token management
|       |   |-- api-projects/              # API integration projects
|       |
|       |-- 29-capstone-project/
|       |   |-- notes.md                   # Building the full AI-powered app
|       |   |-- app/                       # Capstone application code
|       |
|       |-- 30-milestone-1-launch/
|           |-- notes.md                   # Deployment, documentation, presentation prep
|           |-- deliverables/              # Final packaged deliverables
|
|-- milestone-2-neural-networks-brain/     # Hours 31-40: Neural Networks & Brain Physiology
|   |
|   |-- 31-neurons-to-networks/
|   |   |-- notes.md                       # Biological neurons, synapses, signal propagation
|   |   |-- diagrams/                      # Visual comparisons: bio neurons vs artificial
|   |
|   |-- 32-linear-logistic-regression/
|   |   |-- notes.md                       # Intuition behind regression, decision boundaries
|   |   |-- visualizations/                # Interactive plots and visual explanations
|   |
|   |-- 33-neural-network-intuition/
|   |   |-- notes.md                       # Layers, weights, activation — the "why" not the math
|   |   |-- playground/                    # TensorFlow Playground experiments
|   |
|   |-- 34-deep-learning-overview/
|   |   |-- notes.md                       # CNNs, RNNs, why depth matters — visual intuition
|   |   |-- case-studies/                  # Real-world deep learning examples
|   |
|   |-- 35-llms-from-scratch/
|   |   |-- notes.md                       # Conceptual walkthrough: tokenization to generation
|   |   |-- diagrams/                      # Architecture diagrams of an LLM pipeline
|   |
|   |-- 36-attention-transformers/
|   |   |-- notes.md                       # Self-attention intuition, "Attention Is All You Need"
|   |   |-- visualizations/                # Attention heatmaps and transformer walkthroughs
|   |
|   |-- 37-free-energy-principle/
|   |   |-- notes.md                       # Predictive brain, surprise minimization, Friston's theory
|   |   |-- readings/                      # Curated articles and video links
|   |
|   |-- 38-hippocampus/
|   |   |-- notes.md                       # Memory formation, spatial navigation, replay
|   |   |-- diagrams/                      # Hippocampal circuits and memory consolidation
|   |
|   |-- 39-artificial-hippocampus/
|   |   |-- notes.md                       # Memory-augmented networks, episodic memory in AI
|   |   |-- research/                      # Key papers and summaries
|   |
|   |-- 40-milestone-2-synthesis/
|       |-- notes.md                       # Connecting the dots: brain to machine
|       |-- final-essay/                   # "What Brains and Machines Share" synthesis piece
|
|-- resources/
    |-- tools-list.md                      # All tools used across the plan
    |-- reading-list.md                    # Books, papers, videos, courses
    |-- glossary.md                        # Key terms and definitions
```

---

## How to Use This Plan

Each hour folder contains a `notes.md` for your learning notes and sub-folders for hands-on work. Fill them in as you go. The plan is designed to be done roughly in order, but hours within a phase can be shuffled based on interest.

**Suggested pace:** 2-3 hours per session, 3-4 sessions per week = ~4-5 weeks total.

---

## Milestone 1: AI Productivity & Building (30 Hours)

*From passive user to AI architect. You'll go from using AI for schoolwork to building agents, deploying apps, and engineering complex AI systems.*

---

### Phase 1: AI Foundations & Productivity (Hours 01-10)

> **Goal:** Become dangerously effective at using AI for everyday productivity, research, and creative work.

| Hour | Title | What You'll Do | Deliverable |
|------|-------|---------------|-------------|
| **01** | **The AI Mindset** | Understand how neural networks "think" vs how humans think. Explore the difference between pattern-matching and reasoning. Discuss the Turing Test. | Written reflection: "Can machines think?" |
| **02** | **Prompt Engineering Mastery** | Learn the PCTC Framework (Persona, Context, Task, Constraints). Practice crafting prompts that get exactly what you want on the first try. Build a personal prompt library. | 10-prompt personal library saved to `prompt-library/` |
| **03** | **AI for Research & Studies** | Use AI tools (ChatGPT, Claude, Perplexity) to research a topic end-to-end. Learn citation workflows, source verification, and how to spot hallucinations. | A complete AI-assisted research brief on a topic of your choice |
| **04** | **AI Productivity Systems** | Build your personal productivity stack: AI-generated timetables, study planners, task breakdowns. Use Microsoft Copilot and ChatGPT to automate daily planning. | A working weekly planner + study schedule template |
| **05** | **Creative Writing with AI** | Co-author a multi-chapter story with AI. Learn world-building techniques, character consistency, and how to use AI as a writing partner (not a replacement). | A 3-chapter illustrated short story |
| **06** | **Visual Design & Generative Art** | Master Midjourney/DALL-E for creating hyperrealistic images, brand logos, and concept art. Understand how to iterate on visual prompts. | A brand identity kit: logo + 3 variations + style guide |
| **07** | **Video & Motion Content** | Use HeyGen for talking avatars, Runway for motion, and CapCut AI for editing. Create a short video combining all three. | A 60-second AI-generated short film |
| **08** | **Event Planning with AI** | Use AI to plan a complete event: venue research, budget optimization, timeline creation, guest management, and logistics. Build reusable event templates. | A complete event plan (real or simulated) with budget breakdown |
| **09** | **Posters, Flyers & Print Design** | Design professional posters, flyers, and social media graphics using AI tools. Learn layout principles, typography prompting, and export for print vs digital. | 3 print-ready designs: event poster, flyer, social media graphic |
| **10** | **Digital Ethics & AI Safety** | Identify deepfakes, understand AI bias, manage your digital footprint. Case study: The Turing Test — can a machine truly think like a human? | Written analysis of a real-world AI ethics case |

**Phase 1 Checkpoint:** You should now be able to use AI confidently for research, productivity, creative writing, visual design, video production, and event planning.

---

### Phase 2: Building & Implementing with AI (Hours 11-20)

> **Goal:** Stop just using AI tools — start building things with AI. Websites, apps, knowledge bases, and your own curated AI knowledge system.

| Hour | Title | What You'll Do | Deliverable |
|------|-------|---------------|-------------|
| **11** | **Vibe Coding 101** | Use v0.dev to generate beautiful web UI components using natural language. Understand how AI translates descriptions into code. | 3 generated UI components (hero section, card grid, nav bar) |
| **12** | **Personal Website** | Build and deploy your own personal landing page / bio-link site using AI-generated code. Make it live on the internet. | A live personal website (deployed on Vercel or similar) |
| **13** | **Building a Chatbot** | Create a "Chat-with-Me" personality bot — a superhero, historical figure, or custom character. Learn knowledge grounding: feeding specific facts so the bot stays accurate. | A working personality chatbot |
| **14** | **Web Apps with AI** | Build a functional "Daily Planner" web app using Replit Agent. Learn app logic, state management, and how apps remember user input. | A working Daily Planner web app |
| **15** | **Knowledge Base & RAG** | Train a Custom GPT / Knowledge Bot on specific PDFs and documents. Understand RAG (Retrieval-Augmented Generation) — how AI "reads" documents to answer questions. | A knowledge bot trained on your own study materials |
| **16** | **NotebookLM Deep Dive** | Master Google NotebookLM for turning documents, videos, and articles into interactive study tools. Create audio overviews, Q&A sessions, and study guides. | A NotebookLM notebook on a subject you're studying |
| **17** | **LLM Wiki & Obsidian** | Build a personal AI knowledge wiki using Obsidian. Create interconnected notes about AI concepts, tools, and workflows. Learn how to make your knowledge base searchable and evolving. | An Obsidian vault with 20+ interconnected AI notes |
| **18** | **Data Intelligence** | Use AI to find patterns in real data — study habits, sports stats, or personal metrics. Learn to ask the right questions of your data. | An AI-generated analysis of a personal dataset |
| **19** | **Data Visualization** | Turn raw data into professional charts, dashboards, and visual stories. Use AI to generate insights you'd miss manually. | A data dashboard with 3+ charts and written insights |
| **20** | **Phase 2 Showcase** | Compile everything from Phase 2 into a portfolio. Review, polish, and document your builds. Peer presentation prep. | Updated portfolio with all Phase 2 projects |

**Phase 2 Checkpoint:** You now have a live website, a working chatbot, a knowledge bot, an Obsidian wiki, and data analysis skills. You're building, not just using.

---

### Phase 3: Agentic AI & Advanced Systems (Hours 21-30)

> **Goal:** Enter the frontier. Build autonomous AI agents, set up MCP servers, engineer context, create plugins, and connect AI to real-world services.

| Hour | Title | What You'll Do | Deliverable |
|------|-------|---------------|-------------|
| **21** | **Prompt Chaining & System Prompts** | Build complex multi-step prompt chains. Learn system prompts — the "brain logic" that controls AI behavior. Set up self-checking loops where AI validates its own output. | A 5-step prompt chain that self-corrects |
| **22** | **Building AI Agents** | Understand agent architectures: perception, planning, action, memory. Build your first autonomous agent that can browse the web, summarize sources, and report back. | A working research agent that produces a report from 5+ sources |
| **23** | **MCP Servers** | Learn the Model Context Protocol — how to expose tools, data, and capabilities to AI models through a standardized server. Set up your first MCP server. | A running MCP server with 2-3 custom tools |
| **24** | **Agent Skills** | Teach your agents domain-specific skills — packaged instructions for recurring tasks (deployment, review, research). Learn how skills compose into powerful workflows. | 3 custom agent skills documented and tested |
| **25** | **Context Management & Engineering** | Master the art of context: how context windows work, token budgets, memory strategies, and how to structure information so AI performs at its best. This is the secret weapon. | A context engineering cheat sheet + 3 optimized prompt templates |
| **26** | **Agent Plugins** | Extend your agents with plugins — connect them to external tools, APIs, and services. Understand the plugin ecosystem and how to build your own. | An agent with 2+ working plugins |
| **27** | **Workflow Automation** | Connect AI to real services using Zapier / n8n. Set up automations: Gmail triggers, WhatsApp notifications, data pipeline alerts. Make AI work while you sleep. | 2 working automations (email + notification) |
| **28** | **API Integration & Token Management** | Connect directly to the OpenAI / Claude / Gemini API. Understand tokens, pricing, rate limits, and how to optimize "brain power" costs. | A working API integration that sends/receives from an LLM |
| **29** | **Capstone: The AI-Powered App** | Combine everything into one project: a web app with an integrated chatbot, knowledge base, and agent capabilities. This is your magnum opus. | A feature-complete AI web application |
| **30** | **Milestone 1 Launch** | Deploy your capstone. Write documentation. Prepare your GitHub portfolio. Present your work. Ship it. | Live deployed app + GitHub repo + presentation |

**Milestone 1 Complete.** You've gone from "how do I use ChatGPT better" to deploying AI agents with MCP servers, custom plugins, and automated workflows. You are now an AI builder.

---

## Milestone 2: Neural Networks & Brain Physiology (10 Hours)

*Peel back the curtain. Understand the architecture — both biological and artificial — that makes intelligence possible. Intuition-first, not math-heavy.*

> **Goal:** Build deep intuition for how neural networks work, how they mirror (and differ from) the brain, and where the cutting edge of both fields is headed.

---

| Hour | Title | What You'll Do | Key Concepts | Deliverable |
|------|-------|---------------|-------------|-------------|
| **31** | **From Neurons to Networks** | Explore the biological neuron: dendrites, axons, synapses, neurotransmitters. Then see how the artificial neuron (perceptron) mirrors this. Where the analogy holds and where it breaks. | Biological neuron anatomy, action potentials, McCulloch-Pitts model, perceptrons | Annotated diagram: biological neuron vs artificial neuron side-by-side |
| **32** | **Linear & Logistic Regression (Intuition)** | Understand regression as "drawing the best line through data." Visualize decision boundaries. See how logistic regression is the building block of classification — and why it's secretly a baby neural network. | Line of best fit, sigmoid function, decision boundaries, loss intuition | Interactive exploration using TensorFlow Playground or Desmos |
| **33** | **Neural Network Intuition** | Walk through a neural network layer by layer. Understand weights as "importance knobs," biases as "threshold adjusters," and activation functions as "decision gates." Use TensorFlow Playground to build intuition visually. | Layers, weights, biases, activation functions (ReLU, sigmoid), forward pass | TensorFlow Playground experiments: spiral dataset solved |
| **34** | **Deep Learning: Why Depth Matters** | Explore CNNs (vision), RNNs (sequences), and why stacking layers lets networks learn increasingly abstract features — from edges to eyes to faces. Real-world examples: image recognition, speech, translation. | Feature hierarchies, convolution intuition, sequence memory, vanishing gradients (concept only) | Visual case study: "How does a CNN see a photo?" |
| **35** | **LLMs from Scratch (Conceptual)** | Trace the full pipeline: raw text to tokens to embeddings to predictions to generated text. Understand what an LLM actually "knows" — and what it's faking. No code, pure conceptual walkthrough. | Tokenization, embeddings, next-token prediction, temperature, sampling | Illustrated pipeline diagram: "The Life of a Prompt" |
| **36** | **Attention & Transformers** | The breakthrough that changed everything. Understand self-attention intuitively: "which words should pay attention to which other words?" Walk through the "Attention Is All You Need" paper at a high level. | Self-attention, Q/K/V intuition, positional encoding, multi-head attention, why transformers beat RNNs | Annotated walkthrough of a transformer processing a sentence |
| **37** | **The Free Energy Principle** | Enter neuroscience's grand unified theory. The brain as a prediction machine that minimizes surprise. Explore Karl Friston's Free Energy Principle — how the brain builds models of the world and updates them constantly. | Predictive processing, prediction error, active inference, Bayesian brain, surprise minimization | Written reflection: "Is the brain just a prediction engine?" |
| **38** | **The Hippocampus: Memory's Architect** | Deep dive into the hippocampus — how biological memory actually works. Memory consolidation, spatial navigation (place cells, grid cells), memory replay during sleep, and why damage here erases the ability to form new memories. | Hippocampal anatomy, place cells, grid cells, memory consolidation, HM case study | Diagram: hippocampal memory circuit + summary of Patient HM |
| **39** | **The Artificial Hippocampus** | Bridge biology and AI. Explore memory-augmented neural networks, episodic memory systems, and how researchers are trying to give AI its own "hippocampus." Look at Neural Turing Machines, DNC, and modern memory architectures. | Memory-augmented networks, Neural Turing Machines, Differentiable Neural Computers, episodic memory in LLMs | Research summary: "Can we build an artificial hippocampus?" |
| **40** | **Synthesis: Brains, Machines & the Future** | Connect everything. What do brains and neural networks truly share? Where does the analogy break? What would a "truly brain-like AI" look like? Write your synthesis. | Integration of all concepts, current research frontiers, philosophical implications | Final essay: "What Brains and Machines Share — and What They Don't" |

**Milestone 2 Complete.** You now understand the architecture of intelligence from both sides — the biological brain and the artificial network. You can speak fluently about neurons, transformers, attention, memory, and the cutting-edge theories connecting them.

---

## Tools & Resources Summary

### Milestone 1 Tools
| Category | Tools |
|----------|-------|
| **Chat & Productivity** | ChatGPT Plus (Canvas), Claude, Perplexity, Microsoft 365 Copilot |
| **Visual Design** | Midjourney, DALL-E, Canva AI |
| **Video & Audio** | HeyGen, Runway, CapCut AI, Descript |
| **Coding & Building** | v0.dev, Replit Agent, Cursor, Claude Code |
| **Knowledge & Research** | Google NotebookLM, Obsidian, Custom GPTs |
| **Agents & Infrastructure** | MCP Servers, OpenAI API, Claude API, Zapier/n8n |
| **Deployment** | Vercel, GitHub, Supabase |

### Milestone 2 Resources
| Type | Resources |
|------|-----------|
| **Interactive** | TensorFlow Playground, Desmos, 3Blue1Brown (Neural Networks series) |
| **Videos** | 3Blue1Brown "Neural Networks", Andrej Karpathy "Intro to LLMs", Yannic Kilcher |
| **Papers (high-level)** | "Attention Is All You Need" (Vaswani et al.), Friston's Free Energy overview |
| **Books** | "The Brain That Changes Itself" (Doidge), "Make Your Own Neural Network" (Rashid) |
| **Case Studies** | Patient HM, AlexNet, GPT evolution, Tesla Autopilot |

---

## Progress Tracking

Progress is tracked outside this README, in [`trackers/`](trackers/) — one checklist file per phase, added when that phase actually starts. See [trackers/README.md](trackers/README.md) for the convention and current status.

---

## For AI Agents

If you are an AI agent making changes anywhere in this repository — adding hour folders, updating trackers, restructuring content — **update this README to reflect those changes before finishing your work.** This file is the entry point for anyone (human or agent) cloning the repo cold; it must stay in sync with what's actually on disk, not describe a structure that no longer matches reality.

---

*Plan built on the Techmentry AI Pathway, customized for Nithila's learning objectives.*
