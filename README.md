# Maksim Vinogradov

**BIM automation · Revit API · AEC data · AI/LLM & prompt engineering**

I'm a full-stack developer building open-source software for the AEC industry. I turn BIM workflows into tools that work end to end — from C# add-ins inside Revit and local Node.js + SQLite services to Vue/Three.js interfaces and MCP access for AI agents.

I'm currently building **[BimContour](https://github.com/BimContour)** — an open-source ecosystem for Revit automation, local BIM analytics and AI-assisted work with models.

[Portfolio](https://bendylot.github.io/en/) · [BimContour project hub](https://bimcontour.github.io/) · [Email](mailto:maksim.vinogradov.official@gmail.com) · [Telegram](https://t.me/tomlerconer)

---

## Revit & BIM automation

- **[BimContour Revit Plugins](https://github.com/BimContour/bimcontour-revit-plugins)** — an open-source C#/.NET toolkit for Autodesk Revit 2022–2027. 18 plugins cover classification, schedules, parameter management, model validation, technical indicators and project support. Shipped with one installer for all supported versions.
- **[BimContour Revit Template](https://github.com/BimContour/bimcontour-revit-template)** — the modular foundation behind the plugins: host and plugin contracts, shared Fluent UI toolkit, configurable ribbon, Debug hot reload, Sample module and built-in MCP bridge.

## BIM data & AEC analytics

- **[BimContour Exporter](https://github.com/BimContour/revit-data-exporter)** — a Revit add-in that reads the active view without modifying the model and publishes visible elements, parameters, materials, quantities, bounds and optional geometry to Storage.
- **[BimContour Storage](https://github.com/BimContour/bimcontour-storage)** — a local REST API and versioned SQLite store for Revit exports: chunked uploads, immutable model versions, element queries and paged geometry.
- **[BimContour BI](https://github.com/BimContour/bimcontour-bi)** — local BIM reporting with configurable report items and formulas, multi-level quantity matrices, detail sheets, data snapshots and two-way table ↔ 3D selection. Models can come from BimContour Storage or Tangl Cloud.
- **[BI Platform](https://github.com/BimContour/bi-platform)** — the shared Node.js/Fastify and Vue 3 core behind BimContour BI products, combining reports, semantic sheets, snapshots, data-source adapters and product UI profiles.
- **[BimContour Viewer 3D](https://github.com/BimContour/bim-viewer)** — a Vue 3 + Three.js component for Storage geometry: triangle meshes and bounding boxes, multi-version scenes, element picking and two-way selection sync with BI tables.

## AI / LLM & prompt engineering

- **[BimContour MCP](https://github.com/BimContour/bimcontour-revit-template/tree/main/src/BimContour.Revit.Mcp)** — a local Model Context Protocol bridge between AI clients and the active Autodesk Revit model. It exposes model reading and editing, plugin skills and a command core of 101 `revit_*` tools. Access is governed by profiles and per-tool permissions; mutating commands support dry runs, approval tokens and post-write verification.
- **Prompt engineering & LLM-assisted development** — I use prompt engineering and LLM coding agents throughout my work on BimContour, and design the tool and permission boundaries for agent-driven BIM workflows.

## Toolbox

| Area | Tools |
|---|---|
| **Revit & desktop** | C# · .NET · Revit API · Nice3point.Revit · WPF · XAML · MVVM |
| **Backend & data** | Node.js · Fastify · REST APIs · SQLite |
| **Web & 3D** | Vue 3 · Vite · Three.js · WebGL · TypeScript · Astro |
| **AI & research** | Model Context Protocol · prompt engineering · LLM-assisted development · Python |

## Explore & connect

- **[BimContour project hub](https://bimcontour.github.io/)** — bilingual overview of all eight engineering projects and how they fit together.
- **[Plugin catalogue](https://bimcontour.github.io/bimcontour-site/)** — the 18 Revit plugins, with links to the installer and releases.
- **[Portfolio](https://bendylot.github.io/en/)** ([по-русски](https://bendylot.github.io/)) — more about my work and background in workflow automation.
- **[BimContour on GitHub](https://github.com/BimContour)** — source code, releases and community guides.

Contributions and collaboration are welcome — especially around Revit automation, open BIM data, 3D and applied AI.

[Telegram](https://t.me/tomlerconer) · [Email](mailto:maksim.vinogradov.official@gmail.com)
