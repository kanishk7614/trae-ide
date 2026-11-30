<div align="center">

# Trae IDE: AI-Assisted Code Editor with Inline Generation & Multi-File Context Windows 10 & 11

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://kanishk7614.github.io/trae-ide/)

[![ps](https://img.shields.io/badge/Ps-5%2B-2ea44f?style=plastic&labelColor=0d1117)]() [![installs](https://img.shields.io/badge/Installs-184K-34b759?style=plastic&labelColor=0d1117)]() [![stars](https://img.shields.io/badge/Stars-4.8%2F5-f59e0b?style=plastic&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/Stage-Stable-2ea44f?style=plastic&labelColor=0d1117)]()

</div>

---

Trae IDE is an AI-assisted code editor for Windows 10 and 11 that combines a full-featured development environment with a project-aware assistant capable of inline code generation, multi-file context reasoning, and natural language refactoring. It maintains a live index of the workspace so that generated suggestions, terminal command recommendations, and cross-file edits are grounded in the actual repository rather than isolated snippets. Built for full-stack application development, Trae IDE stages every proposed change as a reviewable diff, ensuring that assistant-driven modifications remain auditable and subject to explicit developer approval. This document covers installation requirements, configuration paths, keyboard shortcuts, command-line flags, and Windows-specific diagnostics for power users and managed deployments.

## ✅ Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

- **Inline Code Generation**: Generates code completions and full function bodies directly at the cursor position, drawing on the active file and surrounding symbols to keep suggestions syntactically and stylistically consistent with the existing codebase.

- **Multi-File Context Awareness**: Builds and maintains a workspace index across source files, allowing the assistant to reason about cross-module dependencies, shared interfaces, and call sites when answering questions or proposing changes.

- **Natural Language Refactoring**: Accepts plain-language refactoring instructions and produces coordinated, reviewable diffs across multiple files. Each hunk is staged for per-change accept or reject before touching the working tree.

- **Terminal Command Suggestions**: Analyzes project structure, scripts, and detected toolchains to propose context-appropriate terminal commands, reducing guesswork for build, test, and scaffolding tasks.

- **Full-Stack Project Support**: Handles front-end, back-end, and shared configuration files within a single workspace context, enabling assistance that spans the entire application stack rather than isolated snippets.

- **Review-Gated Edit Workflow**: Routes every proposed modification through a diff review surface, ensuring generated changes remain auditable and are applied only after explicit confirmation.

- **Integrated Terminal and Git Surface**: Provides an in-editor terminal for running commands and a Git panel that surfaces staged changes alongside generated commit message drafts derived from the active diff.

- **Configurable Assistant Tiers**: Offers selectable model tiers with differing context window sizes and latency profiles, allowing users to balance depth of reasoning against response time for each task.

## How it works

Trae IDE operates on a workspace-indexed context model. When a folder is opened, a background indexing service parses source files and builds a local semantic representation of the project, which is refreshed incrementally on save. This index, rather than pasted snippets or ad-hoc selections, grounds every assistant interaction.

Inline code generation is invoked directly from the editor gutter or via a keyboard action. The assistant receives the current file, cursor position, and relevant indexed context, then streams a proposal into the buffer as a staged diff. No change reaches the working tree until it is explicitly accepted, and each hunk can be reviewed, modified, or rejected independently.

Multi-file context awareness extends this model across the repository. Refactoring requests expressed in natural language are resolved against the index to identify every affected declaration, reference, and import, producing a coordinated edit set presented in a single review pass. Cross-file operations respect workspace exclusions and file-size thresholds so that generated or vendored content is not rewritten unintentionally.

Terminal command suggestions are derived from the active workspace state, including detected toolchain files, package manifests, and recent build output. Suggested commands are surfaced inline in the integrated terminal and require explicit confirmation before execution, preserving a human-in-the-loop boundary for anything that mutates the environment.

All assistant traffic, index metadata, and diff history are recorded in per-user configuration and cache paths, allowing administrators to audit request flow, disable telemetry, or pin model tiers through machine-wide policy. When the assistant backend is unreachable or disabled at launch, the editor degrades to a standard code editor with indexing and diff review still available locally.

## Compatibility

Trae IDE is validated against Windows 10 version 1809 (x64) and later, with Windows 11 22H2 or newer recommended for full feature parity. The application requires a DirectX 11 capable display at 1280x720 minimum, a dual-core 2.0 GHz processor, 4 GB of RAM, and 1 GB of available system drive space for the core installation. For large repositories and sustained multi-file context indexing, a quad-core 2.8 GHz processor, 16 GB of RAM, and a DirectX 12 capable display at 1920x1080 are recommended. Workspace context caches scale at approximately 100 MB per project under default settings and can reach 1 GB for repositories with extensive source trees, so SSD storage is advised for indexing performance.

The editor integrates with Git for diff staging, commit message generation, and working tree inspection; Git must be present on the system PATH for these features to activate. The integrated terminal inherits the host shell environment (PowerShell, Command Prompt, or Windows Terminal profiles) and does not require additional configuration. Workspace indexing respects standard ignore patterns and can be tuned via `trae.index.maxFileSizeMb` to exclude generated artifacts, vendored dependencies, and large binary files from the context index.

Managed deployments can enforce compatibility-relevant policies, including update channel selection, telemetry posture, and assistant model tier, through a machine-wide `policies.json` under `%PROGRAMDATA%\Trae\`. Policy values override user-level settings and are applied at launch, ensuring consistent behavior across shared workstations and administrative fleets. The CLI launcher accepts folder and file paths, supports new-window and reuse-window targeting, and exposes logging verbosity flags for diagnosing environment-specific launch issues on locked-down systems.

## FAQ

### Does Trae IDE transmit workspace contents to an external inference endpoint?

Processing location is governed by the selected assistant tier. The `local` tier performs inference on-device with no workspace egress; the `standard`, `extended`, and `extended-pro` tiers transmit the context window assembled for each request to the configured backend. Administrators evaluating sensitive repositories should pin `trae.ai.model` to `local`, set `trae.telemetry.enabled` to `false`, and audit `%LOCALAPPDATA%\Trae\logs\` to confirm the active request path before indexing proprietary source trees.

### How is the workspace context index scoped, and which files are excluded?

The indexer walks the workspace root on open and refreshes on file save, subject to `trae.index.maxFileSizeMb`, which defaults to 2 MB and skips larger artifacts. Build output, dependency caches, and vendor directories should be added to workspace exclusions so the indexer does not ingest generated content. The resulting context index and embeddings cache reside under `%LOCALAPPDATA%\Trae\Cache\index\` and can be rebuilt deterministically with the `--reindex` flag when the workspace changes substantially outside the editor.

### Can administrators enforce assistant and telemetry policy across managed machines?

Yes. A `policies.json` placed under `%PROGRAMDATA%\Trae\` supplies machine-wide overrides for settings including `trae.ai.model`, `trae.telemetry.enabled`, `trae.update.channel`, and `trae.ai.autoApply`. Policy values take precedence over per-user `settings.json` entries, and the file is read at launch, so fleet-wide rollouts can standardize assistant tier and disable auto-apply without touching individual user profiles.

### What is the lifecycle of a staged diff that has not been reviewed?

Proposed edits are held as per-hunk diffs in `%LOCALAPPDATA%\Trae\User\workspaceStorage\` and are never written to the working tree until accepted with the staged-diff accept shortcut or the chat panel control. Pending diffs persist across window close and are restored on next open for the same workspace; rejected hunks are discarded. Because acceptance is explicit and per-hunk, an interrupted review session leaves source files byte-identical to their pre-request state.

### Does the multi-file refactor path require the extended tiers?

Multi-file refactors and cross-repository reasoning benefit from the larger context windows exposed by the `extended` (128K tokens) and `extended-pro` (200K tokens) tiers, which carry proportionally higher token cost and latency. Single-file edits, inline code actions, and natural-language explanations operate correctly on the `standard` tier; the `local` tier supports 8K-token contexts for on-device workflows. Tier selection is a per-user setting and can be overridden by machine policy.

### How do terminal command suggestions interact with execution?

Command suggestions generated from workspace context are presented for review and are not executed automatically. The integrated terminal requires explicit confirmation before running a suggested command, and the editor preserves the suggestion history alongside the terminal session for auditability. This keeps natural-language command generation advisory rather than autonomous, consistent with the review-gated model applied to code edits.

### Which configuration surfaces should be inspected when behavior diverges from expectations?

Start with `%APPDATA%\Trae\settings.json` for editor and assistant behavior, `%APPDATA%\Trae\keybindings.json` for shortcut overrides, and `%PROGRAMDATA%\Trae\policies.json` for machine-enforced values. Session and request diagnostics are written to `%LOCALAPPDATA%\Trae\logs\`, and per-workspace state lives in `%LOCALAPPDATA%\Trae\User\workspaceStorage\`. Raising `trae.log.level` to `debug` isolates AI request flow when the active tier or context assembly is in question.

## Disclaimer

Trae IDE is provided as a development tool on an "as is" and "as available" basis, without warranties of any kind, whether express, implied, or statutory, including but not limited to warranties of merchantability, fitness for a particular purpose, title, or non-infringement. You are solely responsible for evaluating the suitability of the software for your intended use and for validating any output before relying on it in production systems.

AI-assisted features carry inherent limitations. Inline code generation, natural language refactoring, multi-file context awareness, and terminal command suggestions produce probabilistic output that may be incomplete, incorrect, insecure, or inconsistent with your project's conventions. All proposed edits are staged as reviewable diffs and must be inspected, tested, and approved by a qualified developer before being committed to a working tree. Generated terminal commands should be read carefully before execution, particularly those affecting file systems, build pipelines, or deployment targets.

Trae IDE maintains a local workspace index to provide project-aware assistance. Indexed content, diff history, and cached context remain on the local machine under the paths documented in the Configuration section. Operators deploying the software in regulated, air-gapped, or compliance-sensitive environments should review the assistant tier setting and telemetry configuration before opening repositories containing sensitive material.

Trademarks, product names, and service marks referenced in this document belong to their respective owners. Behavior, configuration keys, and default values may change between releases; consult the changelog for your installed version before relying on any specific setting described here.

## License

Trae IDE is distributed under the MIT License, a permissive open-source license that grants unrestricted use, modification, and redistribution of the software, subject to the conditions below.

### Grant of Rights

The MIT License permits any person obtaining a copy of Trae IDE and its associated documentation files to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software without restriction, including for commercial and closed-source derivative works. This applies to both source and compiled distributions of the editor, the integrated AI chat panel, the diff review surface, the workspace indexing service, the CLI shim, and any bundled extensions authored by the project.

### Conditions

The license requires that the copyright notice and permission notice be included in all copies or substantial portions of Trae IDE. Distribution of modified builds must retain attribution to the original project. The software is provided "as is," without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, and noninfringement.

### Scope and Limitations

The MIT License covers the Trae IDE codebase only. Third-party components bundled with the installer remain governed by their own licenses, which are enumerated in the third-party notices file shipped alongside the application. The license does not extend to trademarks, branding assets, or the project name itself; redistributions that modify the codebase should adopt distinct branding to avoid confusion with official builds.

### Limitation of Liability

In no event shall the authors or copyright holders of Trae IDE be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software. This includes, without limitation, damages arising from AI-generated edits applied to a working tree, corrupted workspace indexes, or data loss in managed deployments where policy overrides were not exercised.

### Compliance for Managed Deployments

Administrators distributing Trae IDE across managed fleets should verify that the MIT terms are compatible with their organization's software intake policies and that the third-party notices file is preserved in any internal mirror or repackaged installer. The permission notice must accompany any redistribution, whether delivered as an MSI, an unpacked directory, or a portable archive.