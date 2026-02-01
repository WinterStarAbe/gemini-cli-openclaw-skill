# Skill: Gemini CLI

Use this skill to interact with Google's Gemini models via the official Gemini CLI (`gemini`). This is ideal for one-shot Q&A, code analysis, summaries, and complex reasoning tasks that benefit from Gemini's large context window or specific model capabilities.

## Setup
- Ensure `gemini` is installed and authenticated (`gemini login`).
- The CLI is already in the system PATH.

## Usage Patterns

### One-shot Prompt (Headless)
Run a single prompt and get the text response.
```bash
gemini -p "Your prompt here"
```

### JSON Output (Structured)
Use this when you need to parse the response or check token usage/stats.
```bash
gemini -p "Your prompt here" --output-format json
```

### Context Injection
Pipe file content or project context into Gemini.
```bash
cat README.md | gemini -p "Summarize this file"
# Or use the --include-directories flag
gemini -p "Review the code in src" --include-directories src
```

## Spec-Driven Development (SDD) with spec-kit

This skill is fully compatible with GitHub's `spec-kit`. You can drive a professional development workflow by following these steps.

### Workflow Steps
1. **Initialize**: `specify init . --ai gemini`
2. **Constitution**: `gemini -p "/speckit.constitution <your guidelines>"`
3. **Specify**: `gemini -p "/speckit.specify <feature description>"`
4. **Plan**: `gemini -p "/speckit.plan <tech stack preference>"`
5. **Tasks**: `gemini -p "/speckit.tasks"`
6. **Implement**: `gemini -p "/speckit.implement"`

### Key Techniques & Tips

#### 1. Segmentation Strategy (Avoiding TPM/429 Errors)
To avoid "Tokens Per Minute" limits on large features, do not implement everything at once.
- **Story-by-Story**: Instead of a full `/speckit.implement`, use:
  `gemini -p "/speckit.implement Implement only User Story 1"`
- **Cooldowns**: Add short pauses between major implement steps if driving via automation.

#### 2. Architect Overriding (Manual Intervention)
Gemini may sometimes drift from the plan (e.g., trying to use a framework when a vanilla approach was planned).
- **Corrective Prompts**: `gemini -p "Correct the tasks.md. The plan specifies Vanilla JS, but you listed React. Update tasks.md to match the plan."`
- **Shell Support**: Gemini CLI might face shell policy restrictions. Manually run `npm install` or setup `package.json` (e.g., setting `"type": "module"`) to clear the path for the agent.

#### 3. Structured Monitoring
Use JSON output to monitor performance:
`gemini -p "/speckit.analyze" --output-format json`
Check `stats.models[model].tokens.cached` to ensure context caching is working efficiently.

### Model Selection
Override the default model (e.g., to use a faster flash model or a more capable pro model).
```bash
gemini -p "Quick task" -m gemini-3.0-flash
gemini -p "Deep analysis" -m gemini-3.0-pro
```

## Tips
- **YOLO Mode**: Use `-y` or `--yolo` to auto-approve all tool actions if the prompt requires Gemini to run commands or edit files.
- **System Prompt**: You can pass complex instructions via a file and pipe it.
- **Troubleshooting**: If Gemini CLI hangs, check if it's waiting for interactive input (Headless mode `-p` usually prevents this).
