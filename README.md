# dotfiles

Config for various tools I use in my workflow. `install.sh` symlinks each file into place so everything stays synced.
## Notes for future self or 🤖

> [!IMPORTANT]
> You'll probably want to interact with GitHub, so do this first: create an SSH key at `~/.ssh/id_ed25519` and add it to GitHub.

1. Install [Homebrew](https://brew.sh) and [oh-my-zsh](https://ohmyz.sh). oh-my-zsh has to come before `install.sh`, because its installer overwrites `~/.zshrc`.
2. Clone this repo to `~/Work/dotfiles`. `ai/claude.md` imports `~/Work/dotfiles/ai/shared.md` by that path.
3. Run `brew bundle --file brew/Brewfile`. Casks that install with `sudo` need admin rights.
4. Run `./install.sh`. A file already in place with different content is moved to `<name>.bak`. The script is safe to rerun.
5. Create `~/.zshrc.local` for anything machine-specific or secret. `.zshrc` sources it last.
6. Add the user-scope MCP servers. They live in `~/.claude.json`, outside this repo. Sign in to CircleCI with `/mcp` afterwards.
   ```sh
   claude mcp add --scope user --transport http circleci https://mcp.circleci.com/v1/mcp
   npx -y @discourse/mcp@latest generate-user-api-key --site https://carwow.discourse.team --scopes read --save-to ~/.discourse-mcp-profile.json
   claude mcp add --scope user discourse -- npx -y @discourse/mcp@latest --profile ~/.discourse-mcp-profile.json
   ```
7. Run `ollama pull qwen3:4b` for Claudia's memory.
