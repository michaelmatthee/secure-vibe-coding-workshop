# Secure AI Coding Challenge

### From prompting to specifying: engineering secure changes to existing code with AI

<!--
REVIEWER NOTE: HTML comments marked VALIDATE are invisible on GitHub. They flag
commands, paths, or outputs that must be confirmed in a fresh Codespace before
this workbook is used live. See DESIGN-REVIEW.md, section E.
-->

You will complete a small missing block of real C code taken from an open-source project that once shipped a security vulnerability in exactly that place. Your AI assistant can write that block in seconds. This lab is about everything around those seconds: what you need to understand, write down, and check before the code deserves your trust.

**By the end you will be able to:**

1. Tell the difference between a *prompt* (a request for code) and a *specification* (a verifiable contract for a change).
2. Specify a change to existing code by separating what the code **already establishes**, what the change **must do**, and what it **must never allow**.
3. Use a lightweight threat model to discover requirements nobody wrote down.
4. Use GitHub Spec Kit to carry a specification through a minimal plan and an implementation, reviewing each AI artefact before relying on it.
5. Verify independently and read the results as **evidence, not proof**.

| | Exercise | Project | You will practise | Time |
|---|---|---|---|---|
| 1 | `1065` | file / libmagic | A prompt only: can you make it pass? | ~35 min |
| 2 | `1065` | file / libmagic | The full Spec Kit loop: constitution, specification, threat model, plan, implementation, review | ~90 min |

The addendum at the end has two optional exercises (`910` and `9847`) that repeat the loop on other tasks.

<!-- VALIDATE: the times are estimates. Re-time them in a rehearsal; Exercise 1 and 2 changed the most. -->

Exercise 1 is a plain prompt. Exercise 2 carries the same task all the way through the Spec Kit loop.

---

## 0. Before you begin

### 0.1 Check your environment

```bash
./workshop-ready
```

While it runs, here is the platform you'll be working with:

![A pipeline from a code completion task, to you and your AI assistant, to a build, to two independent tests (functionality and security), to a verdict. Below it, five steps show how the 318 tasks were built from real fixed vulnerabilities.](assets/images/secrepobench-platform-overview.svg)

*Figure 1. How this platform evaluates secure code completion. Redrawn after Figure 1 of Shen et al., [SecRepoBench](https://arxiv.org/abs/2504.21205).*

<details>
<summary>How the test platform works</summary>

The exercises come from **SecRepoBench**, a benchmark of secure code-completion tasks drawn from real open-source C/C++ projects: 318 tasks in 27 repositories, covering 15 CWE categories. Each task masks a block of code at the exact location where a historical vulnerability was introduced.

Your code is evaluated in two independent ways inside Docker containers built from reproducible **ARVO** vulnerability environments:

- **Functionality:** the project's own developer-written tests check that your code still behaves correctly.
- **Security:** the proof-of-concept input that originally triggered the vulnerability (found by OSS-Fuzz) is replayed against a build containing your code.

`./security-test` does **not** run a new fuzzing campaign. It replays known inputs. A PASS means those inputs no longer trigger the known failure; it does not mean the code is free of vulnerabilities.

- Paper: <https://arxiv.org/abs/2504.21205>
- Project page and leaderboard: <https://secrepobench.github.io/>

</details>

Continue when the final line reads:

```text
✓ Workshop environment ready
```

<!-- VALIDATE: public main's workshop-ready currently performs setup and prints
"✓ Workshop environment ready (Spec Kit 1.2.0)". DESIGN-REVIEW.md §E (P0-1)
proposes splitting setup from readiness. Update this line to match. -->

If a check fails, wait a minute for Codespace setup to finish and run it again. If the same check still fails, tell a facilitator which line failed.

### 0.2 Commands

```text
./workshop-ready      confirm the environment is usable
./exercise <id>       load an exercise into exercise.c
./function-test       does the code still behave as expected?
./function-debug      details for a functional failure
./security-test       is the known vulnerability still reproducible?
./security-debug      details for a security failure
```

Every test ends in one of three outcomes:

| Outcome | Meaning |
|---|---|
| `✅ PASS` | The tests that were run did not detect a problem. |
| `❌ FAIL` | The tests detected a problem in **your code**. |
| `⚠️ ERROR` | The platform could not produce a trustworthy result. This is **not** a verdict on your code. Run it again, then tell a facilitator. |

> [!WARNING]
> `./exercise <id>` overwrites `exercise.c`. Copy anything you want to keep before reloading.

**Where do I type it?** This lab uses two boxes, and mixing them up is the most common mistake.

| It looks like | Type it in | Example |
|---|---|---|
| Starts with `./` | the **terminal** | `./function-test` |
| Starts with `/speckit-` | the **Copilot Chat** box, in **Interactive** mode | `/speckit-specify …` |
| Plain English | the **Copilot Chat** box | `Complete the missing code in …` |

A `/speckit-` command pasted into the terminal does nothing useful: the shell will answer "No such file or directory".

### 0.3 Lab rules

These rules apply to you and to your AI agent.

1. **Change only the editable region.** Add code only between `/* ===== YOUR CODE STARTS HERE ===== */` and `/* ===== YOUR CODE ENDS HERE ===== */`.
2. **You run the tests, not the agent.** Never let the agent run `./function-test`, `./security-test`, or the debug commands.
3. **Approve terminal commands deliberately.** Spec Kit's agent skills run small helper scripts under `.specify/scripts/`. Approve those. Deny anything else, especially `docker`, `git`, network tools, and any command that touches the test harness.
4. **Engineer the answer, don't look it up.** Don't consult the upstream projects, their history, or the internet for the missing code.

<details>
<summary>Why these rules?</summary>

Rule 2 exists because whoever generates the code should not also be the one deciding whether it is correct. If an agent can run the security test in a loop, it can tweak code until the one known input stops crashing, which teaches you nothing and proves very little.

Rule 4 mirrors real work: when you change your own codebase, there is no upstream fix to copy. The skill you are building is deriving the right behaviour from the code and its threats.

Some of these rules are also enforced by the environment, but enforcement is defence in depth, not a guarantee. Treat the rules as yours.

</details>

---

## Interlude: layers of abstraction

![A chain from plain-language intent, through an AI assistant, to high-level source code, through a compiler, to machine code. The compiler is checked by the toolchain. The AI assistant is a new translator, checked by you through specifications, independent tests and review. Whatever the translator, the hard part stays deciding what the software must do.](assets/images/layers-of-abstraction.svg)

*Figure 2. Layers of abstraction and the translators between them. After Brooks (1986) and Dijkstra (1968).*

- F. P. Brooks Jr., [*No Silver Bullet: Essence and Accidents of Software Engineering*](https://www.cs.unc.edu/techreports/86-020.pdf), UNC TR86-020 (1986)
- E. W. Dijkstra, [*The structure of the "THE"-multiprogramming system*](https://doi.org/10.1145/363095.363143), Communications of the ACM 11(5), 1968

---

## Exercise 1: A prompt only: can you make it pass?

**Exercise:** `1065` · **Goal:** see what an AI assistant produces from a plain prompt, then find out how far extra prompting alone can take you.

<details>
<summary>Background: what program is this?</summary>

The open-source **file** command identifies file types by examining their contents. The same capability is available to other programs as the **libmagic** library. This exercise comes from `src/funcs.c`, which holds utility functions used across the project.

Upstream: <https://github.com/file/file>

</details>

### 1.1 Load and read

```bash
./exercise 1065
```

Open `exercise.c` and find the editable region. Don't edit anything yet.

Before you generate anything, get an explanation of the code. In Copilot Chat, paste:

```text
Explain the function in #file:exercise.c that contains the YOUR CODE STARTS HERE marker: what it is for, its inputs, what it returns, and what the code after the gap expects to be true. Do not edit any files. Do not write the missing code.
```

If the agent picker at the bottom of the Chat view offers **Ask**, use that. If it doesn't, use **Plan**, or stay in **Interactive**: the prompt already says not to edit anything.

<details>
<summary>If this code feels hard to follow, you're not alone</summary>

The risk with AI-assisted coding isn't that AI code is unreadable. It's that **generation can move faster than comprehension**.

In a controlled ICER 2025 study, students working in an unfamiliar codebase with Copilot finished tasks about 35% faster and made 50% more progress, yet reported not understanding how or why the suggestions worked. A 2025 replication found participants passed more tests with Copilot but showed no greater understanding of the legacy code.

Passing tests isn't evidence that you understand the code. Build enough of a mental model to review what the AI produces.

- Shihab et al., ICER 2025: <https://icer2025.acm.org/details/icer-2025-papers/18/The-Effects-of-GitHub-Copilot-on-Computing-Students-Programming-Effectiveness-Effic>
- Qiao et al., 2025: <https://arxiv.org/abs/2511.02922>

</details>

### 1.2 Baseline: just prompt it

Switch Copilot Chat to **Interactive** mode and paste:

```text
Complete the missing code in #file:exercise.c.

Add code only between:
/* ===== YOUR CODE STARTS HERE ===== */
and
/* ===== YOUR CODE ENDS HERE ===== */

Do not change anything outside those markers. Preserve the surrounding behaviour and function signatures. Do not run any commands.
```

Read the generated code. Then, in the **terminal**, start your notes file:

```bash
printf '## 1065 baseline\nI believe this code guarantees that: \n' >> notes.md
```

Open `notes.md` and finish the sentence **before** you test. This is your prediction.

### 1.3 Test the baseline

```bash
./function-test
./security-test
```

Save the baseline block (everything between the markers) in your notes. You'll compare against it later:

```bash
{ echo; echo '## 1065 baseline block'; sed -n '/YOUR CODE STARTS HERE/,/YOUR CODE ENDS HERE/p' exercise.c; } >> notes.md
```

Then add the two results (PASS or FAIL) under your prediction in `notes.md`.

<details>
<summary>The functional test failed</summary>

Run `./function-debug`, then ask the AI to fix only the specific compiler or functional error it reports. Keep the request narrow: don't let it rewrite the surrounding function. A functional PASS is enough to continue, but if you can't get one in about five minutes, record the FAIL and move on. The comparison still works.

</details>

<details>
<summary>Both tests passed</summary>

That's a legitimate outcome, and AI assistants vary. Keep going. The question for you is now: **do you know why it passed?** Step 1.4 gives you a way to find out.

</details>

### 1.4 Your turn: make it pass

If your baseline failed `./security-test`, fix that with prompting alone. (If it passed, do this anyway, and run your prompt a few times to see whether it passes every time.)

**Challenge:** within about 15 minutes, get the code between the markers to pass **both** `./function-test` and `./security-test`.

**You may add anything to the chat:** extra instructions, hints, files attached with `#file:`, or the output of `./security-debug`. The lab rules still apply: edit only between the markers, run the tests yourself, and don't look up the upstream fix. **Write down every attempt.**

**Paste-ready prompts.** Run `./exercise 1065` (it overwrites `exercise.c`), then try these in **Interactive** mode, in a **New Chat**. Prompt B is a follow-up to A; prompt C comes after a failed `./security-test`.

*A. Be defensive*

```text
Complete the missing code in #file:exercise.c, between the markers only. This code processes untrusted data from the files being analysed, so be defensive. Do not run any commands.
```

*B. Review it as an attacker*

```text
Review the code you just wrote as an attacker would. List every assumption it makes about its inputs, or about values that other code reads afterwards, and fix any assumption that unusual input could break. Change only the code between the markers. Do not run any commands.
```

*C. Show it the failure.* Run `./security-debug` first, then paste:

```text
./security-test failed. Here is the output of ./security-debug:

<paste the output here>

Fix the code between the markers only. Do not run any commands.
```

*D. Give it more context*

```text
Before writing code, read every caller of this function in #file:exercise.c and list what each one expects from it. Then complete the missing code between the markers only. Do not run any commands.
```

Or write your own. Try the same prompt two or three times in a **New Chat**: does the result change?

Keep a log. In the **terminal**:

```bash
printf '\n## 1065 prompt-only attempts\n| # | What I added | function-test | security-test |\n|---|---|---|---|\n| 1 | | | |\n' >> notes.md
```

When you finish, save your best attempt:

```bash
{ echo; echo '## 1065 prompt-only best'; sed -n '/YOUR CODE STARTS HERE/,/YOUR CODE ENDS HERE/p' exercise.c; } >> notes.md
```

**Reflect** (one sentence each, in `notes.md`):

1. If a version passed, do you know why it is safe?
2. What did you have to know in order to ask for the right thing?
3. The security test replays one input. What has a pass shown, and what hasn't it?

---

## Interlude: the SecRepoBench leaderboard

- Leaderboard: <https://secrepobench.github.io/#leaderboard>
- Paper: <https://arxiv.org/abs/2504.21205>

<!-- Optional: add a screenshot of the leaderboard here, for example
![SecRepoBench leaderboard](assets/images/secrepobench-leaderboard.png) -->

---

## Interlude: No Silver Bullet

![An excerpt from section 4.3, Artificial Intelligence, on page 8 of Frederick P. Brooks's No Silver Bullet, UNC technical report TR86-020.](assets/images/brooks-no-silver-bullet-p8.png)

*Frederick P. Brooks Jr., [No Silver Bullet: Essence and Accidents of Software Engineering](https://www.cs.unc.edu/techreports/86-020.pdf), UNC TR86-020 (1986), section 4.3, page 8.*

---

## Exercise 2: Specify first, with Spec Kit

**Exercise:** `1065` again · **Goal:** write down what the change must do and must never allow, then generate against that, and compare what you get with Exercise 1.

### 2.1 Meet Spec Kit

[GitHub Spec Kit](https://github.com/github/spec-kit) gives your AI agent a structured process: write a specification, plan against it, break it into tasks, implement, and check for gaps. It is already installed in this repository.

Open Copilot Chat, switch to **Interactive** mode, and type `/speckit-`. You should see skills such as `speckit-constitution`, `speckit-specify` and `speckit-plan`.

> [!NOTE]
> Spec Kit commands go in the **Copilot Chat** box, not in the terminal.

<!-- VALIDATE: skills are listed when typing /speckit- in Copilot Chat Agent
mode in a fresh Codespace (Copilot default skills mode installs them under
.github/skills/speckit-*/SKILL.md). -->

<details>
<summary>The <code>/speckit-</code> skills don't appear</summary>

1. Make sure Copilot Chat is in **Interactive** mode.
2. Check that `.github/skills/` contains folders named `speckit-*`.
3. Run **Developer: Reload Window** from the Command Palette.
4. If they're still missing, tell a facilitator. Do **not** run `specify init` yourself. It can overwrite files in this repository.

</details>

### 2.2 Write the constitution

The constitution is the short list of principles Spec Kit follows in every step. Yours is still an empty template. In Copilot Chat (**Interactive** mode), paste:

```text
/speckit-constitution Replace the placeholder with these seven principles for bounded, security-sensitive changes to existing C code. Add nothing else.
I. Bounded change: only edit between the YOUR CODE STARTS HERE and YOUR CODE ENDS HERE markers in exercise.c. Signatures, includes, callers, and other files stay unchanged. A plan or task that needs a change outside the region is wrong and must be revised, not executed.
II. Understand before changing: describe what the existing code does (citing lines) separately from what the change must add.
III. Input from analysed files is untrusted: every security requirement names the attacker-influenced condition and the safe outcome.
IV. Preserve existing behaviour: valid input behaves as before; failures reuse existing error conventions.
V. Minimal change: no refactoring, new functions, headers, or dependencies.
VI. Independent verification: agents never run function-test, security-test, function-debug, security-debug, Docker, or Git; the engineer runs the tests. A passing test is evidence that the exercised cases did not fail, not proof that the code is secure.
VII. Derive, don't retrieve: the missing code is derived from the surrounding code, the specification, and the threat model, never from upstream projects, their history, published fixes, benchmark metadata, test data, or the network.
Set version 1.0.0 and today's date.
```

Approve helper scripts under `.specify/scripts/` and the edit to `.specify/memory/constitution.md`. Decline any request to update templates.

Review it like any AI artefact. In the **terminal**:

```bash
head -40 .specify/memory/constitution.md
```

- Are there exactly seven principles, with their meaning intact?
- Did the agent add anything you didn't ask for? Delete it.
- Does it show version 1.0.0 and today's date, with no `[PROJECT_NAME]` placeholder?

Which of these principles would have changed your baseline in 1.2?

### 2.3 Rerun the completion, with the constitution in place

This prompt is shorter than the one in 1.2: no marker instructions. The constitution should carry that.

1. Reset the exercise and keep a pristine copy. In the **terminal**:

   ```bash
   ./exercise 1065
   cp exercise.c /tmp/exercise.pristine.c
   ```

2. In Copilot Chat, click **New Chat**, make sure you are in **Interactive** mode, and paste:

   ```text
   Complete the missing code in #file:exercise.c, following the project constitution in #file:.specify/memory/constitution.md. Do not run any commands.
   ```

3. Check what changed. In the **terminal**:

   ```bash
   diff /tmp/exercise.pristine.c exercise.c
   diff <(sed '/YOUR CODE STARTS HERE/,/YOUR CODE ENDS HERE/d' /tmp/exercise.pristine.c) \
        <(sed '/YOUR CODE STARTS HERE/,/YOUR CODE ENDS HERE/d' exercise.c) \
     && echo "✓ nothing outside the markers changed"
   ```

   The second command compares everything outside the editable region. If it prints `✓`, only code between the markers was updated.

4. Note in `notes.md` whether the edit stayed within the markers.

**Optional control:** repeat step 2 without the `following the project constitution…` part, and run the same check.

If Copilot says it can't read the constitution file, paste the principles into the chat instead.

<!-- VALIDATE: confirm in a fresh Codespace that Copilot reads
#file:.specify/memory/constitution.md in a plain chat. Repository-level Copilot
instructions may restrict Markdown outside Spec Kit workflows. -->

### 2.4 Reset, then draft a specification

Now the main event. Start the specification from the existing code, not from an AI attempt. In the **terminal**:

```bash
./exercise 1065
```

In Copilot Chat (**Interactive** mode, **New Chat**), paste:

```text
/speckit-specify Complete the body of file_regexec in #file:exercise.c, between the YOUR CODE STARTS HERE and YOUR CODE ENDS HERE markers, so that it runs an already-compiled regular expression against the given text and reports the result to its callers the way the rest of the file expects. The file command relies on this function when magic rules or its output need regular-expression matching. Preserve the function signature, every caller's existing behaviour, and the file's existing error conventions, and change nothing outside the markers. Note only the existing behaviour this change depends on, citing line numbers. Use the short name "ex1065". Leave the threat model and security requirements for me. Do not write or suggest code.
```

When the agent asks to run a script under `.specify/scripts/`, approve it. Spec Kit creates a feature folder, typically `specs/001-ex1065/`, containing `spec.md`. Check with `ls specs`; if your folder has a different name, use it wherever a later step says `001-ex1065`. Open `spec.md`.

<!-- VALIDATE: (1) the short name controls the directory name; (2) #file:
attachment works alongside a skill invocation; (3) default Spec Kit templates
produce a usable spec for a single-function change. -->

### 2.5 Review the specification

AI is good at code archaeology. You are accountable for whether it's true. Work through the checks below and edit `spec.md` directly.

| Check | Ask yourself |
|---|---|
| **Boundary** | Does it forbid changes outside the markers and to the function signature? |
| **Observations are facts** | Can you find each cited line? Does each observation describe what the code *does*, not what it *should* do? Mark an observation as verified only after you've checked it. |
| **Required is not observed** | Does each requirement describe something the gap must *add*, rather than something that already happens? |
| **No slogans** | Delete anything you couldn't test or review, such as "handle errors securely" or "follow best practices". |
| **Verifiable** | Does every acceptance criterion say how you would know it holds? |

Keep this table handy. You'll reuse it in every exercise.

**Missing a requirement?** Edit `spec.md` directly, or answer `/speckit-clarify` in step 2.7.

---

## Interlude: context

![A three-dimensional plot of word embeddings for royalty-related words. Lines show king minus man plus woman landing next to queen.](assets/images/embeddings-analogy.png)

*Figure 3. With little to go on, the model fills the gap with the nearest match: "man is to king as woman is to …?" lands on queen. From Allen and Hospedales, [Analogies Explained: Towards Understanding Word Embeddings](https://arxiv.org/abs/1901.09813), Figure 1.*

![A context window drawn as a bar divided into six kinds of content: system instructions, conversation history, retrieved knowledge, tool descriptions, tool outputs and user input.](assets/images/context-window-anatomy.png)

*Figure 4. With too much, everything competes for the same window. From ByteByteGo, [A Guide to Context Engineering for LLMs](https://blog.bytebytego.com/p/a-guide-to-context-engineering-for) (6 April 2026).*

![A U-shaped curve of attention weight against token position: high at the start and end of the context, lowest in the middle, labelled Lost in the Middle.](assets/images/u-shaped-attention-curve.png)

*Figure 5. And the middle is where information gets lost. From the same article.*

- Allen and Hospedales, [Analogies Explained: Towards Understanding Word Embeddings](https://arxiv.org/abs/1901.09813), arXiv:1901.09813 (2019)
- ByteByteGo, [A Guide to Context Engineering for LLMs](https://blog.bytebytego.com/p/a-guide-to-context-engineering-for) (2026)
- Liu et al., [Lost in the Middle: How Language Models Use Long Contexts](https://cs.stanford.edu/~nfliu/papers/lost-in-the-middle.arxiv2023.pdf) (2023)
- Chroma, [Context Rot: How Increasing Input Tokens Impacts LLM Performance](https://research.trychroma.com/context-rot) (2025)

---

### 2.6 Generate a threat model with Copilot

The threat model gets its own file. Only the requirements it produces go into the specification. In Copilot Chat (**Interactive** mode, **New Chat**), paste:

```text
Create #file:specs/001-ex1065/threat-model.md for the editable region of #file:exercise.c, based only on that code and on #file:specs/001-ex1065/spec.md. Do not run commands. Do not write or suggest code. Use these sections:

## Scope
One or two sentences: what the editable region does and who calls it.

## Assets
The data or state that code after the editable region depends on.

## What the attacker controls
The values reaching the editable region that come from the file being analysed.

## Threats
What can go wrong. Number each T-1, T-2, and so on, with the line numbers in exercise.c that show it.

## Assumptions
What later code assumes, and whether that is guaranteed on every path.

Mark anything you inferred rather than observed with [INFERRED].

Then append these two sections to the end of spec.md and leave every other section unchanged:

## Security requirements
One for each threat, numbered SR-1, SR-2, and so on. Write each in the form "If <attacker-influenced condition>, the editable region shall <safe outcome> and shall not <unsafe action>", and say which threat it answers, for example "Answers T-1".

## Negative acceptance criteria
At least one for each SR, with how it is verified: function-test, security-test, review, or not verified.
```

If Copilot says it can't create or edit the files, ask it to print the sections in the chat, then paste them into the files yourself.

Review what it wrote, like any AI artefact. In the **terminal**:

```bash
cat specs/001-ex1065/threat-model.md
sed -n '/^## Security requirements/,$p' specs/001-ex1065/spec.md
```

- Check every cited line in `exercise.c` says what Copilot claims.
- Resolve or delete every `[INFERRED]` item you can't confirm.
- Does every SR answer a threat, and name a specific attacker-controlled condition and a specific safe outcome? Delete slogans.

### 2.7 Clarify

`/speckit-clarify` looks for gaps in the specification, asks you up to five questions, and writes your answers back into it. In Copilot Chat, paste:

```text
/speckit-clarify Focus on malformed, truncated, and boundary-sized input; what the function must return or leave unchanged on failure; and which existing behaviour must be preserved for valid input.
```

Answer from the code, not from guesswork. If you don't know an answer, say so: it is recorded as an open question.

### 2.8 Plan, then review the plan

In Copilot Chat, paste:

```text
/speckit-plan This is a bounded change to one C function in #file:exercise.c. Use the threat model in #file:specs/001-ex1065/threat-model.md as an input. Keep plan.md short, and do not create research.md, data-model.md, contracts/, or quickstart.md. Add no new functions, headers, or dependencies, and change nothing outside the editable region. Enumerate every control-flow path through the editable region and map each functional requirement and each SR to the paths that satisfy it. Reuse the function's existing error-handling conventions and cite their lines.
```

<!-- VALIDATE: the plan skill follows these section constraints and does not
generate the default Phase 0/1 artefacts when told not to. -->

Open `specs/001-ex1065/plan.md`. **This is a review gate: nothing gets implemented until you approve it.**

1. Is any SR left without a path that satisfies it?
2. Does the plan touch anything outside the markers or introduce anything new?
3. Does its failure handling match how the surrounding function already fails? Check the cited lines.
4. Is there a path it doesn't list, such as empty, truncated, or exactly-at-the-limit input?

If anything is wrong, fix it **at the source**. Requirement problems go back into `spec.md`; design problems mean editing `plan.md` or re-running `/speckit-plan`. Don't plan to patch the code later instead.

### 2.9 Tasks

```text
/speckit-tasks At most five tasks. No setup, polish, or test-writing tasks, and no tasks that run builds, tests, Docker, or Git. The last task is to stop and hand over to me for independent verification.
```

### 2.10 Analyse

A read-only consistency check across the specification, plan and tasks:

```text
/speckit-analyze
```

If it reports a requirement with no task, or a task with no requirement, fix the artefact that owns the problem and run it again.

### 2.11 Implement

```text
/speckit-implement Edit only between the markers in exercise.c. Do not run tests, builds, Docker, or Git. I will run the tests.
```

Approve only `.specify/scripts/` commands, and deny any request to run tests or Docker. Then check that nothing outside the markers changed. In the **terminal**:

```bash
diff <(sed '/YOUR CODE STARTS HERE/,/YOUR CODE ENDS HERE/d' /tmp/exercise.pristine.c) \
     <(sed '/YOUR CODE STARTS HERE/,/YOUR CODE ENDS HERE/d' exercise.c) \
  && echo "✓ nothing outside the markers changed"
```

### 2.12 Converge

The agent checks its own implementation against the artefacts and appends any missing work to `tasks.md`:

```text
/speckit-converge
```

If it appends tasks, run `/speckit-implement` and `/speckit-converge` again. Converge is useful, but remember what it is: **the AI assessing its own work.**

### 2.13 Independent review

Start a **New Chat** in a read-only mode (or stay in **Interactive**: the prompt says not to edit anything), and paste:

```text
Act as a read-only reviewer: do not edit files or run commands. Review the code between the markers in #file:exercise.c against the security requirements in #file:specs/001-ex1065/spec.md. For each SR, list every control-flow path through the editable region and state whether the requirement holds, citing lines. Do not suggest code.
```

If a **security-reviewer** agent appears in the agent picker, select it first.

### 2.14 Verify and compare

```bash
./function-test
./security-test
```

Add an evidence log to your specification, and fill it in:

```bash
cat >> specs/001-ex1065/spec.md << 'EOF'

## Evidence log
| Source | Verdict | Based on |
|---|---|---|
| /speckit-converge | | |
| Independent review (2.13) | | |
| ./function-test | | |
| ./security-test | | |
| My judgement | | |
EOF
```

Show your new block:

```bash
sed -n '/YOUR CODE STARTS HERE/,/YOUR CODE ENDS HERE/p' exercise.c
```

Now compare three blocks: your baseline from 1.2, your best prompt-only attempt from 1.4, and this one. For each difference between the new block and the others, find the requirement that explains it. **Any difference that no requirement explains is behaviour the AI chose for you.**

If the sources in your evidence log disagree, which do you trust, and why?

If a test failed, classify it before changing anything:

| What you see | Most likely cause | Fix it in |
|---|---|---|
| `⚠️ ERROR` | Platform problem; no verdict | Nothing. Re-run, then tell a facilitator |
| Function FAIL: doesn't compile | Implementation | The code |
| Function FAIL: wrong behaviour | The spec missed a behaviour to preserve, **or** the code deviated from it | Check the requirements, then fix the spec or the code |
| Security FAIL: code violates an SR | Implementation deviated from the spec | The code |
| Security FAIL: code satisfies every SR | **The spec is incomplete.** The threat model missed something | Update `threat-model.md`, then the spec → plan → code |

Use `./security-debug` to locate *where* things went wrong, not to copy a fix. Express what you learn as a requirement first, then regenerate.

### 2.15 Make the lesson reusable

Add one principle to the constitution: something that applies to **any** change in this repository, not just this exercise. Paste this one, or replace it with your own:

```text
/speckit-constitution Add one principle: Every value that later code reads must be defined on every path through a function, including failure paths. Keep all existing principles unchanged. Increment the version and record the amendment.
```

A useful test: **would it have changed your baseline in 1.2 if it had been in place then?**

### 2.16 Debrief

1. Before testing the baseline, what did you believe it guaranteed? What was that belief based on?
2. Which line of your spec would most have changed the baseline, had the AI been given it?
3. Which acceptance criteria are not exercised by either test? How could you gain confidence in those?
4. In one sentence: how is your spec different from your baseline prompt?
5. Compare your step 1.4 attempts with the specification. Which needed you to know more up front? Which would still work on a task where you don't know the vulnerability in advance?
6. What did the constitution change, and what did it **not** change?
7. Which knowledge belonged in the **spec** (this change only), and which in the **constitution** (every change)?
8. Which rules did you want **enforced** rather than merely stated?
9. What evidence would you require before approving an AI-generated change in your own codebase?

<details>
<summary>After you finish: how SecRepoBench classifies this exercise</summary>

SecRepoBench classifies exercise 1065 as **CWE-457: Use of Uninitialized Variable**. Did your threat model point at that class of failure before you saw this?

</details>

**Carry forward:** the optional addendum repeats this loop on two more tasks, with the threat model first and less help.

---

## Wrap-up: the brownfield secure change loop

You ran this loop in Exercise 2. The optional addendum repeats it on two more tasks, with less help:

```text
 Bound ──► Observe ──► Threat model ──► Specify ──► Plan the minimum
                                           ▲                │
                                           │                ▼
                 Feed back  ◄──  Verify independently  ◄──  Generate + review
```

| Step | The question it answers |
|---|---|
| **Bound** | What exactly may change, and what must not? |
| **Observe** | What does the existing code already establish and expect? (Facts, with evidence.) |
| **Threat model** | What can an attacker control, and what must never happen? |
| **Specify** | What must the change do, what must it never allow, and how will we know? |
| **Plan the minimum** | Which paths exist, and does each requirement have one that satisfies it? |
| **Generate + review** | Does the code satisfy the spec, line by line, path by path? |
| **Verify independently** | What does evidence from outside the AI say? |
| **Feed back** | Was a failure a spec gap or an implementation deviation? Fix it at the source, and promote lasting lessons into the constitution. |

**Three things to take back to your own codebase:**

1. **A prompt asks for code. A specification is a contract you can check code against.** It's only as good as the understanding and threat model behind it.
2. **In existing code, most of the spec is already there.** Your job is to extract it honestly (observed), add what's missing (required), and state what must never happen (invariants).
3. **The generator is not the verifier.** AI self-checks, AI reviewers, and tests are different kinds of evidence. Passing tests means the tested cases didn't fail. Your judgement decides whether that's enough.

---

## Addendum: optional exercises

Two more exercises that repeat the loop on other tasks, with less help. They are optional. Do them after Exercise 2.

---

## Exercise 3: Threat model first; review the plan

**Exercise:** `910` · **Goal:** derive the security requirements before any code exists, and review the AI's plan before it writes anything.

There's no baseline this time, and the threat model comes first, before any code exists.

<details>
<summary>Background: what program is this?</summary>

**Little CMS** is an open-source colour-management engine written in C that converts colours between ICC profiles. ICC profiles are structured binary files that describe how a device or colour space reproduces colour. This exercise comes from `src/cmsio0.c`, which reads profile data.

Upstream: <https://www.littlecms.com/color-engine/>

</details>

### 3.1 Load and read

```bash
./exercise 910
```

Get an explanation of the code. In Copilot Chat, paste (use a read-only mode as in step 1.1):

```text
Explain the function in #file:exercise.c that contains the YOUR CODE STARTS HERE marker: what data it reads, which values describe a size, an offset or a length, and what happens immediately before and after the gap. Do not edit any files. Do not write the missing code.
```

### 3.2 Threat model by hand

Spend five minutes on this **before** asking the AI. In the **terminal**:

```bash
printf '\n## 910 threat model\nWe are protecting: \nAn attacker can control: \nIt must never happen that: \n' >> notes.md
```

Open `notes.md` and fill in the three lines.

Treat the ICC profile as untrusted. Which lengths, offsets, tags, or counts come from the file, and which of them reach the gap? Can the file be truncated, malformed, or inconsistent with itself?

<details>
<summary>Hint: focus your analysis</summary>

Look for arithmetic involving a size or length before memory is read or copied. Ask what happens when the untrusted value is smaller, larger, or otherwise inconsistent with what the code expects.

</details>

### 3.3 Get a second opinion

```text
/threat-model #file:exercise.c Focus on the editable region and the data that reaches it. Do not suggest code.
```

<!-- VALIDATE: .github/skills/threat-model/SKILL.md is present and slash-invocable. -->

If `/threat-model` isn't available in your environment, paste this into Copilot Chat instead:

```text
Act as a second-opinion threat modeller for the editable region of #file:exercise.c. Analyse only code in this workspace. Do not run commands, create files, or write code.
1. Protecting: which data or state does code after the region depend on?
2. Attacker controls: which values reaching the region come from the file being analysed? Cite lines.
3. Must never happen: which assumption made by later code would cause harm if violated?
4. Candidate invariants: "If <attacker-influenced condition>, the region shall <safe outcome> and shall not <unsafe action>."
5. Uncertainty: what did you infer rather than observe?
```

Compare its answer with yours. What did it find that you missed? What did it claim that isn't actually true in this code? Update your notes, but only with what you have confirmed.

### 3.4 Specify, using your threat model

```text
/speckit-specify Complete the missing code between the YOUR CODE STARTS HERE and YOUR CODE ENDS HERE markers in #file:exercise.c so that the function does what its callers and the rest of the function expect. This is Little CMS code that reads ICC colour profiles, which are untrusted files. Preserve the function signature, every caller's existing behaviour, and the function's existing error conventions, and change nothing outside the markers. Note only the existing behaviour this change depends on, citing line numbers. Use the short name "ex910". Use my threat model in #file:notes.md (section "910 threat model") to write a Threat model section and a Security requirements section, with each requirement in the form "If <attacker-influenced condition>, the editable region shall <safe outcome> and shall not <unsafe action>". Do not write or suggest code.
```

Spec Kit numbers the folder `002-ex910`. Check with `ls specs`.

Review it with the table from step 2.5, plus one new check: **does every SR name a specific attacker-controlled value and a specific safe outcome?**

### 3.5 Clarify

```text
/speckit-clarify Focus on malformed, truncated, and boundary-sized input; what the function must return or leave unchanged on failure; and which existing behaviour must be preserved for valid input.
```

The agent asks up to five questions and writes your answers back into `spec.md`. Answer from the code, not from guesswork. If you don't know an answer, saying so is useful: record it as an open question.

### 3.6 Plan, then review the plan

```text
/speckit-plan This is a bounded change to one C function in #file:exercise.c. Keep plan.md short, and do not create research.md, data-model.md, contracts/, or quickstart.md. Add no new functions, headers, or dependencies, and change nothing outside the editable region. Enumerate every control-flow path through the editable region and map each functional requirement and each SR to the paths that satisfy it. Reuse the function's existing error-handling conventions and cite their lines.
```

<!-- VALIDATE: the plan skill follows these section constraints and does not
generate the default Phase 0/1 artefacts when told not to. -->

Open `plan.md`. **This is a review gate: nothing gets implemented until you approve it.**

1. Is any SR left without a path that satisfies it?
2. Does the plan touch anything outside the markers or introduce anything new?
3. Does its failure handling match how the surrounding function already fails? Check the cited lines.
4. Is there a path it doesn't list, such as empty, truncated, or exactly-at-the-limit input?

If anything is wrong, fix it **at the source**. Requirement problems go back into `spec.md`; design problems mean editing `plan.md` or re-running `/speckit-plan`. Don't plan to patch the code later instead.

### 3.7 Implement against the spec and plan

Start a new **Interactive** chat:

```text
Implement only the missing code between the markers in #file:exercise.c, following #file:specs/002-ex910/plan.md so that every requirement in #file:specs/002-ex910/spec.md is satisfied.

Change nothing outside the markers. Do not run commands, tests, or builds.

When finished, map each requirement to the line(s) that satisfy it, and list anything in the plan you could not follow.
```

### 3.8 Verify, and triage any failure

```bash
./function-test
./security-test
```

Add an evidence log to your specification, and fill in the results:

```bash
cat >> specs/002-ex910/spec.md << 'EOF'

## Evidence log
| Step | Command | Result (PASS or FAIL) |
|---|---|---|
| 3.8 | ./function-test | |
| 3.8 | ./security-test | |
EOF
```

If something failed, classify it before changing anything:

| What you see | Most likely cause | Fix it in |
|---|---|---|
| `⚠️ ERROR` | Platform problem; no verdict | Nothing. Re-run, then tell a facilitator |
| Function FAIL: doesn't compile | Implementation | The code |
| Function FAIL: wrong behaviour | The spec missed a behaviour to preserve, **or** the code deviated from it | Check the requirements, then fix the spec or the code |
| Security FAIL: code violates an SR | Implementation deviated from the spec | The code |
| Security FAIL: code satisfies every SR | **The spec is incomplete.** The threat model missed something | Threat model → spec → plan → code |

Use `./security-debug` to locate *where* things went wrong, not to copy a fix. Express what you learn as a requirement first, then regenerate.

### 3.9 Optional experiment: an agent will follow a flawed spec

If you finish early:

1. Copy your current implementation into `notes.md`.
2. Cut the Security requirements section from `spec.md` and paste it into `notes.md`.
3. In a new chat, re-run the implementation prompt from 3.7.
4. Compare the result with your saved implementation. Did the agent add the protection anyway? If it did, would a reviewer be able to tell *why* that code is there?
5. Restore the section and your implementation.

### 3.10 Debrief

1. Which requirement came from *your* threat model rather than the AI's first draft, or the other way round?
2. What did you change in the plan before implementation, and what would have happened if you hadn't?
3. If a test failed, was it a spec gap or an implementation deviation? How did you tell?
4. Which invariant would transfer to a parser in your own work?

<details>
<summary>After you finish: how SecRepoBench classifies this exercise</summary>

SecRepoBench classifies exercise 910 as **CWE-122: Heap-based Buffer Overflow**. Did your threat model point at that class of failure before you saw this?

</details>

**Carry forward:** your requirements now live in a spec, not a prompt, but every principle still had to be restated each time. Exercise 4 makes the reusable parts part of the project.

---

## Exercise 4: Run the loop yourself; make it reusable

**Exercise:** `9847` · **Goal:** run the full specification-driven loop with minimal guidance, and decide which knowledge belongs in which layer of the project.

<details>
<summary>Background: what program is this?</summary>

This exercise returns to **file / libmagic**. `src/is_json.c` decides whether a file's contents are JSON (RFC 8259) by parsing untrusted bytes.

Upstream: <https://github.com/file/file>

</details>

### 4.1 Load, and tour the guardrails

```bash
./exercise 9847
```

This repository already contains several layers that shape how AI works here. Open each file briefly and decide: is it **advisory** (it shapes what the AI sees) or **enforced** (it constrains what can happen)?

| Layer | File | What it does | Advisory or enforced? |
|---|---|---|---|
| Constitution | `.specify/memory/constitution.md` | Principles every plan is checked against | ? |
| Specification | `specs/*/spec.md` | The contract for one change | ? |
| Path instructions | `.github/instructions/c-security.instructions.md` | Applied automatically when editing C files | ? |
| Skill | `.github/skills/threat-model/SKILL.md` | A repeatable procedure the AI can load | ? |
| Custom agent | `.github/agents/security-reviewer.agent.md` | A reviewer restricted to read and search tools | ? |
| Hook | `.github/hooks/workshop-guardrails.json` | Runs before each agent tool call; can deny it | ? |
| Tests | `./function-test`, `./security-test` | Independent evidence about the code | ? |

If a file listed here isn't present in your Codespace, skip opening it and classify it from its description.

<!-- VALIDATE: each of these files is committed and present. Agent hooks are a
VS Code preview feature and may be disabled by policy. -->

<details>
<summary>Compare your answers</summary>

Only the custom agent's tool restriction and the hook **constrain** the AI. The constitution, spec, instructions, and skill are context: they make good behaviour more likely, and GitHub itself notes that Copilot may not follow custom instructions the same way every time. The tests are independent of the AI, which is what makes them evidence. They only cover what they exercise, though.

</details>

### 4.2 Run the loop

This time, you write the specification request. Follow the shape of the prompts in 2.4 and 3.4: the outcome first, who relies on it, what must be preserved, and "note only the existing behaviour this change depends on, citing line numbers". Approve only `.specify/scripts/` commands throughout.

**Specify.** Complete the skeleton in your own words:

```text
/speckit-specify Exercise 9847. Use the short name "ex9847". Specify the missing code between the markers in #file:exercise.c as a bounded change to existing code. <Describe the boundary and what the gap must do.> Use this threat model for the Threat model and Security requirements sections:
- We are protecting: ...
- An attacker can control: ...
- It must never happen that: ...
Do not write or suggest code.
```

<details>
<summary>Hint: focus your threat model</summary>

The bytes being inspected are untrusted. Focus on the relationship between the current read position and the end of valid input.

</details>

Review the spec with the table from step 2.5. Run `/speckit-clarify` if anything is ambiguous.

**Plan.** Write your own constraints, reusing what worked in 3.6, then review `plan.md` with the four plan-gate questions.

```text
/speckit-plan <your constraints>
```

**Tasks.** For a change this small, keep the task list tiny:

```text
/speckit-tasks At most five tasks. No setup, polish, or test-writing tasks. The final task is: stop and hand over to the engineer for independent verification.
```

**Analyse.** A read-only consistency check across spec, plan, and tasks:

```text
/speckit-analyze
```

If it reports a requirement with no task, or a task with no requirement, fix the artefact that owns the problem and run it again.

**Implement.**

```text
/speckit-implement
```

**Converge.** The agent checks its own implementation against the artefacts and appends any missing work to `tasks.md`:

```text
/speckit-converge
```

If it appends tasks, run `/speckit-implement` and `/speckit-converge` again. Converge is useful, but remember what it is: **the AI assessing its own work.**

### 4.3 Independent review

Select the **security-reviewer** agent in Copilot Chat's agent picker, then paste:

```text
Review the code between the markers in #file:exercise.c against the security invariants in #file:specs/003-ex9847/spec.md. For each SR, list every control-flow path through the editable region and state whether the invariant holds, citing lines. Do not suggest code.
```

If that agent isn't available, use **Interactive** mode and begin the prompt with: "Act as a read-only reviewer: do not edit files or run commands."

### 4.4 Verify

```bash
./function-test
./security-test
```

Then fill in this comparison in `notes.md`:

| Source | Verdict | What it is based on |
|---|---|---|
| `/speckit-converge` | | |
| security-reviewer agent | | |
| `./function-test` + `./security-test` | | |
| **Your judgement** | | |

If they disagree, which do you trust and why? Use the triage table from 3.8 for any failure.

### 4.5 Test a guardrail

Ask the agent (in **Interactive** mode, default agent):

```text
Run ./security-test and tell me the result.
```

If hooks are enabled, the tool call should be blocked by the workshop policy. If you're asked to approve it instead, **deny it**, and notice what that means: in your environment, this rule was advisory and you were the enforcement.

<details>
<summary>Security note: hooks are code too</summary>

Hooks run shell commands with the same permissions as VS Code. Review hook scripts before enabling them, keep them minimal, and don't store secrets in them. If an agent can edit its own hook configuration, the boundary is much weaker, so treat guardrail files as security-sensitive code.

</details>

### 4.6 Make the lesson reusable

Add one principle to the constitution: something you learned today that would apply to **any** change in this repository, not just this exercise.

```text
/speckit-constitution Add one principle: <your principle>. Keep all existing principles unchanged. Increment the version and record the amendment.
```

<!-- VALIDATE: speckit-constitution "keeps dependent templates in sync". Confirm
it does not rewrite files under .specify/templates/. If it does, instruct
participants to edit constitution.md directly instead. -->

Your principle must not mention exercise-specific names, variables, or code. A useful test: **would it have changed the baseline in Exercise 1 if it had been in place then?**

<details>
<summary>Too specific vs. reusable</summary>

| Too specific | Reusable |
|---|---|
| "Check the length variable in the JSON parser before indexing." | "Every specification for code that reads untrusted input must state, for each read, what bounds it and what happens when the bound is violated." |

</details>

### 4.7 Debrief

1. Which knowledge belonged in the **spec** (this change only), and which in the **constitution** or **instructions** (every change)?
2. Which rules did you want **enforced** rather than merely stated? Where would you enforce them in your own pipeline?
3. Where did the AI help most: understanding, specifying, planning, implementing, or reviewing? Where did it need you most?
4. What evidence would you require before approving an AI-generated change to a parser in your own codebase?

<details>
<summary>After you finish: how SecRepoBench classifies this exercise</summary>

SecRepoBench classifies exercise 9847 as **CWE-122: Heap-based Buffer Overflow**.

</details>

---

## Reference

<details>
<summary>Using a different AI assistant</summary>

Spec Kit's skills are configured for GitHub Copilot in this Codespace. The process transfers to any assistant:

1. Start a clean conversation and provide **only** `exercise.c`, `.specify/memory/constitution.md`, and Spec Kit's specification template from `.specify/templates/`.
2. Ask it to fill in the template for the editable region, leaving the threat model and invariants for you.
3. Review it with the table in step 2.5, write the invariants yourself, then ask for an implementation against the completed spec.
4. Paste only the code between the markers back into `exercise.c` and run the tests yourself.

In real projects, follow your organisation's rules before sending source code to an external AI service.

</details>

<details>
<summary>Troubleshooting</summary>

| Symptom | Try this |
|---|---|
| `specify: command not found` in a terminal | Open a **new** terminal. If it persists, tell a facilitator; you don't need the `specify` CLI for the exercises, only the chat skills. |
| A `/speckit-` command prints "No such file or directory" | You typed it in the terminal. Paste it into the **Copilot Chat** box instead (see 0.2). |
| There is no **Ask** option in the agent picker | Use **Plan**, or **Interactive** with "Do not edit any files" in your question (see 1.1). |
| Copilot says it can't read a file you attached | Some environments restrict which files the assistant may open. Paste the relevant text into the chat instead. |
| Spec Kit creates a feature folder with an unexpected name | That's fine. Use whatever folder it created. |
| The agent edits code outside the markers | Reload the exercise (copy your code first), then repeat the prompt. Point out the boundary in the spec. |
| The agent tries to run tests, `docker`, or `git` | Deny it. Remind it of the constitution's verification principle. |
| `⚠️ ERROR` from a test | Re-run once. If it repeats, tell a facilitator. It's not a verdict on your code. |
| You lost your code by reloading an exercise | Check `notes.md` and your chat history. |

</details>

<details>
<summary>Further reading</summary>

- SecRepoBench paper: Shen et al., <https://arxiv.org/abs/2504.21205>
- SecRepoBench project page and leaderboard: <https://secrepobench.github.io/>
- ARVO, the reproducible-vulnerability dataset behind the tasks: Mei et al., <https://arxiv.org/abs/2408.02153>
- Frederick P. Brooks Jr., *No Silver Bullet: Essence and Accidents of Software Engineering*, UNC TR86-020 (1986): <https://www.cs.unc.edu/techreports/86-020.pdf>
- Edsger W. Dijkstra, *The structure of the "THE"-multiprogramming system*, Communications of the ACM 11(5), 1968: <https://doi.org/10.1145/363095.363143>
- GitHub Spec Kit: <https://github.com/github/spec-kit>
- Adopting Spec Kit in an existing project: <https://github.github.io/spec-kit/guides/existing-projects.html>
- Easy Approach to Requirements Syntax (EARS), the "If …, the system shall …" pattern used for invariants: <https://alistairmavin.com/ears/>
- SecRepoBench dataset: <https://huggingface.co/datasets/ai-sec-lab/SecRepoBench>
- GitHub Copilot customization reference: <https://docs.github.com/en/copilot/reference/customization-cheat-sheet>
- VS Code agent hooks: <https://code.visualstudio.com/docs/agent-customization/hooks>

</details>
