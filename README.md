# Gravito Demo

> **See Gravito in action: gate blocks → patch → pass → proof block**

This repository demonstrates Gravito's AI governance workflow. Fork it, open a PR, and watch Gravito review your changes.

## What This Demo Shows

1. **Gate Blocks** - The `content/landing-page.md` file intentionally fails Gravito's quality gate
2. **Patch Posted** - Gravito posts inline comments with specific fixes
3. **Rerun Passes** - After applying patches, the gate passes
4. **Proof Block** - Every run generates an auditable proof block

## Quick Start (5 minutes)

### 1. Fork This Repository

Click the **Fork** button above.

### 2. Add Your API Key

1. Go to [gravito.ai/dashboard](https://gravito.ai/dashboard) and get your API key
2. In your fork: **Settings → Secrets → Actions → New repository secret**
3. Name: `GRAVITO_API_KEY`, Value: your API key

### 3. Open a Pull Request

1. Edit `content/landing-page.md` (or create a new branch)
2. Open a PR to `main`
3. Watch Gravito review your changes

## Files in This Demo

```
content/
  landing-page.md      ← Intentionally flawed (will fail gate)
  landing-page-fixed.md ← After applying Gravito patches (passes)

.github/workflows/
  gravito-review.yml   ← PR review gate workflow

proof-blocks/
  example-blocked.json ← What a blocked gate looks like
  example-passed.json  ← What a passing gate looks like
```

## The Intentional Flaw

`content/landing-page.md` has these issues that Gravito will catch:

| Issue | Rubric | Severity |
|-------|--------|----------|
| Missing social proof | `proof_coverage` | High |
| Weak CTA hierarchy | `cta_hierarchy` | Medium |
| No objection handling | `objection_handling` | Medium |
| Vague value proposition | `value_prop_clarity` | High |

**Expected Score:** ~55/100 (below 75 threshold → BLOCKED)

## After Applying Patches

`content/landing-page-fixed.md` addresses all issues:

| Fix | Before | After |
|-----|--------|-------|
| Social proof | None | "Used by 500+ teams" |
| CTA hierarchy | Single weak CTA | Primary + secondary CTAs |
| Objection handling | None | FAQ section |
| Value proposition | Vague | Specific outcomes |

**Expected Score:** ~88/100 (above 75 threshold → PASSED)

## Proof Blocks

Every Gravito run generates a proof block for audit:

```json
{
  "proof_id": "proof_1738400000_abc123",
  "timestamp": "2026-02-01T10:00:00.000Z",
  "decision": "BLOCKED",
  "summary": {
    "total_artifacts": 1,
    "passed": 0,
    "blocked": 1,
    "average_score": 55
  },
  "artifacts": [
    {
      "path": "content/landing-page.md",
      "score": 55,
      "issues": [
        { "rubric": "proof_coverage", "severity": "high" },
        { "rubric": "cta_hierarchy", "severity": "medium" }
      ],
      "patches": [...]
    }
  ]
}
```

## Try It Yourself

1. Fork this repo
2. Add your `GRAVITO_API_KEY` secret
3. Create a branch and edit `content/landing-page.md`
4. Open a PR and watch Gravito review
5. Apply the suggested patches
6. Push and watch the gate pass

## Learn More

- [Gravito Documentation](https://gravito.ai/docs)
- [GitHub Action](https://github.com/samuelrkestenbaum-dot/gravito-action)
- [Pricing](https://gravito.ai/pricing)

---

**Questions?** Open an issue or email support@gravito.ai
