# AGENTS.md

This file provides guidance to AI agents (like Claude Code or Antigravity) when working with code in this repository.

## Overview

This repository provides an Ansible playbook to install and configure iTalc (a classroom management tool for teachers).
It allows targeting specific master and client nodes to deploy iTalc capabilities such as remote desktop, sharing the teacher's desktop, and locking student computers.

## Development and Testing

- **Linting & Testing:** Use `uv` and `molecule` to test changes. Ensure the virtual environment is sourced.

```bash
uv sync
source .venv/bin/activate
yamllint .
ansible-lint
molecule test
```

- **Ansible Best Practices:** Follow standard `ansible-*` repository conventions for this ecosystem.
- Prefer Fully Qualified Collection Names (FQCNs, e.g., `ansible.builtin.apt`).
- Write idempotent tasks.
- Keep documentation clear and command-first.
