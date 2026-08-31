# Eudamonia-Claude-Workshop-Repo

This is a hand on workshop that introduces Claude Code, Anthropic's terminal-based coding agent, to people who currently know Claude only as a chat window.

The session starts with what actually changes when Claude moves out of the browser and into your terminal. Instead of copying and pasting snippets, Claude reads and edits your real project files, runs commands, and can plan and execute an entire feature on its own. From there it's practical. Attendees install VS Code and Claude Code, sign in, and get it running on their own machine.

The middle of the session covers the concepts that separate frustrating results from good ones: models, context, skills, modes, and token management. That's followed by a walkthrough of my personal workflow, which is to brainstorm the plan on the strongest model, then switch to a cheaper one to execute it.

Everyone leaves having built a working web app, plus a map of what to explore next: MCP connections, verification loops, memory files, and creating custom skills.

Links to projects:
- signing pdfs: https://signpdfs.netlify.app/
- adventure game: https://adventureinthewoods.netlify.app/


Link to download VSCode: https://code.visualstudio.com/download?_exp_download=fb315fc982

Link to node: https://nodejs.org/en/download

Commands to install Claude Code:
- Mac/Linux: curl -fsSL https://claude.ai/install.sh | bash
- Powershell (Windows): irm https://claude.ai/install.ps1 | iex
- Command Line (Windows): curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd

Commands to install Open Code: 
- Max/Linux: curl -fsSL https://opencode.ai/install | bash
- Powershell (Windows): npm install -g opencode-ai

Link to superpowers: https://github.com/obra/superpowers

Link to skills: https://www.skills.sh/

Commands:
/Model

Command to run dangeorusly skip mode:
claude --dangerously-skip-permissions

Skill commands: 
/superpowers:brainstorming
/superpowers:executing-plans

Link to open source ui designs: https://www.uidesigndaily.com/

Link to slideshow: https://docs.google.com/presentation/d/11csDt4VyWiTTNwTtI4C9I96NuK9RHejV5hH0sVtpDpg/edit?usp=sharing

For further research / understanding of concepts explained in workshop.
[Ai_Concepts_explained.pdf](https://github.com/user-attachments/files/31357492/Ai_Concepts_explained.pdf)
