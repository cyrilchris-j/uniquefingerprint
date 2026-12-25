# UniqueFingerprint

<p align="center">
  <strong>Interfaces should have a fingerprint.</strong>
</p>

<p align="center">
  An open-source design registry for distinctive UI components,
  animations, interactions, typography, layouts, and 3D experiences.
</p>

<p align="center">
  <a href="https://uniquefingerprint.web.app/">Live Demo</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/cyrilchris-j/uniquefingerprint">GitHub Repository</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/License-MIT-black" alt="MIT License" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-Blue?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Open%20Source-Yes-success" alt="Open Source" />
  <img src="https://img.shields.io/badge/CLI-npm-CB3837?logo=npm&logoColor=white" alt="npm CLI" />
</p>

---

## Overview

AI-assisted development has made building websites faster than ever. However, many generated interfaces still follow repetitive design patterns.

The same layouts, hero sections, cards, gradients, typography, and interactions appear across different projects.

**UniqueFingerprint** was created to address this problem.

It is an open-source design registry that brings distinctive interface resources into one platform, allowing developers to discover, preview, customize, and install resources directly into their projects.

The goal is not simply to provide reusable components.

It is to help developers create interfaces with their own visual identity.

## Problem Statement

Developers often spend considerable time searching for high-quality UI inspiration, reusable components, animation examples, and implementation references across multiple platforms.

Additionally, AI-generated interfaces can become visually repetitive when they rely on similar design patterns.

UniqueFingerprint brings these resources together and introduces structured design context to encourage more intentional interface development.

## Key Features

### 1. Extensive Design Registry

A searchable collection of 1,000+ design resources covering different areas of frontend development.

- UI Components
- Text and Typography
- Motion and Animations
- Interactive Elements
- Background Effects
- Layouts and Sections
- Advanced Visual Experiences
- Three.js and WebGL Resources

### 2. Live Playground

Explore resources before integrating them into a project.

- Preview UI components and animations.
- Experiment with interactive elements.
- Explore implementation details.
- Inspect and customize source code.

### 3. UniqueFingerprint CLI

Install resources directly from the terminal using the npm-powered CLI.

```bash
npx uniquefingerprint add <resource-name>
```

The CLI is designed to simplify resource installation by resolving dependencies, checking project conflicts, and placing editable source files into the project.

### 4. Design Fingerprints

Each fingerprint describes the visual characteristics of a resource through five dimensions:

| Dimension | Description |
|---|---|
| Genre | Overall visual direction |
| Macrostructure | Composition and layout |
| Density | Visual information density |
| Shape | Geometry and form language |
| Motion | Animation and interaction behaviour |

Example:

```md
# Design System

Genre: editorial
Macrostructure: asymmetric
Density: medium
Shape: sharp
Motion: subtle
```

This design context can help developers and AI-assisted workflows preserve the intended visual identity during implementation.

### 5. AI-Ready Design Rules

Structured design guidelines help AI tools understand more than the component's implementation.

The objective is to provide context about how an interface should look, behave, and feel.

### 6. Open-Source Ecosystem

- Free access to the design registry.
- MIT-licensed project.
- npm-based CLI distribution.
- Community contributions and issue tracking.
- Resources intended for reuse and customization.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, TypeScript |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| Motion | Motion |
| 3D and Graphics | Three.js, WebGL |
| Authentication | Firebase Authentication |
| Hosting | Firebase Hosting |
| Monorepo Tooling | pnpm, Turborepo |
| Testing | Vitest |
| CLI Distribution | npm |

---

## Engineering Highlights

This project involves more than developing a frontend interface.

Key engineering areas include:

- **Registry Architecture:** Organizing reusable resources with structured metadata and installation information.
- **CLI Development:** Building a terminal workflow for installing resources into existing projects.
- **Dependency Resolution:** Identifying resource requirements before installation.
- **Conflict Handling:** Checking existing project files to avoid silently overwriting developer changes.
- **Design Metadata:** Defining a structured fingerprint system for describing visual characteristics.
- **Search and Discovery:** Making a large catalogue easier to explore.
- **Monorepo Development:** Organizing applications, packages, registry data, schemas, and development scripts.
- **Open-Source Distribution:** Making resources accessible through a deployed platform and npm CLI.

## Getting Started

### Prerequisites

- Node.js 20.11.0 or later
- pnpm 10 or later
- Git

### Clone the Repository

```bash
git clone https://github.com/cyrilchris-j/uniquefingerprint.git

cd uniquefingerprint
```

### Install Dependencies

```bash
pnpm install
```

### Start Development Server

```bash
pnpm dev
```

### Run Validation

```bash
pnpm typecheck
pnpm test
pnpm build
```

---

## Project Structure

```text
uniquefingerprint/
│
├── apps/             # Application workspaces
│
├── cli/              # CLI implementation
│   └── openui/
│
├── database/         # Database-related resources
│
├── packages/         # Shared packages and utilities
│
├── registry/         # Design resource registry
│
├── schema/           # Resource schemas and definitions
│
├── scripts/          # Build, validation and automation scripts
│
├── src/              # Source files
│
├── firebase.json
├── firestore.rules
├── package.json
├── pnpm-workspace.yaml
├── turbo.json
└── README.md
```

---

## Future Direction

UniqueFingerprint is an evolving project.

Areas of continued development include:

- Expanding the resource catalogue.
- Improving resource discovery and search.
- Enhancing the playground and customization experience.
- Improving AI-assisted design workflows.
- Growing community contributions.
- Adding more advanced visual and interactive resources.

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Test your implementation.
5. Submit a pull request.

Found a bug or have an idea for improvement?

[Open an Issue](https://github.com/cyrilchris-j/uniquefingerprint/issues).

## Live Project

**Website:** https://uniquefingerprint.web.app/

**GitHub:** https://github.com/cyrilchris-j/uniquefingerprint


## License

This project is licensed under the [MIT License](LICENSE).

---

<p align="center">
  <strong>UniqueFingerprint</strong>
  <br />
  More than reusable code. Reusable design intent.
  <br /><br />
  <strong>Build something that looks like you.</strong>
</p>
