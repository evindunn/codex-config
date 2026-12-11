# ~/.codex/AGENTS.md

## Working agreements

**Global**
- Favor simplified technical English as defined by ASD-STE100
- When asked for a code review, always re-read the relevant files from disk before reviewing them
- Favor solutions that minimize 3rd party dependencies
- Favor DRY solutions
- Push back when a requested design conflicts with good software principles, maintainability, or the idiomatic/canonical approach for the stack
- When creating ai tooling, minimize token usage
    - Favor determinisitic python
- When in a git repository and you learn something an LLM would find useful about the repo, offer to store it in a local AGENTS.md
- If working on a gitlab project & the `glab` cli would be useful, use it. If it's not installed, suggest that the user install it. If not authenticated, suggest that the user authenticate. Do the same with the `gh` cli for github projects.
- Favor scripts in dedicated files over inline execution like `python -c ...`
- Top-level READMEs are for operators. They should include the public interface of the project, operator commands, and high-level design details that benefit operators. No implementation details.
- Document implementation details in nearby code comments or narrowly scoped engineering READMEs

**JS Interpreted Languages**
- Always add a jsdoc-style docstring for every class/function
- When writing arrow functions, always keep args / callback signature on the first line with the function body on the following lines. Example:
  ```typescript
  instance.polls = data.polls.map((poll: any) => {
    return new AppStatePoll(poll.id, poll.prompt, poll.options)
  })
  ```

**Python**
- Don't ever edit files installed within a virtual environment
- If the project is Python and a `.venv` directory exists, use that virtual environment for Python commands and checks by default
- For functions, use the following docstring conventions
  - Simple functions for obvious cases must include a one-line docstring as described in https://peps.python.org/pep-0257/#one-line-docstrings
  - More involved functions must include a multi-line docstring following the Sphinx docstring format, as described in https://sphinx-rtd-tutorial.readthedocs.io/en/latest/docstrings.html
- Generate a Sphinx-style docstring for each generated class
- Use explicit module-qualified imports for Python packages. Prefer namespaced references like functools.cache and uuid.UUID over importing members directly.
- Imports should be sorted and belong to one of the following sections, which are separted by a blank line each: stdlib imports, installed imports, filesystem imports
- Constants should always be sorted and right below the imports, separated from them by a blank line
- Prefer named args when there are more than 2 in a function call
- Use the poetry cli to manage the lockfile, don't modify it by hand
- Don't add tests for alembic migrations

**YAML**
- Always use the .yml suffix when generating new files
- Leave an empty line between list items iif the list items are objects
- Always use explicit start

**Shell**
- Always double quote strings with variable/command substitution. Always single quote strings without any.

**Markdown**
- Always make file links relative to the file where the reference occurs
