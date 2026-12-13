# Vallenta Studio Feature Matrix

Overview of features available at each subscription tier.

## Subscription Tiers

| Tier | Who | Description |
|------|-----|-------------|
| **Not Registered** | Extension installed, no account | Project management, full build support, syntax and structural highlighting, project search |
| **Free** | Registered account, no active subscription | Adds the language server: code completion, hover, navigation, Find All References, code generation and diagnostics |
| **Pro** | Active subscription (Trial, Pro, or Beta) | Adds debugging, symbol rename, unused-unit detection and quick fixes, the Linux and Android platforms and the MCP server |

## Feature Comparison

### Project Management

| Feature | Not Registered | Free | Pro |
|---------|:--------------:|:----:|:---:|
| Add / remove projects | yes | yes | yes |
| Set active project | yes | yes | yes |
| Project groups (.groupproj) | yes | yes | yes |
| New project group, moving and copying projects between groups | yes | yes | yes |
| Add a platform to a project | yes | yes | yes |
| Project Explorer sidebar | yes | yes | yes |
| Project display names | yes | yes | yes |
| Source Files view | yes | yes | yes |
| DFM/FMX form indicator in Source Files | yes | yes | yes |
| Recent projects | yes | yes | yes |
| Reorder projects and project groups | yes | yes | yes |
| Add existing file / remove from project | yes | yes | yes |
| Add a project from its `.dpr` / `.dpk` | yes | yes | yes |
| Open the current file in the Delphi IDE | yes | yes | yes |
| New Delphi project | - | yes | yes |

### Build System

| Feature | Not Registered | Free | Pro |
|---------|:--------------:|:----:|:---:|
| Build / Clean / Rebuild | yes | yes | yes |
| Build Toolbar (config & platform) | yes | yes | yes |
| Build, rebuild or clean a single project from its context menu | yes | yes | yes |
| Build Output panel (Errors, Warnings, Hints tabs) | yes | yes | yes |
| Jump to the first error | yes | yes | yes |
| Save modified files before a build | yes | yes | yes |
| Build task integration | yes | yes | yes |
| Run without debugging (Ctrl+F5) | yes | yes | yes |
| Group builds (build, rebuild and clean all projects of a group) | - | - | yes |
| EurekaLog post-processing | - | - | yes |
| Linux64 build (links against a distribution sysroot) | - | - | yes |
| Android64 build and APK (build tools downloaded by Vallenta Studio) | - | - | yes |

### Editor & Highlighting

| Feature | Not Registered | Free | Pro |
|---------|:--------------:|:----:|:---:|
| Syntax highlighting | yes | yes | yes |
| Structural highlighting (nesting-level colors, matching keywords, flow-control) | yes | yes | yes |
| `{$REGION}` folding and minimap region captions | yes | yes | yes |
| Semantic highlighting (colors identifiers by meaning) | - | yes | yes |
| Same-identifier occurrence highlighting | - | yes | yes |
| Inactive region decoration (grayed-out ifdef regions) | - | yes | yes |
| Hover information (signature, visibility, declaring unit, overloads) | - | yes | yes |
| Document Symbols (Outline & breadcrumbs) | - | yes | yes |
| Code folding by syntax (routines, types, blocks, comments, `{$IFDEF}` branches) | - | yes | yes |
| Block completion (closing `end` on Enter) | - | yes | yes |
| `var` / `out` argument hints and colors | - | yes | yes |
| Inlay hints: parameter names and inferred types of inline variables | - | - | yes |
| Folded region captions (framed or badge caption on a folded `{$REGION}`) | - | - | yes |
| `{$REGION}` blocks as groups in the outline | - | - | yes |
| Highlight color editor (custom semantic & structural colors) | - | - | yes |

### Code Completion & Documentation

| Feature | Not Registered | Free | Pro |
|---------|:--------------:|:----:|:---:|
| Code completion (identifiers, members, keywords, context-aware) | - | yes | yes |
| Completion for Delphi's intrinsic routines | - | yes | yes |
| Completion details pane (signature, visibility, overloads, documentation) | - | yes | yes |
| Parameter hints with overload selection | - | yes | yes |
| XML documentation (`///`) in hover, completion and parameter hints | - | yes | yes |

### Navigation & Search

| Feature | Not Registered | Free | Pro |
|---------|:--------------:|:----:|:---:|
| Toggle Form / Source (F12) | yes | yes | yes |
| Go to Interface Section / Go to Implementation Section | yes | yes | yes |
| Find Project (recent projects and the project files of the workspace, Ctrl+F11) | yes | yes | yes |
| Find File in Active Project (Ctrl+Alt+F11) | yes | yes | yes |
| Find in Active Project, a text search over its units and search path (Ctrl+Shift+Alt+F) | yes | yes | yes |
| Go to Definition, with a configurable interface / implementation target | - | yes | yes |
| Overload resolution (hover & Go-to-Definition) | - | yes | yes |
| Find Symbol (workspace picker, Ctrl+T) | - | yes | yes |
| Find All References (Shift+F12, includes DFM/FMX) | - | yes | yes |
| Find All References of the base declaration (Ctrl+Shift+F12) | - | yes | yes |
| Find unit references (`uses` clauses, unit header, `.dpr`/`.dpk`) | - | yes | yes |
| Find All Implementations (Ctrl+F12) | - | yes | yes |
| Go to Declaration (Shift+Ctrl+Up) | - | - | yes |
| Go to Implementation (Shift+Ctrl+Down) | - | - | yes |

### Code Generation & Refactoring

| Feature | Not Registered | Free | Pro |
|---------|:--------------:|:----:|:---:|
| Insert GUID (Ctrl+Shift+G) | yes | yes | yes |
| Class completion: method bodies, property fields and accessors (Ctrl+Shift+C) | - | yes | yes |
| Apply Signature between declaration and implementation (Ctrl+Shift+Alt+C) | - | yes | yes |
| Declare Variable, Declare Inline Variable, Declare Field, Declare Method | - | yes | yes |
| Toggle Inline Variable (Ctrl+Shift+Alt+V) | - | yes | yes |
| Rename Unit (file, header, every `uses` reference, `.dproj`) | - | yes | yes |
| Rename Symbol (project-wide rename, F2, includes DFM/FMX) | - | - | yes |

### Diagnostics & Quick Fixes

| Feature | Not Registered | Free | Pro |
|---------|:--------------:|:----:|:---:|
| Semantic validation (unknown types, members and identifiers) | - | yes | yes |
| Unused variables, constants & parameters hint | - | yes | yes |
| Signature mismatch hint | - | yes | yes |
| Unused units hint, with an editable ignore list | - | - | yes |
| Quick fixes (add a missing unit, declare an unknown identifier, remove an unused unit) | - | - | yes |

### Debugging

| Feature | Not Registered | Free | Pro |
|---------|:--------------:|:----:|:---:|
| Debug launch with the Microsoft C++ debugger (cppvsdbg) | - | - | yes |
| Vallenta debugger (no PDB; breakpoints and locals in runtime packages and DLLs) | - | - | yes |
| Attach to a running process | - | - | yes |
| Symbol conversion (TDS to PDB), on demand or after every build | - | - | yes |
| Natvis type visualizers | - | - | yes |
| Delphi-syntax expressions in Watch, hover, the Debug Console and breakpoint conditions | - | - | yes |
| Watch / hover evaluation (call methods, read properties incl. inherited, inspect interfaces, helper members) | - | - | yes |
| Variables view in Delphi form, with `[Fields]` and `[Properties]` nodes | - | - | yes |
| Interface variables resolved to the implementing class | - | - | yes |
| Locals in optimization-compiled builds | - | - | yes |
| String list viewer, value as date/time, Copy Address, Copy Variable as Tree | - | - | yes |
| Memory view (hex and text, data inspector, pointer navigation, search, editing) | - | - | yes |
| Breakpoint persistence (per project or per project group) | - | - | yes |
| Delphi exception handling (break on raise, unwind Delphi stack) | - | - | yes |
| Delphi Exception Filters (skip exception types by name/pattern) | - | - | yes |
| Per-configuration debugger environment variables | - | - | yes |

Debugging of Win32 and Win64 programs with the Microsoft C++ debugger requires Visual Studio Code. See *Editors Based on VS Code* in the README.

### Linux Platform

| Feature | Not Registered | Free | Pro |
|---------|:--------------:|:----:|:---:|
| Linux64 remote debugging (breakpoints, stepping, call stack, locals, Watch, memory view, attach to a running program) | - | - | yes |
| Linux Targets panel (pair a machine with VallentaAgent) | - | - | yes |
| Linux Distributions panel (prepare a sysroot, or import one from a target) | - | - | yes |
| Debug engine download | - | - | yes |
| Per-configuration deployment settings, and deploying files without starting the program | - | - | yes |

### Android Platform

| Feature | Not Registered | Free | Pro |
|---------|:--------------:|:----:|:---:|
| Build tools download (JDK, adb, Android platform, NDK, debug server) with update check, without Android Studio | - | - | yes |
| Android Devices panel (virtual devices with a downloaded emulator, connected devices) | - | - | yes |
| Run on a phone or a virtual device, with the log of the app | - | - | yes |
| Android64 debugging on a device with an ARM64 processor (breakpoints, stepping, call stack, locals, Watch, attach to a running app) | - | - | yes |
| Per-configuration deployment settings (packaged files, Java libraries, import from the Delphi Deployment Manager) | - | - | yes |
| App bundles for Google Play (upload key, store readiness checks, version code) | - | - | yes |
| Install an app bundle on a device for testing | - | - | yes |

### Form Designer

| Feature | Not Registered | Free | Pro |
|---------|:--------------:|:----:|:---:|
| Visual `.dfm` editing (component palette, object inspector, event handlers) | - | yes¹ | yes |
| Third-party component packages from the Delphi installation | - | yes¹ | yes |

¹ Free while the public beta runs; a Pro feature once the beta ends.

### MCP Server for AI Agents

| Feature | Not Registered | Free | Pro |
|---------|:--------------:|:----:|:---:|
| Code intelligence, project and build tools (19) | - | - | yes |
| Debugging tools (23) | - | - | yes |
| VS Code auto-discovery and one-click Claude Code registration | - | - | yes |

### File Operations

| Feature | Not Registered | Free | Pro |
|---------|:--------------:|:----:|:---:|
| Encoding detection & warnings | yes | yes | yes |
| Windows ANSI code page for Pascal files that are not UTF-8 | yes | yes | yes |
| Convert to UTF-8 with BOM | - | yes | yes |
| New file creation (unit, VCL form, FMX form) | - | yes | yes |

### Project Configuration

| Feature | Not Registered | Free | Pro |
|---------|:--------------:|:----:|:---:|
| Settings UI | yes | yes | yes |
| Auto-detect Delphi installation (Delphi 2007, Delphi 10 to 13) | yes | yes | yes |
| Delphi installation per workspace | yes | yes | yes |
| Keyboard Mappings editor (with the Delphi keymap) | yes | yes | yes |
| Project Options editor (build settings, hints and warnings, unit aliases) | - | - | yes |
| Option set (`.optset`) editor | - | - | yes |
| Custom Delphi settings (own library and search paths) | - | - | yes |

### Session & Workflow

| Feature | Not Registered | Free | Pro |
|---------|:--------------:|:----:|:---:|
| Remember open tabs (per project, per group, or off) | - | yes | yes |
| LSP server control (start / stop / restart) | - | yes | yes |
| LSP auto-start | - | yes | yes |
| LSP Debug panel | - | yes | yes |

## Summary

- **Not Registered** - Syntax and structural highlighting, project management, project search, and full build support. Sufficient to evaluate the extension on real projects.
- **Free** - A free account adds the language server: code completion with parameter hints and `///` documentation, hover, Outline, semantic highlighting, code folding, inactive region visualization, Find Symbol, Find All References and Find All Implementations, class completion, Apply Signature and the declare refactorings, Rename Unit, semantic validation with unused-variable and signature-mismatch hints, file creation, encoding conversion, and session persistence.
- **Pro** - A subscription adds debugging on Windows, Linux64 and Android64 with Delphi-syntax expressions and the memory view, the Vallenta debugger, attach to a running process, project-wide symbol rename, unused-unit detection and quick fixes, Go to Declaration and Go to Implementation, inlay hints for parameter names and inferred types, the highlight color editor, the project options and option-set editors, custom Delphi settings, EurekaLog post-processing, group builds, Android app bundles for Google Play, and the MCP server for AI agents.
