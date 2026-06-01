# Interview

*As part of the interview, we would be grateful if you could prepare a short presentation (maximum 15 minutes) covering the following:*

## About myself

* PhD student at the Institute of Astronomy
  * Cosmology w/ machine learning
* Why am I interested in teach a course on reproducible research?
  * I actually did my undergrad in engineering, and then worked for 5 years in industry.
  * First as a software engineer and then a machine learning engineer.
  * I worked in a big team of 200 people, all working on a single codebase - something in the industry we call a "monorepo".
  * So I became very familiar with tools for working with many collaborators, like:
    * git and GitHub for version control
    * pytest and other tools for software testing - unit and integration tests - in Python
    * Jenkins and GitHub actions for CI/CD
    * documentation tools like mkdocs and sphinx
    * processes for tracking ideas and progress like kanban boards.
* We needed these tools because we were many people working on shared code, and that code had to be 100% reliable. If something broke or there were bugs, that cost the business money.
  * i.e. the code had to be reliable and mistake-free.

## Why do we need this course?

* So when I saw the invitation for proposals for a course on reproducible research including terms like git, CI/CD, I thought - this is something I am very interested and have a lot of experience in.
  * And I think it's something we don't use enough of in academia.
  * Our code also needs to be reliable and mistake-free - if your results are dependent on some code that someone else can't run or is in some way incorrect - at worst that can impact the validity of your scientific results, but at best it impacts others' perception of the validity of your results.
  * Often that's because we are working in small teams, but that's changing. Groups are getting larger, scientific and engineering codes are getting more complex.
  * And most of all: we now have AIs.
    * These are essentially at the level of junior collaborators on scientific projects now.
    * If they are at the level of a junior collaborator, then we should treat them as such when baking them into our research process.
* That's why I propose a course which teaches the basics of how to develop reliable and mistake-free code using version control, software testing and CI/CD tools, with particular emphasis on how we can use these tools to collaborate with and make better use of AIs.

## Proposed syllabus

*An overview of the proposed syllabus for your course*
*A detailed bullet-point teaching plan/syllabus outlining the topics and concepts that would be covered as part of the course*

Title: Rapid yet reliable research in the age of AI

Summary: Thanks to AI tools, it has never been easier to draft papers from bullet points, write code from ideas, and translate raw data into visual plots for publication. However, this accelerated pace of work means it has also never been easier to accidentally break your code, or lose salient points in your writing. In this course, we will focus on how to use version control tools, and a software practice known as test-driven development, to make the most effective use of AI tools - steering it to do what we intend, and prevent it from breaking or deleting our previous work.

Duration: ~6 hours

Target audience: researchers using quantitative methods e.g. computational simulations, data analysis and statistical inference methods

High level overview:
1. The blessings and pitfalls of AI-assisted research: how LLMs can accelerate your research workflow if you use them well, but also slow you down if you use them badly.
2. An intro to Linux/UNIX: making sure we understand what the commands LLMs are invoking on our computers do.
3. Test driven development: using pytest to reliably reproduce your results, and keep AIs on the rails.
4. Effective use of version control: keeping a record and collaborating with others (including AIs) using git and GitHub.
5. Keeping your code fresh: using continuous integration and development practices to make sure others’ can run your code and reproduce your results in the future.
6. Bringing it all together with showyourwork: an integrated out-of-the-box open source tool for reproducible research using all the techniques we have learned so far.

### Session 1: The blessings and pitfalls of AI-assisted research

*Intro (20 min): framing the problem the rest of the course will solve.*

* What an LLM actually is, in one slide: a next-token predictor trained on text, now wrapped in an agent loop that can read files, run shell commands, and edit code on your machine.
* The current landscape of research-relevant AI tools: chat interfaces (ChatGPT, Claude.ai), in-editor assistants (Copilot, Cursor), and agentic CLI tools (Claude Code, Codex CLI, Gemini CLI).
* Where AI genuinely accelerates research: boilerplate code, plotting, refactoring, drafting docstrings, translating between languages, explaining unfamiliar code, summarising papers.
* Where AI quietly costs you time or credibility: silently rewriting working code, fabricating citations or API calls, "fixing" failing tests by deleting them, producing plausible-but-wrong numerical results, and the sunk-cost spiral of debugging code you never read.
* The thesis of the course: the same engineering practices that let 200 people share a codebase — version control, tests, CI — are exactly what you need to safely delegate work to an AI collaborator.

*Workshop (40 min): a deliberately cautionary tale.*

* Students clone the course repo and open a small, broken-on-purpose data analysis project.
* They are asked to fix it using only a chat LLM, copy-pasting code back and forth — no git, no tests.
* Halfway through, they are asked to add a feature; most will find they have broken the original analysis without noticing.
* Group debrief: what would have caught each mistake? This motivates every subsequent session.

### Session 2: An intro to Linux/UNIX

*Intro (20 min): demystifying the terminal so AI-generated commands are never opaque.*

* Why the shell matters now more than ever: agentic AI tools act through the shell, so reviewing a proposed command is the new "reading a pull request".
* The filesystem as a tree: absolute vs relative paths, `~`, `.`, `..`, and the working directory.
* The essential verbs: `ls`, `cd`, `cp`, `mv`, `rm`, `mkdir`, `cat`, `less`, `grep`, `find`.
* Pipes and redirection (`|`, `>`, `>>`, `<`): the UNIX philosophy of small composable tools.
* Permissions and ownership at a glance, and why `sudo` deserves suspicion when an AI suggests it.
* Environments and isolation: `PATH`, environment variables, and why Python virtual environments (`venv`, `conda`) exist.
* A short taxonomy of dangerous commands students should never run without reading: `rm -rf`, `chmod -R`, `curl … | bash`, force-push, anything touching `~/.ssh` or `.env`.

*Workshop (40 min): a guided shell scavenger hunt.*

* Navigate the course repo entirely from the terminal; find files matching a pattern with `grep -r` and `find`.
* Set up a Python virtual environment and install the project's dependencies.
* Run an LLM CLI tool against the repo and inspect each command it proposes before approving it — practising the habit of reading before executing.

### Session 3: Test-driven development with pytest

*Intro (20 min): tests as executable specifications.*

* What a test actually is: a small program that calls your code with known inputs and asserts the output. Nothing more.
* The TDD loop — red, green, refactor — and why writing the test first is the move that pays off when an AI is doing the implementation.
* Anatomy of a `pytest` test: test discovery, `assert`, fixtures, parametrisation, and `pytest.approx` for floating-point comparisons (essential for scientific code).
* Unit tests vs integration tests vs regression tests, with research examples: a unit test for a likelihood function, an integration test for a full pipeline on a tiny synthetic dataset, a regression test that pins a published figure's summary statistics.
* The AI angle: a passing test suite is the contract you hand an AI. "Make this test pass without changing the test" is a vastly safer instruction than "fix this code".
* Anti-patterns to call out explicitly: tests that assert nothing, tests that the AI quietly weakened, and tests that only pass because of a fixed random seed.

*Workshop (40 min): TDD on a small research function.*

* Students are given a specification for a function (e.g. computing a binned power spectrum or a confidence interval) and asked to write the tests first.
* They then ask an AI to implement the function against the tests, iterating until green.
* Stretch goal: write a regression test that locks in a known result from a previous session's broken project, then ask the AI to refactor — confirming the test catches a deliberately introduced bug.

### Session 4: Effective use of version control with git and GitHub

*Intro (20 min): git as a time machine and a safety net.*

* The mental model: commits as snapshots, branches as pointers, `HEAD` as "where I am now". Avoid the trap of memorising commands without the model.
* The core workflow: `status`, `diff`, `add`, `commit`, `log`, `checkout`/`switch`.
* Branching and merging: feature branches, merge vs rebase at a high level, and resolving a conflict without panicking.
* Remotes and GitHub: `clone`, `push`, `pull`, `fetch`, and what a pull request actually is — a reviewable proposal to change a branch.
* Reading a diff: the single most undervalued skill when working with an AI. Every AI edit should be reviewed as a diff before committing.
* `.gitignore` and what *not* to commit: large data, credentials, notebook outputs, virtualenvs.
* Recovery: `git reflog`, `git restore`, and why "I'll just `rm -rf` and re-clone" is almost never necessary.

*Workshop (40 min): collaborate with an AI through git.*

* Initialise a branch, ask the AI to implement a feature, and review its commits diff-by-diff before merging.
* Deliberately accept a bad AI change, then use `git revert` and `git reflog` to recover.
* Pair up: open a PR against a partner's fork, review their AI-generated changes, and leave comments.

### Session 5: Continuous integration with GitHub Actions

*Intro (20 min): automating the boring guarantees.*

* What CI is, plainly: a server that re-runs your tests on every push, on a clean machine, so "works on my laptop" stops being acceptable evidence.
* Why this matters for reproducibility: a green CI badge is a continuously-renewed promise that a stranger can clone your repo and reproduce your results.
* Anatomy of a GitHub Actions workflow: triggers (`on:`), jobs, steps, runners, and the matrix strategy for testing across Python versions.
* Pinning dependencies and capturing the environment: `requirements.txt`, `pyproject.toml`, lockfiles, and why "it worked last year" usually means an unpinned dependency drifted.
* Beyond tests: linting (`ruff`), formatting (`black`), and type checks (`mypy`) as cheap automated reviewers — particularly useful for catching AI-generated code that is syntactically clever but stylistically inconsistent.
* Caching, secrets, and a brief note on cost/runtime budgets for research workflows that train models or process large data.

*Workshop (40 min): wire up CI for the project so far.*

* Add a `.github/workflows/tests.yml` that installs dependencies and runs `pytest` on push and pull request.
* Deliberately push a breaking change, watch CI go red, and fix it.
* Add a status badge to the README, and configure branch protection so the main branch cannot be merged into while CI is failing.

### Session 6: Bringing it all together with showyourwork

*Intro (20 min): from "my code runs" to "my paper rebuilds".*

* The reproducibility gap: even a well-tested codebase rarely rebuilds the exact figures and numbers in a published paper without manual steps. `showyourwork` closes that gap.
* What `showyourwork` is: a Snakemake-based template that ties together a LaTeX manuscript, the scripts that generate each figure, the data those scripts depend on, and a CI workflow that rebuilds the entire PDF from scratch on every push.
* The dependency graph as the central abstraction: every figure declares its inputs (data, scripts, parameters), and the build system rebuilds only what changed.
* Data handling: Zenodo integration for large datasets, and the difference between code (in git) and data (referenced by DOI).
* The payoff: a reviewer — or your future self — can click one link and rebuild the paper, with every figure traceable back to the exact script and data version that produced it.

*Workshop (40 min): publish a reproducible mini-paper.*

* Start from the `showyourwork` cookiecutter; port the analysis built across previous sessions into a figure script.
* Write a short LaTeX manuscript that includes the generated figure.
* Push to GitHub and watch the CI workflow rebuild the PDF end-to-end from raw inputs.
* Closing discussion: how the same workflow scales from a workshop exercise to a real publication, and how it changes the way you collaborate with AI — every AI-proposed change is now automatically verified against the actual published artefact.

## Format

* Mixed - online and in-person

Delivery format: in person with laptops, though content can also be recorded for later viewing. The workshops will be broken into 6 one-hour sessions. Each session shall start with a 20 minute intro to a particular topic (see below) and the key terminology one would need to approach the rest of the learning of that topic independently (sometimes the greatest barrier to self-study is unfamiliarity with a particular word or concept). This will be followed by a 40 minute guided coding workshop. For the duration of the course students will fork a GitHub repo, which will contain the instructions and boilerplate needed for the 6 one-hour sessions, along with slides, extra learning material, and links to relevant sources of information. The content will focus on Python, but some of the tools used like git, and some of the concepts including pytest and CI/CD, will be widely applicable regardless of programming language.

## Pre-requisites

* Laptop
* Internet
* GitHub account
* LLM API (TBD)

## Demonstration

*A short demonstration of how you teach.*

I'll do a short live demo on **this presentation's own repository**, walking through the full reproducible workflow: propose a change to the slides, open a pull request, let CI/CD confirm the LaTeX still compiles, then merge. The point is that the very slides we're looking at are version-controlled and automatically build-checked — the principles are not abstract, they're already running in front of the audience.

### Talking points

* **What is version control / git?**
  * Git records *snapshots* (commits) of your files over time, so you can see what changed, when, and why — and roll back if needed. Think of it as a time machine and a safety net for your work.
  * A **repository** ("repo") is the project folder git is tracking, together with its full history. **GitHub** is a website that hosts repos so people (and machines) can share and collaborate on them.
  * A **branch** is a parallel copy of the project where you can make changes without affecting the main version until you're ready.

* **What is a pull request (PR)?**
  * A PR is a *proposal* to merge the changes on one branch into another (usually `main`/`master`). It's the unit of collaboration on GitHub.
  * It shows a **diff** — exactly which lines were added or removed — so a human (or you, reviewing an AI's work) can read and approve the change before it lands.
  * PRs are where review, discussion, and automated checks all come together before anything is merged.

* **What is CI/CD and how does it work?**
  * **CI = Continuous Integration:** every time you push a change or open a PR, a server automatically runs your checks (here: "does the LaTeX compile?") on a fresh, clean machine — so "it works on my laptop" is no longer good enough.
  * **CD = Continuous Delivery/Deployment:** the same automation can also publish the result — here, the freshly built PDF.
  * In this repo it's implemented with **GitHub Actions**: a small YAML workflow file says *when* to run (on every PR) and *what* to do (install LaTeX, run `latexmk` on `presentation.tex`). A green tick means it built; a red cross means it didn't.
  * **Branch protection** ties it together: the PR *cannot be merged* unless the build passes — so a broken presentation can never reach the main branch.

* **Why this matters (tie back to the course):** this is exactly how you safely delegate work to a collaborator — including an AI. Every proposed change is reviewed as a diff and automatically verified before it's accepted, so mistakes are caught before they reach your published results.
