# How to contribute

The step-by-step guide with commands to copy is here: https://community.telusko.tech/c/agentic-ai-with-python/how-to-contribute

New to Git? You can send your files from the site instead, and it opens the pull request for you: https://community.telusko.tech/c/agentic-ai-with-python/submit

## In short

1. Open your course on learn.telusko.com, click **Share your work**, then **Connect GitHub**. You do this once.
2. Fork this repo and make a branch.
3. Put your files in `contributions/<lesson folder>/<your GitHub username>/`. For example: `contributions/decorators-in-python/your-username/`
4. Add a `README.md` there with the headings **What I built**, **How to run** and **Result**.
5. Open a pull request. Its title says in a few words what you built. Tick the boxes.

Automatic checks run first, then an AI reviewer leaves a comment. The Telusko team makes the final call.
Write `/review` as a comment to ask for one more AI review (once a day).

## Rules

- One pull request for one lesson, with files only in your own folder.
- At most 30 files and 1 MB. Images (png or jpg) up to 300 KB each. No other binary files.
- Never add `.env`, `venv`, `__pycache__`, `node_modules`, `target`, `.terraform`, Terraform state files or `.DS_Store`.
- Is your project bigger? Share only the files you wrote or changed, and say in the README where they go.
- No API keys anywhere. A key that was pushed once is public: delete it on the site where you made it, and make a new one.
- Python files must be valid Python. Clear big notebook outputs.
- Share only work you wrote yourself. It is shared under the MIT license; Telusko's course files are not (see NOTICE.md).
- A second pull request for the same lesson counts as an update and gives no new points.

## Lessons that take contributions

| Lesson | Folder |
|---|---|
| [Introduction to Python Decorators](https://community.telusko.tech/c/agentic-ai-with-python/lesson/decorators-in-python) | `decorators-in-python` |
| [Inheritance and Method Resolution Order (MRO)](https://community.telusko.tech/c/agentic-ai-with-python/lesson/inheritance-and-mro) | `inheritance-and-mro` |
| [Handling Specific Exceptions and Using finally](https://community.telusko.tech/c/agentic-ai-with-python/lesson/handling-exceptions) | `handling-exceptions` |
| [Custom Field Validation](https://community.telusko.tech/c/agentic-ai-with-python/lesson/pydantic-custom-validation) | `pydantic-custom-validation` |
| [Nested Models](https://community.telusko.tech/c/agentic-ai-with-python/lesson/pydantic-nested-models) | `pydantic-nested-models` |
| [Update and Delete Data in FastAPI](https://community.telusko.tech/c/agentic-ai-with-python/lesson/fastapi-update-and-delete) | `fastapi-update-and-delete` |
| [Docker Compose](https://community.telusko.tech/c/agentic-ai-with-python/lesson/docker-compose-two-services) | `docker-compose-two-services` |
| [Guess the Next Token: Example](https://community.telusko.tech/c/agentic-ai-with-python/lesson/guess-the-next-token) | `guess-the-next-token` |
| [The Token Loop](https://community.telusko.tech/c/agentic-ai-with-python/lesson/the-token-loop) | `the-token-loop` |
| [The Model Remembers Nothing](https://community.telusko.tech/c/agentic-ai-with-python/lesson/the-model-remembers-nothing) | `the-model-remembers-nothing` |
| [Why Models Fail at Strawberry and the Language Tax](https://community.telusko.tech/c/agentic-ai-with-python/lesson/the-language-tax) | `the-language-tax` |
| [Temperature](https://community.telusko.tech/c/agentic-ai-with-python/lesson/temperature) | `temperature` |
| [The Wait, Streaming](https://community.telusko.tech/c/agentic-ai-with-python/lesson/streaming-the-answer) | `streaming-the-answer` |
| [The Fix, Think First](https://community.telusko.tech/c/agentic-ai-with-python/lesson/think-first) | `think-first` |
| [Calculation With Code](https://community.telusko.tech/c/agentic-ai-with-python/lesson/calculation-with-code) | `calculation-with-code` |
| [Prompt That Works](https://community.telusko.tech/c/agentic-ai-with-python/lesson/prompt-that-works) | `prompt-that-works` |
| [Give the Model a Form](https://community.telusko.tech/c/agentic-ai-with-python/lesson/give-the-model-a-form) | `give-the-model-a-form` |
| [Heal the Bot's Mistakes](https://community.telusko.tech/c/agentic-ai-with-python/lesson/heal-the-bots-mistakes) | `heal-the-bots-mistakes` |
| [Context Engineering: Choosing What the Model Reads](https://community.telusko.tech/c/agentic-ai-with-python/lesson/choosing-the-context) | `choosing-the-context` |
| [Testing Prompts: Golden Cases and Regression](https://community.telusko.tech/c/agentic-ai-with-python/lesson/golden-cases) | `golden-cases` |
| [Prompt Injection Defences](https://community.telusko.tech/c/agentic-ai-with-python/lesson/prompt-injection-defences) | `prompt-injection-defences` |
| [Smart Data Extractor: Context and Guardrails](https://community.telusko.tech/c/agentic-ai-with-python/lesson/smart-data-extractor-guardrails) | `smart-data-extractor-guardrails` |
