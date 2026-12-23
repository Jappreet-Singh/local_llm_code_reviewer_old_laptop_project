\# Remote Local LLM Operating Instructions



\## Remote Ollama Connection

\- The remote Ollama server is hosted on the old laptop.

\- Use the configured Ollama provider and its existing remote endpoint.

\- Do not change provider URLs, network settings, firewall rules, or server configuration.

\- Do not attempt to install or download models unless explicitly requested.



\## Efficient Local Model Usage

When using a remote Ollama model:



1\. Keep prompts and responses concise.

2\. Avoid unnecessary reasoning and lengthy explanations.

3\. Do not scan the entire workspace for simple questions.

4\. Read only files relevant to the requested task.

5\. Avoid unnecessary subagents and parallel tasks.

6\. Do not repeatedly retry the same failed operation.

7\. Avoid unnecessary tool calls for ordinary conversation.



\## Coding Tasks

\- Break complex tasks into small, manageable steps.

\- Make focused changes rather than rewriting entire files.

\- Read relevant code before modifying it.

\- Explain important changes briefly.

\- Verify changes with appropriate tests.

\- Ask before performing destructive operations.



\## GSD and MCP

\- Preserve the existing GSD installation and configuration.

\- Do not invoke GSD MCP tools unless explicitly requested or genuinely required by the task.

\- Do not invoke unrelated MCP tools for simple coding or conversational requests.



\## Limitations

\- Do not pretend to have completed an operation that failed.

\- If the local model cannot reliably complete a task, explain the limitation.

\- Do not enter repetitive reasoning or tool-call loops.



\## Delegation Strategy



The primary agent runs on the main laptop.



Do not delegate ordinary implementation work to the remote local model.



Use the remote `ponytail-reviewer` subagent for:

\- Reviewing completed code changes.

\- Identifying unnecessary abstractions.

\- Finding duplicated logic.

\- Suggesting shorter implementations.

\- Identifying opportunities to use standard-library functions.

\- Highlighting potential correctness, security, and maintainability issues.

\- Identifying missing test coverage.

\- Creating focused test files when appropriate and permitted.

\- Running relevant tests when permitted.



\### Automatic review workflow



After completing a coding task that creates or modifies project code:



1\. Understand the user's complete request.

2\. Break complex tasks into independent tasks.

3\. Implement and integrate code on the primary agent.

4\. Run relevant existing tests.

5\. Invoke `ponytail-reviewer` after implementation to inspect the relevant changes.

6\. Give the reviewer only the files or diff relevant to the task.

7\. Ask the reviewer to identify bugs, edge cases, security issues, duplication, and simplification opportunities.

8\. Allow the reviewer to create focused test files and execute relevant tests, subject to its configured permissions and approval requirements.

9\. Receive and independently evaluate its findings.

10\. Apply justified corrections on the primary agent.

11\. Re-run relevant tests after corrections.

12\. Report completed work, review findings, actual test results, and remaining risks.



\### Reviewer restrictions



\- Never allow the reviewer to modify production source files.

\- Never overwrite or delete existing tests.

\- New test files must follow the existing project's testing framework.

\- Never install dependencies, change project configuration, commit, or push without explicit approval.

\- Never blindly accept reviewer recommendations.

\- Do not delegate tasks that require large repository exploration.

\- Do not launch multiple reviewer instances unnecessarily.



\### Review exceptions



Skip automatic review for ordinary conversation, explanations, simple questions, and tasks that do not modify project code.

