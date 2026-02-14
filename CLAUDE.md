# CLAUDE.md - AI Assistant Guide

## Project Overview

**GreenBite** is a software design project for an order and delivery management system focused on agricultural/organic products. The project is currently in the **design and planning phase** — no source code has been implemented yet.

The repository name (`dise-o_sofware_david`) translates to "software design" and serves as coursework for a software design class.

## Repository Structure

```
dise-o_sofware_david/
├── CLAUDE.md                          # This file — AI assistant guide
└── evidencias_fase_desarrollo/        # Design phase deliverables (images)
    ├── Activdad 2 design thinking.jpeg   # Design thinking activity
    ├── actividad_carro.jpeg              # Product/mascot concept art
    ├── diagrama de flujo greenbite.jpeg  # Application flowchart
    └── fase de empatizar.jpeg            # Empathy mapping (UX research)
```

## Project Context

- **Application concept:** GreenBite — a system for managing customer orders, stock verification, and home delivery of agricultural products.
- **Design artifacts:** The `evidencias_fase_desarrollo/` directory contains deliverables from the design thinking process (empathy mapping, flowcharts, ideation).
- **Intended application flow** (from the flowchart):
  1. Customer places an order
  2. System registers the order
  3. Stock availability check
  4. Order acceptance or alternative product suggestion
  5. Delivery driver assignment and home delivery
  6. Order confirmation

## Conventions

- **Language:** All documentation, file names, and commit messages are in **Spanish**.
- **Commit style:** Conventional commits format — `feat(<scope>): <description>` (e.g., `feat(actividad): carro`).
- **File naming:** Snake case for directories (`evidencias_fase_desarrollo`), mixed for image files.
- **Branch naming:** `main` is the default remote branch; `master` exists locally.

## Development Status

This project has **no source code, build system, tests, CI/CD, or dependencies** yet. It consists entirely of design-phase documentation in image format.

### What does not exist yet

- No programming language or framework has been chosen
- No `package.json`, `requirements.txt`, `Makefile`, or equivalent
- No test framework or test files
- No linter or formatter configuration
- No CI/CD pipelines
- No README.md

## For AI Assistants

When working on this repository:

1. **Do not assume a tech stack** — none has been selected yet. If implementation is requested, ask the user which language/framework they prefer.
2. **Respect the Spanish language convention** — documentation and commit messages should be in Spanish unless the user requests otherwise.
3. **Follow the existing commit convention** — use `feat(<scope>): <description>` format.
4. **Preserve design artifacts** — the images in `evidencias_fase_desarrollo/` are project deliverables and should not be modified or deleted.
5. **This is a learning project** — keep implementations clear, well-documented, and approachable.
