# Claude Code Prompts 🤖

A curated collection of battle-tested prompts for [Claude Code](https://docs.anthropic.com/en/docs/build-with-claude/claude-code) terminal.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

## Why This Exists

After hundreds of hours using Claude Code for production development, I've refined prompts that consistently produce high-quality results. This repo shares those patterns.

## Quick Start

```bash
# Clone the repo
git clone https://github.com/therbta/claude-code-prompts.git

# Browse prompts by category
cd claude-code-prompts/prompts
```

## Categories

| Category | Description | Count |
|----------|-------------|-------|
| [Refactoring](prompts/refactoring/) | Clean up and improve existing code | 5 |
| [Testing](prompts/testing/) | Generate comprehensive test suites | 4 |
| [Documentation](prompts/docs/) | Auto-generate docs and comments | 3 |
| [Architecture](prompts/architecture/) | Design patterns and scaffolding | 4 |

## Featured Prompts

### 🔧 Component Refactor
Extract reusable logic, add types, improve performance.
→ [View prompt](prompts/refactoring/component-extraction.md)

### 🧪 Test Generator
Generate unit tests with edge cases and mocks.
→ [View prompt](prompts/testing/unit-tests.md)

### 📝 README Generator
Create professional READMEs from code analysis.
→ [View prompt](prompts/docs/readme.md)

### 🏗️ Project Scaffold
Bootstrap new projects with best practices.
→ [View prompt](prompts/architecture/scaffold.md)

## Usage Tips

1. **Be specific** - Include file paths, framework versions, constraints
2. **Provide context** - Paste relevant code, not entire codebases
3. **Iterate** - Start broad, then refine with follow-up prompts
4. **Review output** - Claude is fast, but you're the architect

## Example Session

```
You: Review src/components/UserProfile.tsx and:
     1. Extract data fetching into a custom hook
     2. Add proper TypeScript types
     3. Implement loading and error states
     4. Add unit tests

Claude: [Analyzes file, provides refactored code with explanations]

You: Now add React Query for caching

Claude: [Integrates React Query while preserving previous improvements]
```

## Contributing

Found a prompt that works well? Share it!

1. Fork this repo
2. Add your prompt to the appropriate category
3. Follow the [template](TEMPLATE.md)
4. Open a PR

## Related Projects

- [Awesome Claude](https://github.com/topics/claude) - Claude resources
- [Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) - General prompting

## License

MIT © [Baris Taskiran](https://github.com/therbta)

---

<p align="center">
  <sub>Built with ❤️ using Claude Code</sub>
</p>
