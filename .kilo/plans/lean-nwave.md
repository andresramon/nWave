# Plan: Create "lean" version of nWave repository

## Objective
Create a streamlined, disciplined subset of nWave targeting new development and brownfield/migration scenarios. Maintain core wave methodology (DISCOVER→DISCUSS→DESIGN→DEVOPS→DISTILL→DELIVER), TDD/BDD discipline, and essential quality gates while removing ~75-80% of skills/agents/commands.

**Target metrics:**
- Skills: ~30 (vs current 149) — 80% reduction
- Agents: ~15-18 (vs current 32) — 55% reduction
- Commands: ~12-15 core commands (vs current 27)
- Repository size: ~5-8MB (vs current 24MB)
- Keep all 6 waves fully functional

---

## Phase 1: Foundation & Branch Setup

### 1.1 Create `lean` branch
- Create `lean` branch from current main (or the latest stable base)
- Add `lean/README.md` documenting scope, target audience, and differences from full version
- Update top-level `kilo.json`/config to recognize `lean` as a deployment profile

### 1.2 Define lean scope document
Create `docs/lean-scope.md` (or `nWave/lean-boundaries.yaml`) specifying:
- **Inclusions**: CORE_WAVE agents, essential CROSS_WAVE_HELPERS, minimal reviewer set, core quality triad
- **Exclusions**: All PBT variants, FP variants, specialized UX patterns, extensive review criteria files, advanced DDD deep-dives, per-language infra patterns
- **Optional/plugins**: List what can be reintroduced via plugin if needed

---

## Phase 2: Agent Pruning (framework-catalog.yaml)

**Keep (15-16 agents):**

| Wave/Type | Agents to Keep | Rationale |
|-----------|---------------|-----------|
| DISCOVER | product-discoverer | Core discovery |
| DIVERGE | diverger | Option generation |
| DISCUSS | product-owner | Requirements & UX |
| DESIGN | solution-architect, system-designer, ddd-architect | Architecture (brownfield needs all three: solution, system-level, domain modeling) |
| DEVOPS | platform-architect | CI/CD & deployment |
| DISTILL | acceptance-designer | BDD scenarios |
| DELIVER | software-crafter (keep only OOP, drop functional-software-crafter) | TDD implementation |
| CROSS | researcher, troubleshooter, documentarist, nwave-buddy | Evidence base, RCA, docs, concierge |
| REVIEWER | software-crafter-reviewer, platform-architect-reviewer, acceptance-designer-reviewer | Top 3: code quality, platform readiness, test quality |

**Remove (16 agents):**
- functional-software-crafter (specialized paradigm — can be plugin)
- data-engineer, agent-builder (niche, keep for advanced users)
- All 11 other reviewers: product-discoverer-reviewer, diverger-reviewer, product-owner-reviewer, solution-architect-reviewer, system-designer-reviewer, ddd-architect-reviewer, researcher-reviewer, troubleshooter-reviewer, documentarist-reviewer, data-engineer-reviewer, agent-builder-reviewer
- Note: we keep 3 reviewers as approved

**Actions:**
- Edit `nWave/framework-catalog.yaml`: remove the 16 agents above from `agents:` section
- Remove corresponding agent definition markdown files from `nWave/agents/`
- Update `agents/` directory to only contain the 16 kept agents
- Remove `public: false` agents not needed (some may already be private)

---

## Phase 3: Skill Pruning (nWave/skills/)

**Keep (30 skills total):**

### A. Core Wave Skills (14)
```
nw-discover/SKILL.md
nw-diverge/SKILL.md
nw-discuss/SKILL.md
nw-design/SKILL.md
nw-distill/SKILL.md
nw-deliver/SKILL.md
nw-devops/SKILL.md
nw-spike/SKILL.md          (important for brownfield validation spikes)
nw-bugfix/SKILL.md         (critical for brownfield maintenance)
nw-tdd-methodology/SKILL.md
nw-bdd-methodology/SKILL.md
nw-jtbd-analysis/SKILL.md
nw-ux-principles/SKILL.md
nw-architecture-patterns/SKILL.md
```

### B. Cross-Wave Helper Skills (6)
```
nw-research-methodology/SKILL.md   (researcher's core skill)
nw-document/SKILL.md              (documentarist's core skill)
nw-buddy/SKILL.md                 (plus buddy sub-skills: command-catalog, project-reading, wave-knowledge, ssot-knowledge)
nw-rigor/SKILL.md                 (quality profile control)
nw-investigation-techniques/SKILL.md  (troubleshooter foundation — replace root-why with this broader skill)
nw-mutation-test/SKILL.md         (quality gate — mutation testing basics)
```
*Remove: nw-five-whys-methodology (covered by investigation), nw-post-mortem, nw-brainstorming, nw-taste-evaluation, nw-interviewing-techniques, nw-opportunity-mapping, nw-user-story-mapping, nw-leanux, hotspot, optimize-tests, refactor, mikado, roadmap, continue, fast-forward, finalize, execute, forge, diagram, etc.*

### C. Reviewer Infrastructure (4)
```
nw-review/SKILL.md                (review dispatcher)
nw-review-workflow/SKILL.md       (process)
nw-review-output-format/SKILL.md  (report structure)
nw-tdd-review-enforcement/SKILL.md (TDD compliance as primary quality gate)
```
*Remove: All 33 agent-specific `*-review-criteria` and `*-critique-dimensions` files. Consolidated into the 4 framework files.*

### D. Specialized Fundamentals (2)
```
nw-security-by-design/SKILL.md    (essential security baseline)
nw-pbt-fundamentals/SKILL.md      (property-based testing concepts only — no language variants)
```
*Remove: All 10 language PBT variants, all 10 FP variants, all architectural deep-dives (sd-patterns*, ddd-*), formal verification (tlaplus), performance testing (stress, query-opt), advanced quality, UX pattern variants, security/governance variants, infrastructure deep-dives, database selection, etc.*

### E. Essential Supporting (4)
```
nw-deliver-orchestration/SKILL.md
nw-collaboration-and-handoffs/SKILL.md
nw-shared-artifact-tracking/SKILL.md
nw-stakeholder-engagement/SKILL.md
```

**Total kept: 14 + 6 + 4 + 2 + 4 = 30 skills**

**Removal actions:**
- Delete entire directories for removed skills from `nWave/skills/`
- Remove corresponding plugin skill files from `plugins/nw/skills/`
- Update `plugins/nw/skills/` to only keep duplicates of the 30 retained skills
- Ensure no orphaned references remain

---

## Phase 4: Command Pruning (plugins/nw/commands/)

**Keep (13 commands):**

| Command | Wave | Agent(s) | Reason |
|---------|------|---------|--------|
| `discover.md` | DISCOVER | product-discoverer | |
| `diverge.md` | DIVERGE | diverger | |
| `discuss.md` | DISCUSS | product-owner | |
| `design.md` | DESIGN | solution-architect, system-designer, ddd-architect | |
| `devops.md` | DEVOPS | platform-architect | |
| `distill.md` | DISTILL | acceptance-designer | |
| `deliver.md` | DELIVER | software-crafter, platform-architect | orchestrates all |
| `spike.md` | SPIKE | software-crafter, functional-software-crafter → update to only software-crafter | |
| `bugfix.md` | SPIKE/CROSS | troubleshooter + software-crafter | |
| `new.md` | CROSS | — | Entry point wizard |
| `continue.md` | CROSS | — | Resume workflow |
| `buddy.md` | CROSS | nwave-buddy | Concierge |
| `rigor.md` | CROSS | — | Quality profile selector |

**Remove (14 commands):**
- `document.md` (use buddy or external docs — too generic for lean)
- `diagram.md` (visualization tool — can be external)
- `review.md` (kept as skill only; command dispatches to reviewers which are removed)
- `execute.md` (manual step execution — advanced; keep for power users? Decision: remove for ultra-minimal)
- `finalize.md` (archiving — can be manual or simplified)
- `fast-forward.md` (skip-wave — against disciplined wave approach)
- `forge.md` (artifact generation — advanced)
- `hotspot.md` (analytics — can be external)
- `mikado.md` (refactoring roadmap — advanced, use rigor profile instead)
- `optimize-tests.md` (test-optimizer agent not kept)
- `roadmap.md` (manual roadmap — keep? Decision: remove, use deliver orchestration)
- `root-why.md` (covered by investigation skill)
- `diverge.md` (already in list — duplicate entry)
- `mutation-test.md` (mutation testing configured via rigor, not separate command)

*Note: `spike.md` references functional-software-crafter in original — must be updated to remove that agent.*

**Actions:**
- Delete removed command files from `plugins/nw/commands/`
- Edit kept commands to remove references to removed agents (e.g., `software-crafter, functional-software-crafter` → `software-crafter`)
- Keep `nw/` template files in `nWave/templates/` but curate to essentials (see Phase 5)

---

## Phase 5: Template & Skill Consolidation

Templates in `nWave/templates/` support the wave commands. Keep only the templates for kept commands.

**Keep:**
- `deliver-outside-in-tdd.yaml` (DELIVER)
- `distill-acceptance-tests.yaml` (DISTILL)
- `design-architecture-interactive.yaml` (DESIGN)
- `devops-production-readiness.yaml` (DEVOPS)
- `discuss-requirements-interactive.yaml` (DISCUSS)
- `nwave-complete-methodology.yaml` (full orchestration)

**Remove:**
- Any templates for removed commands (if present)

Consider creating a **`lean-templates.yaml`** that defines a streamlined methodology (fewer steps per wave) to match the lean command set.

---

## Phase 6: Scripts, Plugins & Build Pruning

### 6.1 Build distribution whitelist
Edit `scripts/build_dist.py`:
- The `UTILITY_SCRIPTS` whitelist controls what goes to end-users
- Review the list; remove scripts that are only needed for removed features
- Keep: core installer scripts (`install_nwave.py`, `uninstall_nwave.py`, `verify_nwave.py`, `preflight_checker.py`), shared utilities (`agent_catalog.py`, `install_paths.py`, `git_hooks_paths.py`, `frontmatter.py`, `skill_distribution.py`, `platform_contracts.py`, `settings.py`, `version.py`), validation (`validate_step_file.py`), docgen (`docgen.py`)
- Consider removing: `trace_message.py`, `next_version.py`, `bump_version.py`, `ci_gate.py`, `cleanup_tags.py`, `collect_coauthors.py`, `generate_changelog.py`, `simulate.py`, `slack_failure_reason.py`, `read_toml_field.py` (release utilities), `measure_doc_tokens.py` (dev only), `update_command_references.py` (dev only), `fix_agent_skill_paths.py` (dev only)
- Result: leaner installer package

### 6.2 Hooks pruning
`scripts/hooks/` contains many pre-commit/post-commit hooks.
- Keep essential quality hooks:
  - `commit_msg.py` (commit lint)
  - `validate_tests.py` (test compliance)
  - `check_documentation_freshness.py`
  - `validate_skill_hashes.py`
  - `nwave-step-structure-validator.py` (core TDD structure check)
  - `nwave-tdd-validator.py`
  - `nwave-attribution-hook.py`
  - `check_trailing_whitespace.py`, `check_end_of_file.py`, `check_merge_conflicts.py`, `check_json_syntax.py`, `check_markdown_links.py`, `check_formatter_available.py`, `check_curl_url_placeholder.py`, `check_stale_command_paths.py`, `detect_conflicts.py`, `detect_private_keys.py`, `autofix_python.py`, `run_e2e_if_master.py`, `check_probe_method.py`, `check_driving_port_boundary.py`, `prevent_shell_scripts.py`
- Consider keeping all hooks for now — they are Python and lightweight. The lean focus is on agent/skill bloat, not hook count. However, if ultra-minimal is required:
  - Remove: `check_curl_url_placeholder.py`, `check_probe_method.py`, `check_driving_port_boundary.py`, `prevent_shell_scripts.py` (covered by lint), `check_stale_command_paths.py` (dev-only), `run_e2e_if_master.py` (CI only), `detect_conflicts.py` (dev only)

### 6.3 Plugin system
`scripts/install/plugins/` — plugin registry for installing various components:
- Edit `plugins/nw/` to keep only:
  - `agents/` subdirectory with only the 16 kept agent definitions
  - `skills/` subdirectory with only the 30 kept skill definitions
  - `commands/` subdirectory with only the 13 kept command files
  - `des_plugin.py` (DES runtime plugin)
  - `templates_plugin.py` (templates)
  - `hooks_plugin.py` (hooks)
  - `base.py`, `__init__.py`
- Remove plugin files for stripped functionality: `skills_plugin.py` becomes slimmer

---

## Phase 7: Runtime (src/des/) Considerations

The DES runtime (`src/des/`) is the deterministic execution engine. **Do NOT trim** — it's essential for wave orchestration and phase enforcement.

However, verify that DES doesn't have hard dependencies on removed agents/skills:
- Review `src/des/domain/` for agent-specific logic
- Update any mappings or registries that reference removed agents
- The `agents/` and `skills/` that DES loads come from the installed plugin registry — by pruning the plugin registry, DES will only load the lean set

**Keep DES intact** — it's the engine, not the bloat.

---

## Phase 8: Tests

`tests/` contains comprehensive 5-layer tests (unit/integration/acceptance/e2e/mutation). For lean branch:

**Option A (conservative, recommended)**: Keep all tests that pass with the lean agent/skill set. Remove tests that reference removed agents or skills.
- Search tests for references to removed agents (e.g., `functional-software-crafter`, `data-engineer`, all `*-reviewer` except the 3 kept)
- Remove or skip those tests
- Expect ~60-70% test reduction naturally

**Option B (aggressive)**: Trim test coverage to only the kept agents/commands/skills. Keep only unit tests for DES runtime unchanged (DES tests are not bloated).

Recommended: **Option A** — let the tests naturally shrink as code is removed. Do not artificially add test gaps.

Ensure remaining tests still pass:
- Run `pipenv run pytest` after pruning
- Fix any broken fixtures or mocks
- Maintain coverage >60% for retained code

---

## Phase 9: CI/CD & Release Configuration

**Lean branch CI** (`.github/workflows/ci.yml`):
- Keep all stages but adjust expectations:
  - Commitlint: keep (conventional commits)
  - Code quality: keep (ruff, mypy apply uniformly)
  - File quality: keep (hooks validation)
  - Security: keep (bandit, detect-secrets)
  - Tests: run only on retained modules (default pytest will naturally skip missing files)
  - Agent sync: verify framework-catalog.yaml matches installed agents

**Release flow**:
- `lean` branch tracks its own version (e.g., `2.x` or `1.x` separate from main `3.x`)
- Release pipeline remains identical but builds/publishes `nwave-lean` or a different package name
- Consider renaming CLI entry point to `nwave-lean` to avoid confusion

**pyproject.toml**:
- Copy current `pyproject.toml` to `pyproject.lean.toml` or branch-specific file
- Adjust `project.name = "nwave-lean"` and `project.version` independent track
- Update `force-include` to match lean asset set
- Remove dev dependencies not needed for lean development (mutation testing optional)

---

## Phase 10: Documentation Pruning

Docs are in `docs/`. Lean version should keep:
- `docs/guides/` — core methodology guides (select only what's needed)
- `docs/reference/` — auto-generated API refs for kept agents/commands only
- `docs/architecture/` — ADRs relevant to DES runtime and wave orchestration

Remove from lean branch:
- `docs/analysis/` (already internal/excluded from public sync)
- Any guides covering removed skills/agents
- Historical or meta docs that are context-specific

Update `README.md` at repo root to reflect lean scope and differences.

---

## Phase 11: Verification & Validation Checklist

After pruning, verify:

- [ ] `framework-catalog.yaml` lists only kept agents (16 total)
- [ ] `nWave/agents/` contains only kept agent markdown files
- [ ] `nWave/skills/` contains only 30 kept skill directories
- [ ] `plugins/nw/skills/` mirrors the lean skill set
- [ ] `plugins/nw/commands/` contains only 13 kept command files
- [ ] All kept command files reference only kept agents
- [ ] `src/des/` unchanged but no hard dependencies broken
- [ ] `tests/` run without collecting removed test modules
- [ ] `ruff check` and `mypy` pass on retained code
- [ ] `build_dist.py` `UTILITY_SCRIPTS` list matches lean set
- [ ] No references to removed agents/skills in any retained file
- [ ] Installation successfully installs the lean package
- [ ] Sample end-to-end flow: `buddy → new → discuss → design → distill → deliver` executes without missing skill errors

---

## Phase 12: Edge Cases & Gotchas

- **Agent-skill coupling**: Some skills are tightly coupled to specific agents (e.g., `nw-buddy` skill is consumed by `nwave-buddy` agent). Ensure kept agents have their corresponding skills present.
- **Skill dependencies**: Some skills reference others (e.g., `nw-tdd-methodology` may reference `nw-bdd-methodology`). Keep dependency chains intact.
- **Reviewer cascade**: Removing most reviewers means `nw-review` dispatcher must not attempt to load missing agents. Update `review` command logic if needed to conditionally dispatch only to existing reviewers.
- **Distribution size**: Even after skill removal, verify wheel size is significantly reduced. The lean target is <10MB installed.
- **Backward compatibility**: Lean branch is a separate distribution; no attempt to maintain compatibility with full nWave.
- **Plugin discovery**: The plugin registry loads all plugins from installed paths. After pruning, orphaned plugin files must not exist; otherwise import errors occur.

---

## Phase 13: Optional "Plugin Packs" (Future Extension)

Define a plugin architecture so users can optionally add back:
- **pbt-pack**: All PBT language skills (Python, TypeScript, Haskell, Rust, etc.)
- **fp-pack**: All functional programming skills (Clojure, Haskell, F#, Scala, etc.)
- **architecture-pack**: Advanced DDD, event sourcing, legacy refactoring
- **ux-pack**: Desktop/web/TUI pattern libraries
- **reviewer-pack**: Full set of agent-specific reviewer criteria
- **infra-pack**: Platform engineering, observability deep-dives

Each pack is a separate `nwave-<pack>` PyPI package that installs additional skill files into `~/.nwave/skills/`. Not part of initial lean implementation but design the plugin system to support optional packs.

---

## Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Removing a skill that others depend on implicitly | Broken agent execution | Perform dependency analysis; test wave flows end-to-end |
| Over-pruning makes methodology unusable for complex systems | Users can't handle real projects | Keep brownfield-specific skills (investigation, bugfix, migration patterns); test with a realistic scenario |
| Review subsystem broken by removing most reviewers | Quality gates fail | Keep 3 reviewers and ensure they cover all kept agent outputs |
| Test suite fails due to missing fixtures | Can't verify quality | Update fixtures to match lean agent set; remove failing reference tests |
| Release pipeline assumptions | Build breaks | Update `build_dist.py`, `patch_pyproject.py`, and CI scripts to operate on lean branch |
| Users confuse lean vs full distributions | Support burden | Rename package to `nwave-lean`; separate docs site; clear README |

---

## Deliverables

1. **`lean` branch** with full history of commits implementing the pruning
2. **`lean/README.md`** explaining scope, target use, and differences
3. **`docs/lean-boundaries.yaml`** authoritative inclusion/exclusion list
4. **Updated `framework-catalog.yaml`** with 16 agents only
5. **Pruned `nWave/` directory** to 30 skills + kept agent definitions
6. **Pruned `plugins/nw/`** matching lean set
7. **Updated build scripts** for lean distribution
8. **CI workflow** passing on lean branch
9. **Optional**: `nwave-lean` PyPI package (build but don't publish unless requested)

---

## Success Criteria

- Repository size < 8MB
- Skills count: 30 ± 2
- Agents count: 16 ± 1
- Installation succeeds and `buddy` command works
- Full wave execution (new → discuss → design → distill → deliver) completes with TDD compliance checks
- All retained tests pass with coverage > 60%
- No references to removed agents/skills in any retained file
- Clear migration path documented for users who need full nWave

---

## Work Estimate (for reference, not execution)

| Phase | Rough effort |
|-------|--------------|
| Foundation & catalog edit | 2h |
| Skill/agent file deletion | 3h |
- Command/template curation | 2h |
- Plugin system update | 2h |
- Tests cleanup | 3h |
- Build & CI updates | 2h |
- Verification & fixes | 3h |
| Documentation | 1h |
**Total**: ~18h of focused pruning work
