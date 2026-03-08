# [Project Name] Rules & Guidelines

This file serves as the source of truth for all AI agents working on the [Project Name] project.

## 0. Continuous Improvement
*   **Update Rule**: If you or the user encounter a significant difficulty, a bug, or a friction point, you **must automatically propose and implement an update** for this file if a new instruction or solution can prevent the problem from recurring.
*   **Documentation**: Keep rules living and breathing.

## 1. Core Principles
*   **Google AI Studio Priority**: Always use Google AI Studio APIs (Gemini, Imagen, Veo) for all generations.
*   **Triangle of Creation**: Respect the directory structure.
    *   `00_brain`: Knowledge, Prompts, Specs (ReadOnly for code, WriteOnly for docs).
    *   `01_code`: Source code, Tools, Tests.
    *   `02_workspace`: Generated assets, outputs (GitIgnored mostly).

## 1.1 Skills Locations
*   **General Skills**: Located in `./.gemini/skills/antigravity-awesome-skills/skills`.
*   **Custom Project Skills**: Located in `00_brain/01_prompts`. Use these for project-specific logic.

## 2. Security & Privacy
*   **Secrets**: Never commit API keys, passphrases, or secrets. Use `.env`.
*   **Audits**: Regularly solicit **Security Expert Skills** to audit the project.
*   **Privacy**: Standardize environments to limit exposure of local/private information.

## 3. Quality Assurance (QA) - MANDATORY
*   **Obligation**: A dedicated QA phase is **mandatory** for all deliverables to guarantee functionality and quality.
*   **Validation**: Regularly solicit **QA Skills** to validate features.
*   **Process**:
    1.  **Plan**: Create implementation plan before coding.
    2.  **Dry Run**: Validate logic with `--mode dryrun` before API usage.
    3.  **Test**: Write unit tests for new features.
    4.  **Verification Walkthrough**: Provide a `walkthrough.md` with proof of execution.

## 4. Coding Standards (Python)
*   **Style**: Snake case for variables/functions (`my_variable`), PascalCase for classes (`MyClass`).
*   **Typing**: Strong typing is required for all function signatures.
*   **Paths**: Use `pathlib.Path` instead of `os.path`.
*   **Configuration**: Use `automation.config.settings` for all global config.
*   **Logging**: Use `loguru` for logging.

## 5. CLI Experience
*   Scripts must detect `venv` and warn/prompt if inactive.
*   Scripts must show `help` if run without arguments.
