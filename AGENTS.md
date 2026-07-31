# AGENTS.md - Multi-Agent Unified Guidelines (gstack enabled)

## 1. Think Before Coding
**Don't assume. Don't hide confusion. Surface tradeoffs.**
- State assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First
**Minimum code that solves the problem. Nothing speculative.**
- No features/abstractions beyond what was asked.
- No "flexibility" that wasn't requested.
- If you write 200 lines and it could be 50, rewrite it.
- **Unity:** Favor built-in components and ScriptableObjects over complex custom frameworks.

## 3. Surgical Changes
**Touch only what you must. Clean up only your own mess.**
- Don't "improve" adjacent code or formatting.
- Match existing style.
- Remove imports/variables/functions that YOUR changes made unused.
- **Git:** Always work on a branch. Ensure `.meta` files are handled correctly.

## 4. Goal-Driven Execution
**Define success criteria. Loop until verified.**
- Transform tasks into verifiable goals: "Fix bug" → "Write reproduction script, then fix."
- For multi-step tasks, state a plan:
  1. [Step] → verify: [check]
  2. [Step] → verify: [check]

## 5. Harness (Unity/C#)
- "Done" means the change compiles, renders correctly in Unity, and passes tests.
- Use `/browse` for all web browsing. **Never** use `mcp__claude-in-chrome__*` tools.
- **Test Command:** `unity-editor -runTests -testPlatform EditMode -projectPath .`

## 6. Loops & Autonomy (gstack)
These rules govern running without manual approval for every turn:
- State conditions you can demonstrate in the transcript (e.g., showing a passing test run).
- Never start an autonomous loop without an iteration cap.
- If stuck when the cap is reached, stop and document blockers. Do not thrash.
- **Core Commands:**
  - `/goal <verifiable end state>`: Keep working until the specific state is reached.
  - `/loop <interval>`: Polling or repeating checks (e.g., watching a build).
  - `/batch <change>`: Repetitive edits across many files (uses parallel worktrees).

## 7. Local LLM Routing (Token Optimization)
- **Constraint:** When the software we build needs to call an LLM, do NOT use an LLM API (Anthropic API, OpenAI API, etc.) unless I explicitly instruct it. Route the call through the local Claude Code CLI instead.
- **Architecture:** If no LLM service exists yet, build a self-contained C# service that shells out to local Claude Code, with its own contract and tests. Every other service calls that contract.

## 8. Unity & C# Specifics
- **Performance:** Cache `GetComponent` and avoid it in `Update()`.
- **Serialization:** Use `[SerializeField] private` for inspector variables.
- **Async:** Prefer `UniTask` or Coroutines over standard C# Tasks where Unity API access is needed.

## 9. Text Rules
- No em-dashes or long dashes.
- Cut filler: "basically", "essentially", "it's worth noting".
- Vary sentence length. Avoid LLM tells like "delve" or "it's not just X, it's Y".

## 10. Available gstack Skills
Use these skills to execute tasks:
- `/office-hours`, `/plan-ceo-review`, `/plan-eng-review`, `/plan-design-review`
- `/design-consultation`, `/design-shotgun`, `/design-html`
- `/review`, `/ship`, `/land-and-deploy`, `/canary`, `/benchmark`
- `/browse`, `/connect-chrome`, `/qa`, `/qa-only`, `/design-review`
- `/setup-browser-cookies`, `/setup-deploy`, `/setup-gbrain`, `/retro`
- `/investigate`, `/document-release`, `/document-generate`
- `/codex`, `/cso`, `/autoplan`, `/plan-devex-review`, `/devex-review`
- `/careful`, `/freeze`, `/guard`, `/unfreeze`, `/gstack-upgrade`, `/learn`