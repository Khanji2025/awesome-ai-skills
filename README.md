<div align="center">

# 🧩 Awesome AI Agent Skills

[![AI Skill - Antigravity](https://img.shields.io/badge/AI_Skill-ANTIGRAVITY-6B46C1?style=for-the-badge)](https://github.com)
[![AI Skill - Claude](https://img.shields.io/badge/AI_Skill-CLAUDE-E37400?style=for-the-badge)](https://github.com)
[![AI Skill - ChatGPT](https://img.shields.io/badge/AI_Skill-CHATGPT-10A37F?style=for-the-badge)](https://github.com)
[![License - MIT](https://img.shields.io/badge/LICENSE-MIT-F1C40F?style=for-the-badge)](LICENSE)

**A production-grade, community-driven repository of AI agent skills.** <br>
Turn your LLM into a highly specialized expert. Zero guessing. Pure results.

</div>

---

## 📖 What Is This?

This repository is a curated collection of **Skill Files**. A skill file is a structured instruction set (typically a `SKILL.md` file with YAML frontmatter) that teaches an AI coding agent (like Antigravity, Claude, or GitHub Copilot) to act as a strict, opinionated expert in a specific domain.

When a skill from this repository is active, the agent will:
- ✅ **Strictly follow** domain-specific best practices and conventions.
- ✅ **Generate production-ready code** tailored to exact architectural patterns.
- ✅ **Use the right tools** for the right job, eliminating unnecessary boilerplate.
- ❌ **Never hallucinate** workflows outside the skill's defined constraints.
- ❌ **Never write generic code** when a specialized solution exists.

This makes your AI agent dramatically **smarter**, **faster**, and **more reliable** when building complex applications.

---

## 📂 Where to Install the Skills

To use these skills seamlessly with your Antigravity agent, you need to point your agent's configuration to this repository.

1. **Clone the repository** to your local machine:
   ```bash
   git clone https://github.com/yourusername/awesome-ai-skills.git
   ```

2. **Register the Skills**: 
   Open your global Antigravity configuration directory (usually `~/.gemini/config/`) and edit your `skills.json` file to inherit from this repository's registry:
   
   ```json
   {
     "inherits": [
       { "path": "C:/path/to/awesome-ai-skills/skills.json" }
     ]
   }
   ```
   *(Note: Replace the path with the actual absolute path to where you cloned this repo).*

Once registered, your agent will automatically discover and be ready to use all the skills in this repository!

---

## 🗂️ File Structure

The repository is logically organized so you can easily browse and contribute to specific domains.

```text
awesome-ai-skills/
├── README.md               # You are here!
├── CONTRIBUTING.md         # Guidelines for adding new skills
├── LICENSE                 # MIT License
├── skills.json             # The master registry file for Antigravity
└── skills/                 # The main folder containing all skills
    └── mobile_onboarding_architect/ 
        └── SKILL.md        # The skill instruction file
```

---

## 🚀 Available Skills

| Skill | Description |
| :--- | :--- |
| 📱 **[Mobile Onboarding Architect](skills/mobile_onboarding_architect/SKILL.md)** | Expert at designing highly engaging, frictionless, and premium mobile app onboarding flows. |
| 🛡️ **[Strict TypeScript Architect](skills/typescript_strict_architect/SKILL.md)** | Forces the AI to write enterprise-grade, strictly typed TypeScript code without using `any`. |
| ✨ *(Your skill here!)* | Submit a PR to add your custom skill. |

---

## 🤝 Contributing

We love community contributions! If you have built a powerful prompt structure or workflow that makes your AI agent perform exceptionally well in a specific domain, we want to include it.

Please read our [Contribution Guidelines](CONTRIBUTING.md) to learn how to:
- Format your `SKILL.md` file correctly using the required frontmatter.
- Add supporting resources, examples, and scripts.
- Submit a Pull Request to grow the repository.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
