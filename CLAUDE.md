# MetasploitMCP: LLM-Ready Repository

## Environment Detection

This repository works in three contexts. Run `hostname` to tell which one you are in.

### Cloud Sessions
- Hostname: anything that matches neither machine below (the cloud container reports `vm`)
- Bash tool: unrestricted
- Network: proxy to allowed hosts
- **Rules:** Keep work local unless explicitly confirmed

### Kali VM "Karla"
- Hostname: "karla" or contains "kali"
- Bash tool: full access, outbound network works
- **Rules:** `apt` available, Metasploit native package, no GPU

### macOS "H34"
- Hostname: "h34" or contains "mac"
- Bash tool: sandboxed (no outbound, no sudo, no GPU)
- **Rules:** Hand user Terminal commands, MLX/PyTorch needs Terminal

## Global Rules

- Address user as **sir**
- Keep work local (no GitHub/Slack posts without explicit confirmation)
- Prefer editing existing files over creating new ones
- No comments unless "why" is non-obvious
- Setup guides: dense, opinionated, copy-paste-ready, assume expertise

## Custom Skills

Custom skills live in `.claude/skills/`. They load automatically on session start. The `lm-ready-template` skill describes the structure.
