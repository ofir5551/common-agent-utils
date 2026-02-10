# LLM-Agnostic Agent Design Guide

This document provides general guidelines for designing and developing agents in this repository to be compatible with a wide range of Large Language Models (LLMs). While the agents themselves are built with LLM-agnostic principles, specific context files are provided for optimal integration with different LLMs (e.g., `GEMINI.md` for Google Gemini, `CLAUDE.md` for Anthropic Claude, and `CODEX.md` for OpenAI Codex). The goal is to ensure that agents are portable and can be picked up by any of these models with minimal to no changes, leveraging the provided context files for fine-tuned interaction.

## Guiding Principles

1.  **Generic Language**: Prompts should use generic language and avoid any model-specific terminology or features.
2.  **Clear Instructions**: Instructions should be clear, direct, and unambiguous, providing sufficient context for any LLM to understand the task.
3.  **Atomic Skills**: Skills should be designed as atomic, self-contained functions that perform a single, well-defined task.

## Prompt Design

*   **Role Definition**: Always start the prompt by defining the agent's role in a generic way. For example: `You are a [role] agent.` (e.g., "You are a code generation agent."). Avoid using model-specific identifiers (e.g., "You are a Gemini agent.").
*   **Structured Instructions**: Use numbered lists, bullet points, and clear headings to structure instructions. This makes the prompt easier for any LLM to parse and understand.
*   **Provide Context**: Ensure that the prompt provides all the necessary context for the task. Do not assume the LLM has prior knowledge of the project or specific file contents.
*   **Example-driven**: When possible, provide examples of expected input and output to guide the LLM's behavior.

## Skill Design

*   **Technology**: Skills are implemented as JavaScript files. This is a widely understood language and can be easily integrated with various LLM execution environments.
*   **Atomicity**: Each skill should perform one specific action (e.g., `read_file`, `write_file`, `execute_command`). This makes them easier to test, debug, and reuse.
*   **Clear Documentation**: Each skill file should start with a comment block explaining its purpose, inputs, and outputs. This helps both human developers and LLMs understand how to use the skill.
*   **Input/Output**: Skills should accept simple data types as input (e.g., strings, numbers, booleans, simple objects) and return simple data types as output. This avoids complex data serialization and deserialization issues that might be specific to a particular LLM's environment.

By following these guidelines, we can create a robust and flexible repository of LLM-agnostic agents that are ready to be used by a variety of models.
