# Spring Boot AI Guardrails (starter)
A Java 25 / Spring Boot 4.0 / Maven reference for evidence-based AI-assisted engineering. It applies the same checks to human and AI code. This is a starter, not a production-ready certification.

## Quick start
Install JDK 25. Maven is not required: `./mvnw` (or `mvnw.cmd` on Windows) downloads the pinned, checksum-verified Maven 3.9.16 on first use. (To target Java 21 instead, change `java.version` in `pom.xml` and `java-version` in the three workflows.) From this directory:
```sh
./mvnw spotless:apply
./mvnw -B clean verify
```
The first command formats files. The second runs Maven Enforcer, Error Prone and NullAway at compile time, unit/HTTP/architecture tests, Spotless, PMD, SpotBugs with FindSecBugs and the JaCoCo coverage gate, and writes a CycloneDX SBOM to `target/classes/META-INF/sbom/`. Inspect output under `target/`. The sample is a tiny public price-calculation endpoint (`GET /subtotal`) showing a validated, bounded request record, RFC 9457 problem-detail 400 responses, HTTP-level negative tests and a health-only Actuator surface with liveness/readiness probes. It is not a production application or security implementation: it intentionally omits persistence and authentication; do not deploy as-is. Plugin compatibility was checked with JDK 25.0.4 and Maven 3.9.16 on 2026-11-27.

## AI integrations
- Claude Code: `CLAUDE.md`, `.claude/agents/`, `.claude/skills/`.
- Codex: `AGENTS.md`, `.codex/agents/`, `.agents/skills/`.
- Copilot: `.github/copilot-instructions.md`, `.github/agents/`, `.github/skills/`.
Adapters are example definitions and must be tested with your installed client; tool names, discovery and orchestration vary. Read-only reviewer intent is not a security boundary; configure runtime permissions. All three skill copies contain the same instructions. Update them together.

## Adopt in an existing project
Merge POM plugins, `.mvn/jvm.config` (needed by Error Prone), PMD rules and the SpotBugs filter into your existing build (do not replace its parent or dependency management). Add `@NullMarked` package by package so NullAway can be adopted incrementally. Copy the contract, policy and relevant adapter files; adapt package-specific ArchUnit tests. Start with a baseline, triage findings and require CI checks on protected branches. Workflows pin actions to full commit SHAs and verify tool downloads by checksum; Dependabot proposes updates. Choose a license before a public release.

## Included / not yet enforced
Each concern has one gating tool; see the ownership table in `docs/policy.md`.

| Where | Tools |
|---|---|
| `./mvnw -B clean verify` | Maven Enforcer, Error Prone, NullAway + JSpecify, JUnit 5, Mockito, ArchUnit, Spotless, PMD, SpotBugs + FindSecBugs, JaCoCo gate (80% line, 70% branch), CycloneDX SBOM |
| `.github/workflows/quality.yml` | The Maven gate above, with reports uploaded |
| `.github/workflows/security.yml` | Gitleaks (full history), Trivy on the SBOM (also daily) |
| `.github/workflows/codeql.yml` | CodeQL `security-extended` |
| `.github/dependabot.yml` | Weekly Maven and GitHub Actions updates |
| Application | Actuator (health and probes only), graceful shutdown |

Also included: 8 reviewer definitions and 6 skills per client, seeded review examples and an evaluation plan.

Not wired (add when needed, see adoption tiers in `docs/policy.md`): Testcontainers, PIT, JMH, Gatling/k6, OpenRewrite, container image scanning, OpenTelemetry, real database or authentication tests, automatic agent orchestration. GitHub branch protection, secret-scanning push protection and code-scanning settings must be enabled in the repository settings.

## References
- https://spotbugs.readthedocs.io/en/stable/maven.html
- https://docs.pmd-code.org/latest/pmd_rules_java_codestyle.html
- https://github.com/diffplug/spotless/tree/main/plugin-maven
- https://www.archunit.org/userguide/html/000_Index.html
- https://errorprone.info/docs/installation
- https://github.com/uber/NullAway/wiki/JSpecify-Support
- https://maven.apache.org/enforcer/enforcer-rules/
- https://github.com/gitleaks/gitleaks
- https://trivy.dev/latest/docs/target/sbom/
- https://docs.github.com/en/code-security/code-scanning
- https://docs.spring.io/spring-boot/reference/actuator/endpoints.html
- https://docs.spring.io/spring-boot/reference/testing/testcontainers.html
- https://cheatsheetseries.owasp.org/cheatsheets/Secure_Coding_with_AI_Cheat_Sheet.html
