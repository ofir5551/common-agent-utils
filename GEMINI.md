# GEMINI.md - Project Overview

This repository serves as a structured framework for defining, managing, and developing AI agents and their associated skills. It enables the creation of specialized agents, each driven by a distinct prompt that outlines its purpose and behavior, and equipped with a set of modular, reusable skills implemented in JavaScript.

## LLM Agnostic Design

This project is designed to be **LLM-agnostic**, meaning the agents and skills are intended to be compatible with a wide range of Large Language Models, including **OpenAI Codex, Anthropic Claude, and Google Gemini**. The prompts and skills are designed with generic language and clear instructions to ensure portability.

For detailed guidelines on how to maintain this compatibility, please refer to the [**LLM-Agnostic Agent Design Guide (`llm-agnostic-guide.md`)**](./llm-agnostic-guide.md).

## LLM Context Files

To provide optimal context and integration guidance for specific Large Language Models, the following LLM-specific context files are available:

*   [**GEMINI.md**](./GEMINI.md): Provides contextual information and integration guidance tailored for the Google Gemini family of models.
*   [**CLAUDE.md**](./CLAUDE.md): Provides contextual information and integration guidance tailored for the Anthropic Claude family of models.
*   [**AGENTS.md**](./AGENTS.md): Provides contextual information and integration guidance tailored for general agent frameworks, including those using OpenAI Codex family of models.

## Project Structure and Purpose

The core idea is to establish a personal toolkit of autonomous agents that can automate various development and documentation tasks. The repository is organized to promote clarity, reusability, and maintainability of agent definitions and skill implementations.

## Agents

The repository currently includes the following agent definitions:

*   **Agent Creator (`agents/agent-creator`)**:
    *   **Purpose**: Designed to assist users in creating new AI agents by guiding them through the definition of prompts, skills, and overall configuration.
    *   **Prompt**: `agents/agent-creator/prompts/creator_prompt.md`
*   **Task Executor (`agents/task-executor`)**:
    *   **Purpose**: Focuses on executing development tasks, with a strong integration with JIRA for task management and Git for version control. It automates critical workflow steps such as branch creation and commit message formatting.
    *   **Prompt**: `agents/task-executor/prompts/executor_prompt.md`
*   **Documentation Agent (`agents/documentation`)**:
    *   **Purpose**: Responsible for maintaining and updating project documentation, specifically the `README.md` file, based on project changes or new feature developments.
    *   **Prompt**: `agents/documentation/prompts/documentation_prompt.md`
*   **Deployment Validator (`agents/deployment-validator`)**:
    *   **Purpose**: Automates the validation of AWS deployments by executing pre-configured AWS CLI commands, replacing the need for manual console checks.
    *   **Prompt**: `agents/deployment-validator/prompts/validator_prompt.md`

## Skills

Skills are modular JavaScript files that encapsulate specific functionalities which agents can utilize. They are organized into common categories for reusability.

### Agent-Specific Skills

*   **Deployment Validator (`agents/deployment-validator/skills`)**:
    *   `validate_aws_resource.js`: (Placeholder) Takes a configuration object to run a specific AWS CLI command and compares the output against an expected value to validate a resource's state. Requires AWS CLI integration.

### Common Skills (`skills/`)

*   **File Operations (`skills/file_operations`)**:
    *   `read_file.js`: Reads content from a specified file path.
    *   `write_file.js`: Writes provided content to a specified file path.
*   **Git Operations (`skills/git`)**:
    *   `create_branch.js`: Creates a new Git branch.
    *   `commit.js`: Creates a Git commit with a specified message.
*   **JIRA Integration (`skills/jira`)**:
    *   `fetch_ticket_details.js`: (Placeholder) Designed to fetch details of a JIRA ticket, including story and parent epic information. Requires JIRA API integration.
*   **Shell Commands (`skills/shell`)**:
    *   `execute_command.js`: Executes arbitrary shell commands.

## How to Use

TODO: Provide detailed instructions on how to instantiate and interact with these agents and how to connect them to the Gemini CLI or other execution environments. This will likely involve configuring each agent with its respective prompt and making skills available as tools.

## Development Conventions

*   **Agent Definition**: Each agent's core behavior and instructions are defined in a Markdown prompt file located in its `prompts/` subdirectory.
*   **Skill Implementation**: Skills are implemented as individual JavaScript files. Each skill should ideally perform an atomic operation and be clearly documented with comments describing its purpose, inputs, and outputs.
*   **Directory Structure**: Adherence to the `agents/` and `skills/` hierarchical structure is crucial for organization and discoverability.
*   **JIRA and Git Workflow (for Task Executor)**:
    *   When using the `Task Executor` agent, tasks are initiated with a JIRA ticket ID.
    *   New development branches must follow the format: `JIRA_ID-short_task_description` (e.g., `AN-46549-implement-new-feature`).
    *   All Git commit messages **must** be prefixed with the JIRA ID, e.g., `AN-46549: Implemented new feature X and wrote tests.`
