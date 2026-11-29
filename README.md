# Mesh Security Trainer

> **Project moved.** The trainer, practice exercises, web interface, and tests moved to [Open Control Tools](https://github.com/ethanolivertroy/open-ctrl-tools/tree/main/tools/mesh-security-trainer) under `tools/mesh-security-trainer/`. This archive retains the original Gitpod workspace configuration.

Learn to **spot security misconfigurations in service mesh configs** — Istio, Consul, and Linkerd — before they reach production.

Most tools scan a config and hand you a list of problems. This one trains your eye: it shows you a real config and challenges you to find the issues yourself, then reveals what you caught, what you missed, and — for each one — how an attacker exploits it, how to fix it, and which NIST control it maps to.

## Two ways to use it

### 🎯 Practice mode — hunt then reveal
Pick a config, click any line you think is a security problem, and name what's wrong with it. When you're done, get scored:

- **Caught** — right line, right category
- **Close** — right line, wrong category (you smelled it, misdiagnosed it)
- **Missed** — real issues you didn't flag
- **False alarms** — lines you flagged that were actually fine

The reveal is the teaching moment. Every finding comes with an attacker's-eye view, a before/after config diff, and links to the relevant NIST publication and 800-53 controls. A dedicated section covers the hardest skill of all: spotting the dangerous settings that are **missing** from a config, where there's no line to click.

### 🔍 Analyze mode — bring your own config
Paste or upload a real Istio, Consul, or Linkerd config and see every finding immediately, with the same educational treatment. Use this on the mesh you actually run.

## What it checks

117 checks across the three meshes, covering mTLS, authorization/RBAC, certificate management, gossip encryption, egress control, observability, resource limits, and FedRAMP-relevant configuration. Findings are mapped to:

- **NIST SP 800-204 A/B/C** (microservices & service mesh security) and **SP 800-233** (service mesh proxy models)
- **NIST SP 800-207** (zero trust), **800-52** (TLS), **800-57** (key management), and more
- **NIST SP 800-53 Rev 5** controls
- Vendor hardening guidance (Istio, Consul, Linkerd)

Every citation links to the real publication — verified, not generated.

## Run it

```bash
npm install
npm start
# Analyze mode:   http://localhost:3000
# Practice mode:  http://localhost:3000/practice.html
```

Requires Node.js 18+.

## Develop

```bash
npm test          # run the test suite
npm run dev       # start with auto-reload (nodemon)
```

### How it's organized

```
src/
  analyzers/    detection logic per mesh (istio, consul, linkerd) + the finding schema
  knowledge/    verified NIST/vendor links; authored attack/fix/hint lesson content
  learn/        practice exercises and grading
  routes/       HTTP handlers (analyze + practice APIs)
  lib/          shared helpers (summarize, line-number lookup)
public/         the analyze UI, the practice UI, and Monaco editor integration
tests/          analyzer, endpoint, grading, and content-integrity tests
```

Exercise answer keys are **derived by running the analyzers**, so they can never drift from what the tool actually detects. In Practice mode the answers never reach the browser until you submit.

## Contributing

Adding a check, an exercise, or a lesson is straightforward — see the module layout above. Practice exercises live in `src/learn/exercises.js`; the deep teaching content (attacker view, fix diff, hint) lives in `src/knowledge/lessons.data.json`, keyed by finding id.

## License

MIT — see [LICENSE](LICENSE).

## Disclaimer

This is an educational tool. It flags common misconfigurations and maps them to public standards, but passing every check is not a substitute for a full security assessment of your environment.
