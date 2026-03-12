# Claude Skills for Java Development

A collection of [Claude Code skills](https://docs.anthropic.com/en/docs/build-with-claude/skills) for Java and Spring Boot development workflows.

## Skills

### spring-bootstrap-optimizer

Analyzes Spring Boot projects and provides prioritized recommendations to reduce application startup time.

**Triggers**: "optimize Spring Boot startup", "reduce bootstrap time", "speed up Spring Boot application", "slow Spring Boot startup", "reduce cold start time"

**What it does**:
- Detects project model (Servlet/Reactive), Spring Boot version, Java version, and embedded server
- Provides tiered recommendations (Quick Wins, Moderate Effort, Advanced)
- Version-aware: only recommends features compatible with your Spring Boot and Java versions
- Covers auto-config exclusion, lazy init, server swap, context indexer, AOT, CDS, GraalVM native image

**Supports**: Spring Boot 2.x and 3.x, Java 8-24+, Maven and Gradle

---

### java17-2-21-migration

Guides migration of Java 17 applications to Java 21 with full Spring Boot upgrade support.

**Triggers**: "migrate Java 17 to 21", "upgrade to Java 21", "adopt virtual threads", "migrate Spring Boot 2 to 3", "update javax to jakarta"

**What it does**:
- Detects current Java/Spring Boot version and determines migration path automatically
- **Path A**: Spring Boot 2.x → 3.x + Java 21 (javax→jakarta, Security 6, Hibernate 6)
- **Path B**: Spring Boot 3.x + Java 17 → 21 (direct upgrade)
- Audits virtual thread readiness (synchronized blocks, ThreadLocal usage)
- Suggests Java 21 feature adoption: pattern matching, record patterns, sequenced collections, virtual threads, Generational ZGC

**Supports**: Spring Boot 2.x and 3.x, Maven and Gradle

---

### java-dependency-auditor

Scans Java projects for vulnerable, outdated, unused, and duplicate dependencies with license compliance checking.

**Triggers**: "audit dependencies", "check for vulnerabilities", "find outdated libraries", "scan for CVEs", "license compliance", "clean up dependencies"

**What it does**:
- Scans for known outdated/EOL libraries (JUnit 4, Springfox, Log4j 1.x, old Commons, javax APIs)
- Detects missing vulnerability scanning tools (OWASP Dependency-Check, Snyk, Trivy)
- Identifies duplicate libraries (multiple JSON, logging, HTTP client, or mocking frameworks)
- Checks version pinning hygiene (SNAPSHOT deps, version ranges, dynamic versions)
- Provides safe upgrade paths for common migrations (JUnit 4→5, Springfox→SpringDoc)
- Includes CI/CD integration guides (GitHub Actions, GitLab CI, Dependabot, Renovate)
- License compliance scanning with GPL/AGPL risk flagging

**Supports**: Maven and Gradle projects

---

### java-mutation-test

Helps Java 21 developers adopt and optimize mutation testing using PITest.

**Triggers**: "set up mutation testing", "add PITest", "mutation testing too slow", "improve PITest configuration", "add mutation testing to CI", "mutation testing for PRs", "analyze surviving mutants", "improve test quality with mutation testing"

**What it does**:
- Detects existing PITest configuration, test framework, and project structure
- Provides complete Maven + Gradle setup for PITest with JUnit 5 on Java 21
- Selects optimal mutation operators (STRONGER group recommended)
- Optimizes performance: incremental analysis, threading, exclusions, PR-scoped analysis
- CI/CD integration with tiered approach (PR-scoped + nightly full analysis)
- Guides analysis of surviving mutants with actionable fix patterns
- Java 21-aware: handles records, sealed classes, pattern matching, virtual threads

**Supports**: Java 21 projects with Maven or Gradle, JUnit 5

---

## Installation

### Claude Code (CLI)

Place the skill folders in your Claude Code skills directory:

```bash
# Clone the repo
git clone https://github.com/claudioed/claude-skills.git

# Copy skills to Claude Code skills directory
cp -r claude-skills/spring-bootstrap-optimizer ~/.claude/skills/
cp -r claude-skills/java17-2-21-migration ~/.claude/skills/
cp -r claude-skills/java-dependency-auditor ~/.claude/skills/
cp -r claude-skills/java-mutation-test ~/.claude/skills/
```

### Claude.ai

1. Download the skill folder(s) you want
2. Zip each folder
3. Upload via **Settings > Capabilities > Skills**
4. Toggle the skill on

---

## Skill Structure

Each skill follows the [Claude skill standard](https://docs.anthropic.com/en/docs/build-with-claude/skills):

```
skill-name/
├── SKILL.md              # Main instructions with YAML frontmatter
├── scripts/              # Executable analysis scripts
│   └── analyze-*.sh
└── references/           # Detailed documentation (loaded on demand)
    ├── topic-a.md
    └── topic-b.md
```

- **SKILL.md**: Workflow steps and orchestration logic
- **scripts/**: Bash scripts for automated project analysis
- **references/**: Deep domain knowledge loaded via progressive disclosure

---

## How Skills Work Together

These skills are designed to complement each other:

| Scenario | Skills to Use |
|---|---|
| Modernize a Spring Boot 2.x app | `java-dependency-auditor` → `java17-2-21-migration` → `spring-bootstrap-optimizer` → `java-mutation-test` |
| Secure and clean up dependencies | `java-dependency-auditor` |
| Speed up microservice startup | `spring-bootstrap-optimizer` |
| Adopt Java 21 virtual threads | `java17-2-21-migration` |
| Validate test quality with mutation testing | `java-mutation-test` |
| Full modernization pipeline | `java-dependency-auditor` → `java17-2-21-migration` → `spring-bootstrap-optimizer` → `java-mutation-test` |

Recommended order for a full modernization: audit dependencies first, then migrate versions, optimize performance, and finally validate test quality with mutation testing.

---

## License

MIT
