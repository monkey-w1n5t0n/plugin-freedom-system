# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

An AI-assisted JUCE plugin development system that enables conversational creation of professional VST3/AU audio plugins through natural dialogue. The system orchestrates complex plugin development through specialized subagents, contract-based specifications, and automated workflows.

**Key Architecture:** This is a meta-system - it builds JUCE audio plugins by orchestrating specialized AI agents through a dispatcher pattern. The system itself is the development environment, not the artifact.

## Core Principles

1. **Contracts are immutable during implementation** - All specs in `plugins/[Name]/.ideas/` are frozen once workflow starts (zero drift)
2. **Dispatcher pattern** - Each stage runs in fresh subagent context via Task tool (no accumulation)
3. **Discovery through play** - Features found via slash command autocomplete and numbered decision menus
4. **Checkpoint protocol** - After every completion: commit, update state, present menu, WAIT (never auto-proceed)
5. **Required Reading injection** - `troubleshooting/patterns/juce8-critical-patterns.md` is mandatory for all implementation subagents

## Essential Commands

### First-Time Setup
```bash
/setup  # Validate and configure dependencies (Xcode, JUCE, CMake, Python, pluginval)
```

### Development Workflow
```bash
/dream              # Brainstorm concept → creative-brief.md, parameter-spec.md, UI mockups
/plan               # Research DSP architecture → architecture.md, plan.md
/implement [Name]   # Build plugin (Stages 2-6) via dispatcher pattern
/continue [Name]    # Resume paused workflow from checkpoint
/improve [Name]     # Modify completed plugin with versioning + regression testing
```

### Quality & Deployment
```bash
/test [Name]           # Run pluginval validation suite
/sync-design [Name]    # Validate UI mockup ↔ creative brief consistency
/install-plugin [Name] # Deploy to ~/Library/Audio/Plug-Ins/
/uninstall [Name]      # Remove binaries, keep source
```

### Troubleshooting & Knowledge
```bash
/research [topic]        # 3-level graduated investigation (Quick/Moderate/Deep)
/doc-fix [context?]      # Document solved problem → dual-indexed knowledge base
/add-critical-pattern    # Promote current fix to Required Reading (juce8-critical-patterns.md)
```

### Lifecycle Management
```bash
/clean                      # Interactive menu (uninstall/reset/destroy)
/reset-to-ideation [Name]   # Remove implementation, keep contracts
/destroy [Name]             # Complete removal with verified backup
/reconcile [Name]           # Reconcile workflow state between planning and implementation
```

## Build System

### Primary Script: `scripts/build-and-install.sh`
7-phase pipeline handling all build operations:

```bash
# Standard build + install
./scripts/build-and-install.sh PluginName

# Build without installing
./scripts/build-and-install.sh PluginName --no-install

# Force CMake reconfiguration (clean build)
./scripts/build-and-install.sh PluginName --reconfigure

# Verbose output for debugging
./scripts/build-and-install.sh PluginName --verbose
```

**Phases:**
1. Pre-flight validation (check paths, files, permissions)
2. Parallel build (VST3 + AU on macOS, VST3 only on Linux)
3. Extract PRODUCT_NAME from CMakeLists.txt
4. Remove old versions from system folders
5. Install new versions
6. Clear DAW caches (macOS: Ableton/Logic, Linux: Bitwig/Ardour/REAPER)
7. Verification (size, permissions, timestamps)

**Logs:** `logs/[PluginName]/build_TIMESTAMP.log`

### Backup Verification
```bash
./scripts/verify-backup.sh backups/[PluginName]_TIMESTAMP.tar.gz
```

## Project Structure

### Contracts (Single Source of Truth)
```
plugins/[PluginName]/.ideas/
├── creative-brief.md           # Vision, sonic goals, UX principles (from /dream)
├── parameter-spec.md           # All parameters, ranges, defaults (from /dream)
├── architecture.md             # DSP design, signal flow (from /plan)
├── plan.md                     # Implementation strategy, complexity score (from /plan)
└── mockups/
    ├── vN-ui.html              # Interactive mockup
    ├── vN-ui-test.html         # Standalone preview
    ├── vN-ui.yaml              # Parameter bindings
    ├── vN-PluginEditor.h       # Generated C++ header
    ├── vN-PluginEditor.cpp     # Generated C++ implementation
    ├── vN-CMakeLists.txt       # WebUI build config
    └── vN-integration-checklist.md
```

**Immutability:** Once workflow starts (Stage 2+), contracts are frozen. Changes require `/reset-to-ideation` or `/improve` (versioned modification).

### Implementation Structure
```
plugins/[PluginName]/
├── Source/
│   ├── PluginProcessor.h       # DSP + state (Stage 3-4)
│   ├── PluginProcessor.cpp
│   ├── PluginEditor.h          # WebView UI (Stage 5)
│   ├── PluginEditor.cpp
│   └── WebUI/
│       ├── index.html          # From mockups/vN-ui.html
│       ├── styles.css
│       └── app.js
├── Presets/                    # Factory presets (Stage 6)
├── CMakeLists.txt              # Build configuration (Stage 2)
├── CHANGELOG.md                # Semantic versioning (Stage 6+)
└── .continue-here.md           # Workflow checkpoint state
```

### Knowledge Base (Dual-Indexed)
```
troubleshooting/
├── build-failures/             # CMake, compilation errors
├── runtime-issues/             # Crashes, exceptions
├── gui-issues/                 # WebView, UI rendering
├── dsp-issues/                 # Audio processing
├── api-usage/                  # JUCE API misuse
├── parameter-issues/           # APVTS, state management
├── validation-problems/        # pluginval failures
└── patterns/
    ├── juce8-critical-patterns.md  # REQUIRED READING for all subagents
    ├── common-solutions.md
    └── HOW-TO-ADD-CRITICAL-PATTERNS.md
```

**Format:** `troubleshooting/[category]/[symptom]-[plugin]-[date].md` with YAML frontmatter for searchability.

## Subagent Dispatcher Pattern

**Critical:** Stages 2-5 MUST delegate to subagents via Task tool. The `plugin-workflow` orchestrator NEVER implements directly.

### Subagent Mapping
- **Stage 2** → `foundation-agent` (project structure, CMake, build verification)
- **Stage 3** → `shell-agent` (APVTS implementation, all parameters)
- **Stage 4** → `dsp-agent` (audio processing, phased for complexity ≥3)
- **Stage 5** → `gui-agent` (WebView integration, parameter bindings, phased for complexity ≥3)
- **Stage 6** → Direct or `validator` (factory presets, pluginval, CHANGELOG)

### Checkpoint Sequence (After Every Subagent Return)
1. Commit changes with git
2. Update `.continue-here.md` (workflow state)
3. Update `PLUGINS.md` (plugin registry)
4. Update `plan.md` if phased implementation
5. Present numbered decision menu (1-5 options)
6. **WAIT for user response** (NEVER auto-proceed)

### Phased Implementation (Complexity ≥3)
Complex plugins split DSP/GUI into phases:
- **Stage 4:** Multiple phases (4.1, 4.2, 4.3+) per `plan.md`
- **Stage 5:** Multiple phases (5.1, 5.2, 5.3+) per `plan.md`

**Checkpoints occur after EACH phase**, not just stage completion.

## State Management

### PLUGINS.md
Master registry with state machine:
- **💡 Ideated** - Creative brief exists, no implementation
- **🚧 Stage N** - In development (locked to plugin-workflow only)
- **✅ Working** - Completed Stage 6, not installed
- **📦 Installed** - Deployed to system folders
- **🐛 Has Issues** - Known problems
- **🗑️ Archived** - Deprecated

**State Rules:**
- If status is 🚧: ONLY `/continue` can resume (plugin-improve blocks)
- If status is ✅ or 📦: Use `/improve` for modifications (plugin-workflow blocks)

### .continue-here.md
Workflow checkpoint state (per-plugin):
```markdown
# Checkpoint: Stage N (or Phase M.P)
**Date:** YYYY-MM-DD
**Status:** 🚧 Stage N
**Next Action:** [Description]

## Context
[What was just completed]

## Next Steps
1. [Immediate next action]
2. [Alternative path]
```

## JUCE 8.x Critical Patterns

**Before ANY code generation in Stages 2-5, consult:** `troubleshooting/patterns/juce8-critical-patterns.md`

### Most Critical Patterns

#### 1. CMakeLists.txt - Header Generation (ALWAYS REQUIRED)
```cmake
target_link_libraries(MyPlugin
    PRIVATE
        juce::juce_audio_processors
)

# CRITICAL: Generate JuceHeader.h (JUCE 8 requirement)
juce_generate_juce_header(MyPlugin)

target_compile_definitions(MyPlugin
    PUBLIC
        JUCE_VST3_CAN_REPLACE_VST2=0
)
```
**Placement:** MUST come after `target_link_libraries()`, BEFORE `target_compile_definitions()`

#### 2. WebView UI - Module Requirements
```cmake
target_link_libraries(MyPlugin
    PRIVATE
        juce::juce_gui_extra  # REQUIRED for WebBrowserComponent
)

target_compile_definitions(MyPlugin
    PUBLIC
        JUCE_WEB_BROWSER=1     # Enable WebView
        JUCE_USE_CURL=0        # Disable CURL
)
```

#### 3. Parameter Binding - Event Format
```javascript
// ✅ CORRECT - valueChangedEvent passes {id, value}
window.JUCE.backend.addEventListener('valueChangedEvent', (event) => {
    const { id, value } = event;  // Destructure event object
    updateKnob(id, value);
});
```

See `juce8-critical-patterns.md` for complete pattern library.

## Common Development Tasks

### Add a new plugin
```bash
/dream              # Create contracts (brief, params, mockups)
/plan               # Design DSP architecture
/implement [Name]   # Build through Stages 2-6
/install-plugin [Name]
```

### Fix a bug in existing plugin
```bash
/improve [Name]     # Describe the fix
# System handles: versioning, regression testing, backup verification, reinstallation
```

### Investigate a complex issue
```bash
/research [topic]   # Level 1: Quick (1-2 min)
                   # Level 2: Moderate (3-5 min, parallel agents)
                   # Level 3: Deep (5-10 min, comprehensive)
```

### Document a solved problem
```bash
/doc-fix [context]  # Creates dual-indexed troubleshooting doc
                   # Optionally promotes to Required Reading
```

### Preview plugin UI standalone
```bash
/show-standalone [Name]  # Opens Standalone app for visual inspection
```

## Skills System

Skills located in `.claude/skills/[name]/`:
- **plugin-workflow** - Orchestrator (Stages 2-6)
- **plugin-planning** - Research & planning (Stages 0-1)
- **plugin-ideation** - Concept brainstorming
- **plugin-improve** - Versioned modifications with regression testing
- **plugin-testing** - Validation suite runner
- **plugin-lifecycle** - Install/uninstall/destroy
- **ui-mockup** - WebView UI design system (2-phase: design → implementation)
- **design-sync** - Mockup ↔ brief validation, drift detection
- **deep-research** - 3-level graduated investigation
- **troubleshooting-docs** - Knowledge base capture
- **system-setup** - Dependency validation and configuration
- **context-resume** - Handoff file parsing for `/continue`
- **workflow-reconciliation** - State consistency between planning and implementation
- **aesthetic-dreaming** - Template creation without plugin implementation
- **ui-template-library** - Aesthetic template management

**Structure:** Each skill has `SKILL.md` (main logic), `references/` (supporting docs), `assets/` (templates/examples).

## Hooks System

Validation gates in `.claude/hooks/`:
- **PostToolUse.sh** - After any tool execution
- **SubagentStop.sh** - After subagent completion
- **UserPromptSubmit.sh** - Before user message processed
- **Stop.sh** - Before session ends
- **PreCompact.sh** - Before context window compaction
- **SessionStart.sh** - At session initialization

**Validators:** Python scripts in `.claude/hooks/validators/`:
- `validate-foundation.py` - Stage 2 verification
- `validate-parameters.py` - Stage 3 verification
- `validate-dsp-components.py` - Stage 4 verification
- `validate-gui-bindings.py` - Stage 5 verification

## WebView UI System

Plugins use HTML/CSS/JS for modern, responsive interfaces:

### Benefits
- Rapid iteration (no rebuild for UI changes)
- Modern aesthetics (web design patterns)
- Interactive mockups (test before implementation)
- Responsive layouts

### Integration Pattern (Stage 5)
1. Load mockup HTML from `WebUI/index.html`
2. Create parameter relays (C++ ↔ JavaScript)
3. Bind controls to APVTS parameters
4. Implement value change listeners
5. Add UI → DSP event handlers
6. Test bidirectional sync

### Common Patterns
- Rotary knobs with relative drag
- Toggle switches for discrete parameters
- VU meters with ballistic motion
- Real-time parameter value displays
- Preset selection dropdowns

## Testing & Validation

### Automated Testing (Stage 6)
```bash
/test [PluginName]
```
**Runs:**
1. Build verification (VST3 + AU compile successfully)
2. Pluginval suite (strictness level 10, if installed)
3. Factory preset generation (5-7 presets)
4. CHANGELOG.md generation (Keep a Changelog format)
5. Manual testing checklist presentation

### Regression Testing (plugin-improve)
Before any modification:
1. Run current tests as baseline
2. Apply changes
3. Re-run tests
4. Compare results
5. Rollback if regressions detected

## Versioning

**Semantic Versioning (SemVer):**
- **MAJOR.MINOR.PATCH** (e.g., 1.2.3)
- **MAJOR:** Breaking changes (parameter removal, DSP architecture overhaul)
- **MINOR:** New features (parameter addition)
- **PATCH:** Bug fixes (no parameter changes)

**Managed by:** `plugin-improve` skill
**Tracked in:** `CHANGELOG.md` (Keep a Changelog format)

## Installation Locations

**macOS:**
- VST3: `~/Library/Audio/Plug-Ins/VST3/[PluginName].vst3`
- AU: `~/Library/Audio/Plug-Ins/Components/[PluginName].component`
- Standalone: `plugins/[PluginName]/build/[PluginName]_artefacts/Release/Standalone/[PluginName].app`

**Linux:**
- VST3: `~/.vst3/[PluginName].vst3`
- Standalone: `plugins/[PluginName]/build/[PluginName]_artefacts/Release/Standalone/[PluginName]`

**Note:** AU (Audio Unit) format is macOS-exclusive. Linux builds include VST3 and Standalone only.

## System Requirements

**Platforms:**
- macOS 13+ (Sonoma recommended)
- Linux (Ubuntu 22.04+, Debian-based distros)

**Dependencies:**

**macOS:**
- Xcode Command Line Tools
- JUCE 8.0.0+
- CMake 3.15+
- Python 3.8+
- pluginval (optional)
- Git

**Linux:**
- build-essential (GCC/G++)
- JUCE 8.0.0+
- CMake 3.15+
- Python 3.8+
- ninja-build
- pluginval (optional)
- Git
- JUCE system libraries: webkit2gtk-4.0, libasound2-dev, libfreetype6-dev, libx11-dev, libxrandr-dev, libgl1-mesa-dev, libjack-jackd2-dev

**Validated/Installed via:** `/setup` command

## Feedback Loop Architecture

```
Build → Test → Find Issue → Research → Improve → Document → Validate → Deploy
    ↑                                                                      ↓
    └──────────────────────────────────────────────────────────────────────┘
```

Every problem becomes institutional knowledge:
1. **deep-research** finds solutions (3-level protocol)
2. **plugin-improve** applies changes (regression testing)
3. **troubleshooting-docs** captures knowledge (dual-indexed)
4. **Required Reading** prevents repeat mistakes (auto-injected)

## Common Pitfalls

1. **Never auto-proceed after checkpoints** - Always present decision menu and WAIT
2. **Never implement in orchestrator** - Stages 2-5 MUST use Task tool for subagents
3. **Never modify contracts during workflow** - They're frozen once Stage 2 starts
4. **Always check juce8-critical-patterns.md** - Before ANY code generation
5. **Never skip checkpoint sequence** - All 6 steps, in order, every time
6. **Always use numbered decision menus** - NOT AskUserQuestion tool

## Decision Menu Format

```markdown
✓ [Completion statement]

What's next?

1. [Primary action] (recommended)
2. [Secondary action]
3. [Discovery option] ← User discovers [feature]
4. [Alternative path]
5. Other

Choose (1-5): _
```

**Enforcement:** Use inline numbered lists, NOT AskUserQuestion tool.

## Git Workflow

**Commit Strategy:**
- Auto-commit after every checkpoint (via orchestrator)
- Semantic commit messages: `type(scope): description`
- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

**Example:**
```bash
git commit -m "feat(GainKnob): add pan parameter (v1.1.0)"
git commit -m "fix(TapeAge): resolve WebView parameter initialization (v1.0.2)"
```

## Complexity Scoring (plan.md)

**0-10 scale** determines implementation strategy:
- **0-2:** Simple (single-pass, all stages sequential)
- **3-5:** Moderate (phased DSP/GUI, 2-3 phases each)
- **6-10:** Complex (phased DSP/GUI, 3+ phases each)

**Affects:**
- Number of DSP phases (Stage 4)
- Number of GUI phases (Stage 5)
- Checkpoint frequency (after each phase vs. each stage)

## Special Commands

### /pfs
Load Plugin Freedom System architecture context for meta-level analysis or system modifications.

### /show-standalone [PluginName]
Open plugin in Standalone mode for UI inspection without DAW.

### /.archive:troubleshoot-juce
**DEPRECATED** - Use `/research` instead.

## Skill vs. Command Distinction

**Commands** (`.claude/commands/*.md`):
- Expand to prompts
- User-facing entry points
- Invoke skills or provide instructions

**Skills** (`.claude/skills/*/SKILL.md`):
- Executable logic
- Autonomous workflows
- Invoked via Skill tool or by commands

**Example Flow:**
```
User types: /implement GainKnob
→ Command expands to prompt
→ Claude invokes plugin-workflow skill
→ Skill invokes foundation-agent, shell-agent, dsp-agent, gui-agent via Task tool
→ Orchestrator handles checkpoints, presents menus
```

## When to Use Which Tool

**Task (subagent delegation):**
- Stages 2-5 implementation (REQUIRED)
- Complex research (deep-research skill)
- Multi-step autonomous workflows

**Bash:**
- Git operations
- Build system execution
- Cache clearing
- File operations not covered by specialized tools

**Read/Write/Edit:**
- Contract files (`.ideas/`)
- State files (PLUGINS.md, .continue-here.md)
- Documentation (CHANGELOG.md, troubleshooting docs)

**Skill:**
- Executing named skills from user commands
- NOT for built-in CLI commands

## Architecture Philosophy

This system treats plugin development as **creative conversation**, not coding:
- **User:** Describes sound, behavior, appearance
- **System:** Handles technical complexity (DSP, parameters, UI, build, validation)
- **Focus:** Musical goals, not implementation details

**Contracts ensure** the vision is preserved through every stage. **Checkpoints ensure** the user stays in control. **Subagents ensure** specialized expertise without context bloat.
