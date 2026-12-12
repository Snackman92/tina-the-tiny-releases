# Tina the Tiny v0.1.0-beta.8 — Experimental beta

This package contains the Windows x64 installer and bundled runtime.

Beta notes:

- The installer preserves user knowledge, settings, connection history and checkpoints where supported.
- Automatic executable installation from update downloads remains disabled.
- Native Rust stdio MCP transport is preferred on compatible Windows clients.
- Universal Connect includes a generic custom MCP-client workflow.
- Real Claude Desktop and Codex connectivity still requires manual acceptance testing on the target computer.
- Do not treat protocol smoke tests or synthetic clients as proof of external AI-client integration.

Install by extracting the ZIP and launching `TinaSetup.exe`.
