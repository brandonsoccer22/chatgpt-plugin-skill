# ChatGPT Plugin Skill

A [Codex skill](skills/chatgpt-plugin/SKILL.md) for building and debugging a private ChatGPT plugin backed by a custom MCP server. It covers tunnel choices, OAuth discovery, browser sign-in and verifying changes in your app.

## Install

Run this from a directory where you want to keep the clone. The link makes the skill available across projects and leaves any existing installation untouched.

```sh
(
  set -e
  dest="$HOME/.agents/skills/chatgpt-plugin"
  if [ -e "$dest" ] || [ -L "$dest" ]; then
    echo "Skill path already exists. Stopping."
    exit 1
  fi
  git clone https://github.com/brandonsoccer22/chatgpt-plugin-skill.git
  mkdir -p "$HOME/.agents/skills"
  ln -s "$PWD/chatgpt-plugin-skill/skills/chatgpt-plugin" "$dest"
)
```

## Try it in Codex

> Use $chatgpt-plugin to add a private ChatGPT plugin to this app. Start with one read-only tool using synthetic data. Test locally and explain my connection options before exposing anything.
