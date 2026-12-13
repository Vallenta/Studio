# Vallenta Studio

[![Latest release](https://badgen.net/github/release/Vallenta/Studio/stable)](https://github.com/Vallenta/Studio/releases/latest)

**[Features](#features) · [Roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md) · [Report an issue](../../issues/new/choose)**

A Visual Studio Code extension that provides comprehensive Delphi development support, enabling you to edit, build, and debug Delphi projects directly within VS Code.

> **Vallenta Designer is now available** — the visual form designer for VCL `.dfm` files, published as source under the MIT license at **[github.com/Vallenta/Designer](https://github.com/Vallenta/Designer)**. It is a separate Delphi application, built with each Delphi version it is used with; the path to the built `VallentaDesigner.exe` is entered per version under **Form Designer** in the Vallenta Studio settings. Free during the beta — no Pro subscription required.

## Features

The extension is available in two tiers. See the [full feature matrix](docs/feature-matrix.md) for a tier-by-tier comparison.

### Free (with registered account)

- **Project Explorer** - Manage multiple Delphi projects (.dproj) and packages (.dpk) in a dedicated sidebar with recent project support
- **Build System** - Build, clean, and rebuild projects using MSBuild with configuration/platform selection and build toolbar. Compiler errors, warnings, and hints are parsed into the Problems panel
- **Syntax Highlighting** - Full Object Pascal TextMate grammar including keywords, types, comments, strings, and compiler directives
- **Code Intelligence (LSP)** - Go to Definition, hover information, code completion, and document symbols/outline powered by a built-in Language Server
- **Find Symbol** - Workspace symbol picker (`Ctrl+T` or editor right-click "Find Symbol…") for classes, records, interfaces, methods, properties, and unit-level symbols
- **Find All References** - Semantic, scope-aware reference search (`Shift+F12`) across the project, including matches inside `.dfm`/`.fmx` form files
- **Toggle Form / Source** - Press `F12` (or use the CodeLens at the top of the file) to swap between a `.pas` unit and its sibling `.dfm`/`.fmx` form. The Source Files view shows an inline `[DFM]`/`[FMX]` tag for units with a form
- **Semantic Highlighting** - Resolver-driven coloring that distinguishes identifiers by meaning — types, classes, interfaces, methods, properties, fields, parameters, and enum members — plus same-identifier occurrence highlighting
- **Structural Highlighting** - Block keywords (begin/end, if, for, case, try…) colored by nesting level; the whole construct highlights when your cursor is on one of its keywords, and control-flow keywords (exit, break, continue, raise) are emphasized
- **Preprocessor Support** - Full `{$IFDEF}`, `{$DEFINE}`, `{$INCLUDE}` evaluation with inactive region visualization (grayed-out code)
- **File Encoding** - Detects ANSI-encoded Pascal files and offers one-click conversion to UTF-8 with BOM
- **Session Persistence** - Saves and restores open tabs when switching between projects

### Pro (with paid subscription)

All Free features, plus:

- **Source-Level Debugging** - Full source-level debugging with breakpoints, stepping, variable inspection, and call stacks. Press `F5` to start — no configuration needed.
- **Watch & Hover Evaluation** - Call methods on your objects, read properties (including inherited ones), drill into interface and class references, and see sets, enums and Booleans in Delphi form — right from the Watch panel and on hover; a `[Properties]` node lists an object's getter-backed properties
- **Delphi Exception Handling** - Debugger breaks on raised Delphi exceptions and unwinds the Delphi exception stack, showing the full call path back to the `raise` site merged with the native frames, and a **Delphi Exception Filters** view lets you skip chosen exception types by name or pattern
- **Natvis Type Visualization** - Version-specific natvis files for displaying Delphi types (strings, arrays, variants, objects) in the debugger
- **Go to Declaration / Implementation** - Jump between interface declarations and implementation bodies (`Shift+Ctrl+Up` / `Shift+Ctrl+Down`)
- **Semantic Validation** - Compiler-style diagnostics that detect undefined types, methods, and variables with configurable severity
- **Rename Symbol** - Rename a symbol with `F2` and every use updates across the project in one step — declaration, implementation, and all references, including inside `.dfm`/`.fmx` forms. Unsafe or conflicting renames are refused with a clear explanation
- **Highlight Color Editor** - Recolor semantic and structural highlighting with visual color-picker dialogs and a live preview, instead of hand-editing JSON
- **Breakpoint Persistence** - Breakpoints are saved and restored per project
- **Project Options Editor** - Edit project configuration directly within VS Code, including per-configuration build settings, per-configuration/platform debugger environment variables, and a visual editor for referenced option sets (`.optset`)
- **Copy Variable as Tree** - Right-click in the debugger **Variables** or **Watch** view to copy the expanded variable hierarchy to the clipboard (up to 2 levels deep, 2000 nodes)
- **Group Builds** - Build all projects in a project group at once
- **Linux Remote Debugging** - Build `Linux64` on Windows, deploy to a Linux machine and debug it there with breakpoints, stepping and watch evaluation. Machines are paired once and referenced by name; per build configuration you choose the target, the working directory and the files deployed alongside the program
- **Android Development** - Build `Android64` on Windows with build tools downloaded by Vallenta Studio, without Android Studio, install and run the app on a phone or a virtual device, and debug it on a device with an ARM64 processor. App bundles for Google Play are built, signed with the upload key and checked against the requirements of Google Play

## Requirements

- **Delphi** - A valid Delphi installation (Delphi 10.x, 11.x, 12.x or 13.x)
- **C/C++ Extension** - Required for debugging ([ms-vscode.cpptools](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)). VS Code installs this automatically when you install the Vallenta Studio extension.

## Installation

1. Install the extension from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=VallentaStudio.vallenta-studio)
2. Open a folder in VS Code to use as your workspace (see [Workspace Setup](#workspace-setup) below)
3. The extension auto-detects your Delphi installation and configures paths automatically

## Getting Started

### Workspace Setup

The extension requires an open **workspace folder** in VS Code. It stores project references and settings in a `.vallenta` folder inside your workspace root.

The workspace folder does **not** have to be the actual Delphi project folder. The recommended practice is to open a **parent directory** that covers multiple Delphi project folders. For example:

```
C:\MyWork\                    <-- open this folder as your VS Code workspace
+-- .vallenta\                <-- extension stores project list and settings here
+-- ProjectA\
¦   +-- ProjectA.dproj
¦   +-- ...
+-- ProjectB\
¦   +-- ProjectB.dproj
¦   +-- ...
+-- SharedLibrary\
    +-- ...
```

This way you can manage multiple Delphi projects within a single workspace.

### Delphi Detection

On first startup, it scans the Windows Registry for installed Delphi versions and selects the latest one. To switch to a different Delphi version, open the settings dialog (top right on the Project Explorer) and select the Delphi version from the dropdown list.

#### Information regarding Delphi 2005 - XE8

Vallenta Studio detects Delphi installations from Delphi 2005 onwards. However, only versions 10 - 13 Florence have been officially tested. If you use Delphi 2005 - XE8, the extension may work. Please report any issues you encounter so we can improve support.

### Adding Projects

1. Open the **Vallenta Studio** view in the Activity Bar (sidebar)
2. Click **Add Project** to browse and select a `.dproj` or `.dpk` file
3. Or use **Add Project Group** to load all projects from a `.groupproj` file

### Building

1. Set the active project by clicking on it in the Project Explorer
2. Select the build configuration (Debug/Release) and target platform (Win32/Win64) in the Build toolbar
3. Click the **Build** button in the Build toolbar — one click, no VS Code `tasks.json` configuration required
4. Build output streams in real-time to the Build Output panel; errors and warnings appear in the Problems panel

### Debugging (Pro)

1. Build the active project with **Debug** configuration to include debug information
2. Press `F5` (or click **Debug** in the Build toolbar) to start debugging

That's it — no `launch.json` or `tasks.json` needed. The extension automatically:
- Generates the debug symbols required by the debugger
- Generates version-specific natvis visualizers for Delphi types
- Launches the debugger with the correct paths and settings

Use `Ctrl+F5` to run without debugging.

**Debugging capabilities:**
- Source-level breakpoints
- Step over / into / out
- Local variable and parameter inspection
- Call stacks with function names and line numbers
- Natvis type visualization for Delphi strings, arrays, variants, and objects
- Copy expanded variable trees to the clipboard via right-click in Variables / Watch
- **Delphi exception handling** — the debugger automatically breaks on raised Delphi exceptions (identified by the `0x0EEDFADE` exception code), reads the exception class name and message, and unwinds the Delphi exception stack so the call stack shows the full path back to the `raise` site merged with the native C++ frames. Enabled by default via the *All Delphi Exceptions* breakpoint filter in the **Breakpoints** view; toggle *All Exceptions* there to also break on non-Delphi (SEH) exceptions

### Linux Development (Pro)

A project with the `Linux64` platform is compiled on Windows by Delphi's Linux compiler, then
deployed to and debugged on a Linux machine. Three things are set up once; after that `F5`
behaves as it does on Windows.

**1. Run the agent on the Linux machine.** Remote debugging is driven by **VallentaAgent**, one
static binary that needs no root and installs nothing outside the user's home directory:

```
curl -fsSL https://github.com/Vallenta/VallentaAgent/releases/latest/download/install.sh | sh
```

*Vallenta Studio: Copy Linux Agent Install Command* puts that line on the clipboard. The agent
prints a pairing token when it starts. `lldb-server` is not bundled — the distribution supplies
it, and the agent names the package to install for the distribution it detects.

**2. Register the machine.** *Vallenta Studio: Add Linux Target* takes the host, port and printed
token and pairs once. Registered machines are listed in the **Linux Targets** panel with what each
one reported: agent version, `lldb-server` version, distribution and glibc. Targets belong to the
workspace and are referenced by name, so no host names or ports are written into project files.

**3. Provide a sysroot.** A `Linux64` link needs the target distribution's libraries. The **Linux
Distributions** panel downloads and prepares them per distribution, and the target's distribution
decides which one a build links against; a target without one stops the build before the compiler
starts. The build links against that sysroot alone — a Linux SDK registered in the IDE takes no part
in it. A library the project links against that the catalogue does not carry is named under
**Additional packages** on the distribution, as its runtime package and its `-dev` package
(`libxml2 libxml2-dev` on Ubuntu 24.04, `libxml2-16 libxml2-dev` on 26.04), and is downloaded with
the next *Prepare*. A name the release does not carry is reported with the names it does have.

The debug engine is fetched on demand: the extension matches `lldb-dap` to the `lldb-server`
version the target reports, so both ends speak the same protocol.

The program starts with the environment of the agent process, so a variable exported in the shell
the agent was started from reaches it; `env` in the launch configuration adds to that and overrides
variables of the same name.

Each session writes its startup to the **Vallenta Linux Debug** output channel, which opens with it:
debug metadata, source locations, the agent connection and session, deploy and launch, and the
transfer check — each with the time it took, and a total. `vallenta.studio.linux.trace` adds the
DAP and agent traffic to the same channel.

#### Deployment Options

Open **Deployment Options** from a project's context menu in the Projects view. The editor is
scoped by build configuration: pick a configuration on the left, and the settings on the right
apply to it. *All configurations* holds the values every configuration inherits, and a
configuration that sets nothing of its own shows the inherited value greyed out.

Per configuration you set:

- **Linux target** — the machine to deploy to. It also supplies the sysroot the `Linux64` build
  links against, so changing it changes what the project compiles against. The indicator beside
  it shows whether the target answered; the check runs when you open the editor, switch
  configuration or pick a target.
- **Working directory** — where the program is placed and run, relative to the agent's scratch
  root. Left empty, the program runs in the scratch root itself.
- **Deployed files** — files copied to the target before the program starts. Add single files, a
  folder, or a pattern such as `data/**`; a folder or pattern keeps its structure relative to the
  project directory. Per entry you can set a subfolder, a different remote name, whether an
  existing file is overwritten, and whether the file is made executable.

The **Live Target View** at the bottom shows the resulting layout on the target, including the
program itself, which the debugger uploads without an entry. A file that cannot be deployed — a
path matching nothing, or one outside the project directory — is reported there and stops the
session before the target is contacted.

**Deploy Files** in the Debug button's menu sends the same files without starting the program:
the configuration's deployment entries plus the built executable. The Debug menu follows the
selected platform — on `Linux64` it offers this instead of *Attach to Process…*, and
*Convert Debug Symbols* becomes *Regenerate Debug Metadata*, which rebuilds the type information
the Linux debugger reads from the executable. A debug session rebuilds that information by
itself whenever the program is newer, so this is for repeating a generation that failed.

Projects that already carry Delphi's own deployment entries can take them over with **Import from
Delphi**. The import is one-time and additive, covers the `Linux64` entries only, and reports
anything it skipped.

#### Debugging on Linux

`F5` builds the project if needed, deploys it, and starts the session. Breakpoints, stepping,
call stacks and variable inspection work as they do on Windows, including Delphi strings, dynamic
arrays, sets, records, classes and interfaces. Delphi exceptions break at the raise site with the
class name and message. Program output goes to an integrated terminal, so a program that reads
from standard input can be driven from it.

Source files stay on Windows — nothing but the program and the files you list is copied to the
target.

### Android Development (Pro)

A project with the `Android64` platform is compiled on Windows by Delphi's Android compiler,
packaged as an APK, and installed, run and debugged on an Android device. Android64 projects are
supported with Delphi 13. Neither Android Studio nor an Android SDK registered in the Delphi IDE
is needed.

**1. Download the build tools.** The **Android platform** tile of the settings page lists the tools
of an Android64 build: the JDK, `adb`, the Android platform, the NDK and the debug server.
*Download selected* downloads the checked tools to `%LOCALAPPDATA%\Vallenta\android`. The licence
agreement of the tools distributed by Google opens in the editor first, and *Accept and Download*
starts the download. *Check for Updates* offers newer versions, and *Use my own…* selects the folder
of a tool installed on the PC in place of the download.

**2. Add the platform.** *Add Platform* in the context menu of a project in the Projects view adds
`Android64` with the project settings of a new Android64 project of Delphi 13.

**3. Select a device.** The device line of the build panel names the device of the project, and its
menu lists the connected devices and the virtual devices. A phone or tablet is connected by USB,
with USB debugging turned on in its developer options. The **Android Devices** panel creates virtual
devices with an emulator and a system image downloaded by Vallenta Studio, starts and stops them, and
also starts the virtual devices of an installed Android Studio. A run starts a stopped virtual
device.

**Run** in the build panel (`Ctrl+F5`) builds the project, packages the APK, installs it on the
selected device and starts the app. The log of the app appears in the **Vallenta Studio Android**
output channel; *Vallenta Studio: Stop Android Log* stops it. When the app on the device is signed
with another key, a dialog offers *Uninstall and Install*, which removes the app with its data from
the device and installs the new one. *Build APK* in the menu of the **Debug** button builds the APK
without installing it.

#### Deployment Options on Android64

*Deployment Options* in the context menu of a project shows a form of its own for `Android64`, per
build configuration as for `Linux64`:

- **Files added to the package** - files packaged into the app in addition to the files derived from
  the project options, each with its folder in the package, such as a database in the assets folder.
  The derived files, such as the library of the app and its icons, are listed read-only below.
- **Java libraries** - the Java libraries of the Delphi installation, each enabled or disabled for the
  project, and the `.jar` and `.aar` files added with *Add Library…*. The lists apply to all
  configurations.
- **Google Play** - the build type of each configuration, the upload key and the store readiness, see
  [App Bundles for Google Play](#app-bundles-for-google-play).

When a project becomes the active project, its `Android64` entries of the Delphi Deployment Manager
are imported into this form, and a notification offers *Open Deployment Options*.

#### Debugging on Android

`F5` builds the project, installs the app on the selected device, starts it and attaches the
debugger. Breakpoints, stepping, the call stack, the Variables and Watch views and the hover work as
on `Linux64`, with Delphi expressions. Debugging needs a device with an ARM64 processor, such as a
phone connected by USB: an emulator on a Windows PC runs the ARM64 code of the app through a
translation, which the debugger cannot read.

*Attach to Process* in the menu of the **Debug** button attaches the debugger to the app of the
project while it runs on the selected device, such as an app started with **Run**.

The system libraries read from a device during a debug session are stored in the device symbol
cache, shown on the **Android platform** tile; *Clear* there empties it.

#### App Bundles for Google Play

Google Play accepts an app as an Android App Bundle (`.aab`). The **Google Play** card of the
Android64 deployment options sets the build type of each configuration: *Development* builds an
APK, *Application Store* an app bundle. For a configuration with the build type *Application Store*:

- *Build App Bundle* in the menu of the **Debug** button builds the `.aab` file and signs it with the
  upload key of the project. The bundle is uploaded by hand in the Google Play Console.
- The **Google Play** card selects or creates the upload keystore and shows its certificate with the
  SHA-256 and SHA-1 fingerprints. The keystore passwords are asked for once and stored in the secret
  storage of VS Code on this PC, never in the project.
- The *Store readiness* rows of the card show the result of each requirement of Google Play for the
  configuration, such as the target API level and a version code higher than that of the bundles
  built on this PC. *Set API Level* and *Set Version Code* write the value accepted by Google Play,
  and *Increase the version code after each app bundle* raises the version code by 1 after each
  bundle.
- **Run** builds the bundle and installs the app from it on the selected device, signed with the
  debug key, then starts the app. *Install on Device* in the message of *Build App Bundle*, or
  *Vallenta Studio: Install Android App Bundle on Device*, installs the last bundle without a build.
- Start Debugging and *Attach to Process* are refused, and the message offers the configurations with
  the build type *Development*.

### Code Intelligence

The built-in LSP server starts automatically when a project is activated and provides:

- **Go to Definition** (`Ctrl+Click`) - Navigate to symbol declarations
- **Go to Declaration / Implementation** (`Shift+Ctrl+Up` / `Shift+Ctrl+Down`) - Jump between interface and implementation (Pro)
- **Find Symbol** (`Ctrl+T`) - Workspace-wide symbol search
- **Find All References** (`Shift+F12`) - Semantic reference search across the project, including matches inside `.dfm`/`.fmx` form files
- **Rename Symbol** (`F2`) - Rename a symbol and every reference to it across the project, including type members (Pro)
- **Overload Resolution** - Hover and `Ctrl+Click` on an overloaded routine narrow to the specific overload by matching argument types
- **Hover** - View type information and symbol details
- **Code Completion** - Type-aware member suggestions after the dot operator
- **Document Symbols** - Outline view and breadcrumb navigation
- **Semantic Highlighting** - Context-aware syntax coloring
- **Diagnostics** - Errors, warnings, and hints for undefined types, methods, and variables (Pro)
- **Inactive Regions** - Preprocessor-excluded code shown with reduced opacity

## Extension Settings

### Vallenta Studio Environment

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `vallenta.studio.installationPath` | string | `""` | Path to the Delphi installation directory |
| `vallenta.studio.selectedVersion` | string | `""` | Selected Delphi version identifier (e.g., '23.0') |
| `vallenta.studio.msbuildPath` | string | `""` | Path to MSBuild.exe |
| `vallenta.studio.rsvarsPath` | string | `""` | Path to rsvars.bat |
| `vallenta.studio.libraryPath` | array | `[]` | Delphi library search paths |

### Debugging

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `vallenta.studio.debug.enableNatvis` | boolean | `true` | Generate natvis visualizer for Delphi types during debugging |

### Linux (Pro)

Targets and distributions are managed by their panels rather than edited by hand.

| Setting | Type | Scope | Description |
|---------|------|-------|-------------|
| `vallenta.studio.linux.targets` | array | workspace | Paired Linux machines, referenced by name from a project |
| `vallenta.studio.linux.distros` | array | machine | Sysroots a `Linux64` build can link against |
| `vallenta.studio.linux.lldbDapPath` | string | — | Use a specific `lldb-dap` instead of the one matched to the target |
| `vallenta.studio.linux.trace` | boolean | — | Log the Linux debug adapter's traffic to the *Vallenta Linux Debug* output channel |

### Android (Pro)

The build tools are downloaded on the **Android platform** tile of the settings page. *Use my own…*
on that tile writes these settings.

| Setting | Type | Scope | Description |
|---------|------|-------|-------------|
| `vallenta.studio.android.jdkPath` | string | machine | Folder of a JDK used for Android packaging in place of the downloaded JDK |
| `vallenta.studio.android.adbPath` | string | machine | Folder containing `adb.exe`, used in place of the downloaded `adb` |
| `vallenta.studio.android.platformPath` | string | machine | Folder of an Android platform containing `android.jar`, used in place of the downloaded platform |
| `vallenta.studio.android.ndkPath` | string | machine | Folder of an Android NDK used in place of the downloaded NDK files |
| `vallenta.studio.android.debugServerPath` | string | machine | Folder containing `lldb-server` for AArch64, used in place of the downloaded debug server |

### Editor

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `vallenta.studio.encodingCheck` | boolean | `true` | Warn about ANSI-encoded Pascal files and offer conversion |
| `vallenta.studio.project.sessionScope` | `project` \| `group` \| `off` | `project` | Scope that open tabs and breakpoints are remembered under when switching projects. `group` shares one set across all projects of a project group |
| `vallenta.studio.inactiveRegions.enabled` | boolean | `true` | Show inactive preprocessor regions with reduced opacity |

### LSP Server

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `vallenta.studio.lsp.autostart` | string | `"exclusive"` | Auto-start mode: `disabled`, `exclusive`, or `enabled` |
| `vallenta.studio.lsp.trace.server` | string | `"off"` | LSP communication trace level: `off`, `messages`, `verbose` |
| `vallenta.studio.lsp.logLevel` | string | `"info"` | Server log verbosity: `trace`, `debug`, `info`, `warning`, `error` |
| `vallenta.studio.lsp.idleTimeout` | number | `10` | Minutes before stopping idle background LSP servers (0 = disabled) |
| `vallenta.studio.lsp.semanticValidation.enabled` | boolean | `true` | Detect undefined types, methods, and variables |
| `vallenta.studio.lsp.semanticValidation.severity` | string | `"hint"` | Severity for semantic diagnostics: `error`, `warning`, `hint`, `information` |
| `vallenta.studio.lsp.indexing.workerThreads` | number | `0` | Background indexing threads (0 = auto) |
| `vallenta.studio.lsp.indexing.batchSize` | number | `8` | Files per batch per worker thread |

### MCP Server

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `vallenta.studio.mcp.enabled` | boolean | `true` | Start the MCP server for AI agents (Pro) |
| `vallenta.studio.mcp.port` | number | `0` | MCP server port on `127.0.0.1` (0 = automatic; the assigned port is kept per workspace) |
| `vallenta.studio.mcp.debugWaitSeconds` | number | `30` | How long a debugging tool waits for the program to stop before returning with the session still running |

## MCP Server for AI Agents (Pro)

Vallenta Studio can host a local [MCP](https://modelcontextprotocol.io) server so AI agents work with your
Delphi code — and debug it — through the same engine the IDE uses, instead of grepping raw text and guessing
at Delphi semantics (uses-clause visibility, case insensitivity, `{$IFDEF}` regions).

**Code intelligence and build (17):** `find_symbol`, `find_references`, `find_implementations`, `go_to`
(definition/implementation/declaration), `get_symbol_info`, `get_completions`, `get_document_symbols`,
`get_diagnostics`, `get_inactive_regions`, `get_projects`, `get_project_info`, `set_active_project`,
`set_build_config`, `build`, `cancel_build`, `get_build_output`, `ping`.

**Debugging (23):** `start_debugging`, `attach_debugger`, `list_processes`, `end_debug_session`,
`get_debug_state`, `add_breakpoints`, `remove_breakpoints`, `get_breakpoints`, `set_exception_rules`, `step`,
`pause`, `run_to_line`, `run_until_stop`, `wait_for_stop`, `get_stop_snapshot`, `get_stack`, `get_threads`,
`get_variables`, `expand_value`, `evaluate`, `get_exception`, `get_modules`, `get_debug_output`.

An agent launches the active project or attaches to a running process, sets breakpoints with Delphi-syntax
conditions, hit counts and logpoints, and reads the stopped program in Delphi form — stack frames named
`Unit.TClass.Method`, locals and expression values rendered the way the Variables and Watch views render
them. It drives the same session the Run and Debug view shows, so every stop is visible in the IDE and the
session can be paused or ended there at any time. A debugging tool waits up to
`vallenta.studio.mcp.debugWaitSeconds` for the program to stop before it returns with the session still
running.

The server also advertises usage instructions over the protocol, so a connecting agent is told which tool
answers which question — and that Pascal is case-insensitive, that visibility follows the uses clause, and
that an inactive `{$IFDEF}` branch is not dead text — rather than falling back on text search.

**On by default** for a Pro subscription; clear `vallenta.studio.mcp.enabled` to stop hosting it. The server
listens on `127.0.0.1` only and requires a bearer token; nothing is reachable from the network and no
credential is written into your workspace.

**GitHub Copilot (agent mode):** on VS Code 1.102 or newer the server is discovered automatically — the
Vallenta Studio tools appear in agent mode once the server is running. Older VS Code versions can still use
external agents via the connect command below.

**Claude Code:** the **MCP Server** card on the settings page registers it in one click — **Register with
Claude Code** adds the server for the current workspace, and **Remove registration** takes it out again.
Re-run it after changing the port. Registration drives your own `claude` CLI when it is on `PATH`, and
otherwise the copy bundled with the Claude Code VS Code extension, so having either one installed is enough.
If you have neither, **Copy connect command** gives you the `claude mcp add …` line to run where the CLI is. Either way the access token lands in Claude's user-private
configuration, outside your repository. **MCP: Show Server Status** shows the current URL.

## Commands

| Command | Description |
|---------|-------------|
| `Vallenta Studio: Auto-Detect Installation` | Scan registry for Delphi installations |
| `Vallenta Studio: Open Vallenta Studio Settings` | Open the extension settings UI |
| `Vallenta Studio: Add Project File...` | Add a .dproj or .dpk file to the project list |
| `Vallenta Studio: Add Projects from Folder...` | Add all projects from a folder |
| `Vallenta Studio: Add Project Group...` | Add all projects from a .groupproj file |
| `Vallenta Studio: Open Recent Project...` | Open a recently used project |
| `Vallenta Studio: New Delphi-File...` | Create a new Pascal unit file |
| `Vallenta Studio: Project Options...` | Open project configuration (Pro) |
| `Vallenta Studio: Deployment Options` | Open the `Linux64` or `Android64` deployment editor for the active project (Pro) |
| `Vallenta Studio: Add Linux Target` | Pair a Linux machine running VallentaAgent (Pro) |
| `Vallenta Studio: Linux Targets` | Manage the paired Linux machines (Pro) |
| `Vallenta Studio: Linux Distributions` | Manage the sysroots a `Linux64` build links against (Pro) |
| `Vallenta Studio: Copy Linux Agent Install Command` | Copy the agent install command to the clipboard (Pro) |
| `Vallenta Studio: Download Linux Debug Engine` | Fetch the `lldb-dap` matching a target's `lldb-server` (Pro) |
| `Vallenta Studio: Android Devices` | Open the panel of the connected and virtual Android devices (Pro) |
| `Vallenta Studio: Select Android Device` | Select the device of the active `Android64` project (Pro) |
| `Vallenta Studio: Run on Android Device` | Build the active `Android64` project, install the app on the selected device and start it (Pro) |
| `Vallenta Studio: Build Android Package` | Build the APK or the app bundle of the active configuration without installing it (Pro) |
| `Vallenta Studio: Install Android App Bundle on Device` | Install the last app bundle on the selected device without a build (Pro) |
| `Vallenta Studio: Stop Android Log` | Stop the log of the app in the *Vallenta Studio Android* output channel (Pro) |
| `Vallenta Studio: Build` | Build the active project |
| `Vallenta Studio: Clean` | Clean the active project |
| `Vallenta Studio: Rebuild` | Rebuild the active project |
| `Vallenta Studio: Build All Projects in Group` | Build all projects in a group (Pro) |
| `Vallenta Studio: Cancel Build` | Cancel the active build |
| `Vallenta Studio: Run Without Debugging` | Run the application without debugger |
| `Vallenta Studio: Start LSP Server` | Start the language server for the active project |
| `Vallenta Studio: Stop LSP Server` | Stop the language server |
| `Vallenta Studio: Restart LSP Server` | Restart the language server |
| `Vallenta Studio: Go to Declaration` | Navigate to interface declaration (Pro) |
| `Vallenta Studio: Go to Implementation` | Navigate to implementation body (Pro) |
| `Vallenta Studio: Find Symbol...` | Open workspace-wide symbol picker |
| `Vallenta Studio: Toggle Form / Source` | Swap between `.pas` and matching `.dfm`/`.fmx` form file |
| `Vallenta Studio: Copy Variable as Tree` | Copy expanded debugger variable to clipboard (Pro, debug context only) |
| `Vallenta Studio: Convert to UTF-8 with BOM` | Convert ANSI file to UTF-8 BOM encoding |
| `Vallenta Studio: MCP: Show Server Status` | Show the MCP server state and URL |
| `Vallenta Studio: MCP: Copy Claude Code Connect Command` | Copy the `claude mcp add` line including the access token |
| `Vallenta Studio: MCP: Register With Claude Code` | Register the server with the Claude Code CLI for this workspace (Pro) |
| `Vallenta Studio: MCP: Remove Claude Code Registration` | Remove the Claude Code registration |

## Keyboard Shortcuts

| Shortcut | Action | Context |
|----------|--------|---------|
| `F5` | Start debugging | Active Delphi project (Pro) |
| `Ctrl+F5` | Run without debugging | Active Delphi project |
| `F12` | Toggle Form / Source | Pascal / DFM / FMX editor |
| `Ctrl+Click` | Go to Definition | Pascal editor |
| `Ctrl+T` | Find Symbol | Workspace |
| `Shift+F12` | Find All References | Pascal editor |
| `F2` | Rename Symbol | Pascal editor (Pro) |
| `Shift+Ctrl+Up` | Go to Declaration | Pascal editor (Pro) |
| `Shift+Ctrl+Down` | Go to Implementation | Pascal editor (Pro) |
| `Ctrl+Shift+B` | Build | Standard VS Code build |

## Supported File Types

| Extension | Description |
|-----------|-------------|
| `.pas` | Pascal unit |
| `.dpr` | Delphi project source |
| `.dpk` | Delphi package source |
| `.inc` | Include file |
| `.dproj` | Delphi project file (XML) |
| `.groupproj` | Delphi project group file (XML) |
| `.dfm` | Delphi form file (text format) |
| `.fmx` | FireMonkey form file (text format) |

## Known Limitations

- Form Designer: VCL `.dfm` forms open visually in the external designer (Pro plan; *Open in Form Designer* on a `.dfm`/`.pas`, with event/field/rename coupling into the unit) — `.fmx` files still open as text; the FMX host is a later phase
- Windows only - the extension requires a local Delphi installation on Windows. `Linux64` projects are deployed to and debugged on a Linux machine running VallentaAgent, and `Android64` projects on an Android device; other target platforms can be cross-compiled, but deployment to them is not handled by the extension
- `Android64` projects are supported with Delphi 13. An emulator runs the app, and debugging needs a device with an ARM64 processor (see [Debugging on Android](#debugging-on-android))
- LSP does not yet support: Code Actions, Code Formatting

## Feedback and Issues

Found a bug or have a feature request? Please [open an issue](../../issues/new/choose) on this repository.

## Trademark Notice

Delphi is a registered trademark of Embarcadero Technologies, Inc. 
Vallenta Studio is an independent product and is not affiliated with, authorized, or endorsed by Embarcadero Technologies.

## License

See [LICENSE](LICENSE) for details.
