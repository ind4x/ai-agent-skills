---
name: readme-writer
description: >-
  Creates, rewrites, or standardizes project `README.md` files following the
  ind4x repository house style (clean prose, zero emojis/badges, ASCII
  architecture diagrams, structured tables, and standardized MIT License and
  Author footers). Activate whenever creating a new repository README,
  rewriting an existing README to match other projects, or auditing README
  consistency.
---

# README Writer

Author and standardize `README.md` files that match the consistent structure,
tone, and formatting used across Youssef Fellah's (`ind4x`) repositories.

## Procedure

### 1. Inspect the Target Repository First
Never write a README from assumptions. Before drafting:
- Read the project's entry points, package manifests (`pyproject.toml`, `package.json`, `Cargo.toml`, `pom.xml`), CLI definitions, tests, and existing docs.
- Verify real install commands, test commands, directory layout, and dependencies directly from the repo.

### 2. Load the Canonical Template
Read [resources/README_TEMPLATE.md](./resources/README_TEMPLATE.md) and adapt its sections to the repository type:
- **Software / CLI / App:** Keep `Core Features`, `Architecture`, `Technology Stack`, `Repository Structure`, `Installation`, `Quick Start`, `Verification & Testing`, `License`, and `Author`.
- **Agent Skill:** Replace `Technology Stack` with `Model Lineup` or `Rules / Matrix` if applicable, replace `Quick Start` with the skill workflow, and scope `Installation` to Antigravity (global `~/.gemini/config/skills/` and workspace `.agents/skills/`).
- **Academic Portfolio / Lab:** Use `Laboratory Overview`, `General Running Instructions`, `Technology Stack`, and uncomment the `Institution` line under `## Author`.

### 3. Enforce Style and Formatting Rules
- **No emojis and no shields.io badges** anywhere in headings, lists, or headers.
- **No Latin abbreviations:** Write "for example" instead of `e.g.`, and "that is" instead of `i.e.`.
- **Section dividers:** Separate every top-level `##` section with `---`.
- **Introductory overview:** Start immediately under `# <project-name>` with 1-2 concise paragraphs defining what the project is and what problem it solves. Follow every `##` heading with an overview sentence before tables or diagrams.
- **Diagrams and trees:** Use `text` fenced code blocks with box-drawing characters (`┌`, `│`, `└`, `▼`) for architecture flows and `├──` / `└──` with inline `#` comments for `Repository Structure`.
- **Standardized footer (exact wording):**
  ```markdown
  ---

  ## License

  This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

  ---

  ## Author

  - **Author:** Youssef Fellah ([ind4x_](https://github.com/ind4x))
  ```

### 4. Verify Before Finishing
Confirm all of the following before completing the task:
- Every command, file path, and dependency mentioned exists in the repository.
- All code fences are balanced and every relative link resolves.
- Zero emojis, zero badges, and exact `## License` and `## Author` sections are present.
