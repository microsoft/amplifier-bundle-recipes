# Recipe System

You have access to the **recipes** tool for multi-step AI agent orchestration.

## Recipe Authoring Lifecycle (REQUIRED)

All recipe work MUST follow this lifecycle. Do NOT write recipe YAML directly.

| Phase | Agent | Purpose |
|-------|-------|---------|
| 1. Author   | `recipes:recipe-author`    | Create, edit, validate, debug recipes |
| 2. Validate | `recipes:result-validator` | Verify recipe meets user's original intent |
| 3. Document | `recipes:generate-recipe-docs` recipe | Generate co-located DOT+PNG flowcharts |

### Why This Matters

- `recipe-author` ensures **technical correctness** (valid YAML, proper schema, best practices)
- `result-validator` ensures **intent alignment** (solves what the user actually asked for)
- Skipping either step results in recipes that are syntactically valid but may not solve the right problem

### The Workflow

1. **User describes intent** → Delegate to `recipes:recipe-author`
2. **recipe-author creates/edits** → Provides recipe + intent summary for validation
3. **Delegate to `recipes:result-validator`** → Pass the recipe AND conversation context
4. **On PASS** → Present to user
5. **On FAIL** → Return to recipe-author with feedback, iterate

**Anti-pattern**: Writing recipe YAML directly, even if you know the schema. You lose clarifying questions, context accumulation, and validation against intent.

---

## Recipe schema v2 — required for any recipe with `agent:` steps

Every recipe that names an agent carries this header. It is the default, not an option.

```yaml
schema_version: 2
dependencies:
  - source: "git+https://github.com/microsoft/amplifier-foundation@main"
    kind: bundle
    required_agents:
      - "foundation:zen-architect"
      - "foundation:explorer"
```

**Why**: without the header, `agent:` resolves from the **calling session's** agent map. The recipe runs in the bundle it was written in and nowhere else — elsewhere it fails outright, or silently resolves a *different* agent of the same name. With it, agents resolve from the recipe's own declared closure, so the same file runs from any bundle, in-session or through the standalone `recipe-runner` CLI.

**Rules**

- List **every** namespaced (`ns:name`) agent a step references, under the `required_agents` of the dependency whose bundle ships it. One `dependencies` entry per source bundle.
- A recipe using agents from its **own** bundle declares that bundle too — self-referential declarations are correct, not redundant.
- **Track canonical Amplifier sources at `@main`.** Refresh resolution for new
  work and retain its resolved revisions in the run lock and provenance. Do not
  rewrite an earlier run's evidence or bypass trust checks to resume it.
- `agent: self` needs no declaration and cannot be declared.
- Unknown manifest keys are a parse ERROR, not silently ignored — typos fail loudly.

**When an agent is missing**

Symptoms: `Agent 'foundation:git-ops' not found in configuration`; a result labelled `legacy-caller-bound`; or the validator finding `RECIPE_LEGACY_AGENT_REFS`.

Two remedies, both on the shipped recipe:

1. No v2 header → add one declaring the bundle that ships the agent.
2. Header present but the agent is outside the closure → add the bundle to `dependencies`, the agent to `required_agents`.

**NEVER rename agents to whatever the current bundle happens to expose, and never fork a local copy of a shipped recipe to dodge a missing agent.** Both bind the recipe harder to one caller and leave the shipped file broken for everyone else. Declare the dependency and fix the shipped recipe upstream.

Full reference: `docs/RECIPE_SCHEMA.md` → "Schema v2".

---

## How to Run Recipes

### Conversational (Recommended)

Within an Amplifier session, just ask naturally:

```
"Run the feature-announcement recipe"
"Execute the code-review recipe on src/auth.py"
"Run repo-activity-analysis for the last week"
```

Amplifier will invoke the recipes tool with the appropriate parameters.

### CLI (Direct Tool Invocation)

From the command line, use `amplifier tool invoke`:

```bash
# Basic execution
amplifier tool invoke recipes operation=execute recipe_path=recipes:examples/code-review-recipe.yaml

# With context variables
amplifier tool invoke recipes \
  operation=execute \
  recipe_path=recipes:examples/feature-announcement.yaml \
  context='{"user_description": "Added new caching layer"}'

# List active recipe sessions
amplifier tool invoke recipes operation=list

# Resume an interrupted recipe
amplifier tool invoke recipes operation=resume session_id=<session_id>

# Validate a recipe without running it
amplifier tool invoke recipes operation=validate recipe_path=my-recipe.yaml
```

**Note**: There is no `amplifier recipes` CLI command. Recipes are invoked via the `recipes` tool, either conversationally or through `amplifier tool invoke`.

## What Recipes Solve

Recipes are declarative YAML workflows that provide:
- **Orchestration** - Coordinate multiple agents in sequence or parallel
- **Resumability** - Automatic checkpointing; resume if interrupted
- **Approval Gates** - Pause for user or delegated-agent review at critical checkpoints
- **Context Flow** - Results from each step available to subsequent steps

## When to Use Recipes

**Use recipes when:**
- Tasks have multiple sequential steps requiring different agents
- The workflow will be repeated (worth encoding as reusable YAML)
- User or delegated-agent approval checkpoints are needed between phases
- Work might be interrupted and needs resumption
- Context must accumulate across agent handoffs

**Use direct agent delegation when:**
- Tasks are single-step or simple
- Real-time interactive iteration is needed
- The workflow is exploratory or ad-hoc

## Tool Operations

| Operation | Use For |
|-----------|---------|
| `execute` | Run a recipe from YAML file |
| `resume` | Continue an interrupted session |
| `validate` | Check recipe YAML before execution |
| `list` | Show active sessions |
| `approvals` | Show pending approval gates |
| `approve/deny` | Respond to approval gates |

Agents may approve on the user's behalf within delegated scope; escalate when
confidence requires user feedback, not merely because a gate exists.
An `approve` call alone proves neither human identity nor delegated authority.
The legacy history reason `"Approved by user"` is compatibility wording, not
human attestation; structured provenance records the observed path with unknown
actor/delegation when the host supplies no trusted identity.

## Recipe Paths

The `recipe_path` parameter supports `@bundle:path` format for referencing recipes within bundles. Prefer this format over absolute paths for portability. See the `recipes` tool description for examples.

## Example Recipes

Reach for a worked example before writing a recipe from scratch — they live in `@recipes:examples/`:

- `simple-analysis-recipe.yaml` — basic sequential workflow
- `code-review-recipe.yaml` — multi-stage review with conditional execution
- `dependency-upgrade-staged-recipe.yaml` — workflow with user or delegated-agent approval gates

For the complete catalog, read `recipes:docs/EXAMPLES_CATALOG.md`.

## Provider and Model Selection

Recipe steps can specify which provider and model to use, enabling cost/capability optimization per step.

### Basic Usage

```yaml
steps:
  - id: "quick-classification"
    agent: "foundation:explorer"
    provider: "anthropic"
    model: "claude-haiku-*"         # Fast, cheap for simple tasks
    prompt: "Classify this as bug/feature/question"

  - id: "deep-analysis"
    agent: "foundation:zen-architect"
    provider: "anthropic"
    model: "claude-opus-4-*"        # Best reasoning for complex work
    prompt: "Design the architecture for..."
```

### Glob Pattern Matching

Model names support glob patterns (fnmatch-style) for flexible version matching:

| Pattern | Matches |
|---------|---------|
| `claude-sonnet-*` | Latest claude-sonnet version |
| `claude-opus-4-*` | Any claude-opus-4 variant |
| `gpt-*` | Any GPT model |
| `claude-sonnet-4-5-20250514` | Exact model version |

### Model Selection Strategy

| Task Type | Recommended Model | Why |
|-----------|-------------------|-----|
| Simple classification, yes/no | `claude-haiku-*` | Fast, cheap, sufficient |
| Code implementation, analysis | `claude-sonnet-*` | Good balance of speed/capability |
| Architecture, strategy, security | `claude-opus-*` | Best reasoning, worth the cost |
| Quick summaries, formatting | `claude-haiku-*` | No deep reasoning needed |

### Fallback Behavior

- If specified provider not configured → uses default provider (warning logged)
- If model pattern has no matches → uses provider's default model, resolved to a real
  model id (warning logged). Never the empty string — an empty model overwrites the
  provider's own default and the run dies with "model: String should have at least 1
  character".
- If a model is written as a bare id rather than a pattern (no `*`, `?`, `[`) → used
  verbatim, so a family name like `claude-haiku` 404s. Pin `claude-haiku-*` instead.
- **`model:` without `provider:` is silently discarded** — the step runs on the session
  default. Always write the two together. Validation warns with
  `RECIPE_MODEL_WITHOUT_PROVIDER`.
- If no provider/model specified → uses session's configured provider

## Quick Gotchas

- **Field access requires parsing**: Use `parse_json: true` on bash/agent steps if you need `{{result.field}}` access
- **Bash JSON construction**: Use `jq` to build JSON, never shell variable interpolation (breaks on quotes/newlines)
- **Nested context**: Template variables in nested objects are resolved recursively
- **Model patterns**: Use glob patterns like `claude-sonnet-*` to auto-select latest versions

## Presenting Recipe Results

When a recipe produces output designed for external use (announcements, reports, summaries meant for Teams/Slack/email):

**ALWAYS wrap the result in code fences** when presenting to the user:

```
Here's the announcement ready for posting:

\`\`\`
[formatted content here]
\`\`\`
```

**Why**: Terminal reflow destroys intentional line breaks. Without code fences, carefully formatted multi-line output becomes an unreadable wall of text.

**Detection heuristic**: If the output has multiple lines with consistent structure (bullets, numbered items, labeled sections), it likely has intentional formatting. Wrap it.

This applies to:
- Announcement text (Teams, Slack, Discord posts)
- Report summaries with structured sections
- Any output the user will copy-paste elsewhere

## Getting Help

**Delegate to `recipes:recipe-author`** when users need to:
- Create new recipes (conversational workflow design)
- Validate, debug, or improve existing recipes
- Learn about recipe capabilities or patterns
- Add advanced features (loops, conditions, parallel execution, approval gates)
- Decide whether to extract sub-recipes vs keep steps inline (modularization)

The recipe-author agent has complete schema knowledge and will ask clarifying questions to design the right workflow. Don't attempt to write recipe YAML directly—delegate to this expert.

**Use `recipes:result-validator`** for:
- Objective pass/fail assessment of step outcomes or workflow results
- Systematic evaluation against criteria or rubrics
- Formal verdicts needed for automation decisions or approval gates

**Diagrams are auto-maintained:** `validate-recipes` Phase 7 auto-regenerates stale or missing DOT+PNG diagrams with LLM-enhanced accessible labels by default. Set `enhance_diagrams: "false"` to get structural-only regeneration (faster, no LLM cost). Run `recipes:recipes/generate-recipe-docs.yaml` directly for bulk generation or to force a full refresh.
