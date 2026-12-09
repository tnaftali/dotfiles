# Setup — instructions for an agent

Run these steps on a fresh machine (macOS or Linux/Omarchy). Do each step, then report what you linked, copied, or skipped.

`DOTFILES` = the directory that holds this file. `OS` = `uname -s` (`Darwin` or `Linux`).

## Rules

- Link with `ln -s SOURCE TARGET`. If `TARGET` is already a symlink, check it: right target → skip; wrong target → `rm` it, then relink. Never use `ln -sf` on a directory target: it creates a link inside the old link.
- `TARGET` exists as a real file or directory → do not replace it. Warn and continue.
- Create parent directories first (`mkdir -p`).
- Repo is public. Never commit secrets, work names, or machine paths.

## 1. Repo

```bash
git -C "$DOTFILES" config core.hooksPath githooks   # pre-commit blocks secrets and org details
```

## 2. Shell and editor links

| Source (in `$DOTFILES`) | Target | When |
|---|---|---|
| `.zshrc` | `~/.zshrc` | always |
| `.tmux.conf` | `~/.tmux.conf` | always |
| `.gitconfig` | `~/.gitconfig` | always |
| `tmux/` | `~/.tmux/scripts` | always. `.tmux.conf` calls the scripts from here. |
| `.aerospace.toml` | `~/.aerospace.toml` | `Darwin` only |
| `init.vim` | `~/.config/nvim/init.vim` | always |
| `ghostty.config` | `~/.config/ghostty/config` | always |
| `ghostty.linux.config` | `~/.config/ghostty/os.conf` | `Linux` only. `ghostty.config` loads it last. |

## 3. Herdr config (hardlink, not symlink)

The `~/.config/herdr/` directory holds live sockets and logs, so link only the file.

```bash
mkdir -p ~/.config/herdr
ln -f "$DOTFILES/herdr.config.toml" ~/.config/herdr/config.toml
```

- `Linux` and `~/.config/herdr/config.toml` already exists → skip. The distro ships its own.
- An editor or `git` can replace the file and break the hardlink. Run `ln -f` again to fix it.

## 3b. Herdr app config

`herdr-app/` holds the Herdr app config: keys, settings, theme, the `my-main` layout, and the custom mods. Herdr writes its own state into `~/.config/herdr-app/` (`shared.json`, `view.json`, `layouts/.state/`, ...). Link only the entries below.

```bash
mkdir -p ~/.config/herdr-app/layouts
keys=keys.json; [ "$OS" = Darwin ] && keys=keys.macos.json
ln -s "$DOTFILES/herdr-app/$keys" ~/.config/herdr-app/keys.json
for f in settings.json themes layouts/my-main.json; do ln -s "$DOTFILES/herdr-app/$f" ~/.config/herdr-app/$f; done
"$DOTFILES/herdr-app/link-mods.sh"
```

- Keys: `keys.json` is the Linux set (ctrl/alt). `keys.macos.json` is the macOS set (cmd), plus the same `ctrl-s` chords.
- `settings.json` needs the `JetBrainsMono Nerd Font` font. macOS: `brew install --cask font-jetbrains-mono-nerd-font`.
- Config files and `themes`: symlinks. `TARGET` is a real file or directory (Herdr creates `themes/` on first start) → warn, do not replace. The user decides.
- `Darwin`: run `"$DOTFILES/herdr-app/set-icon.sh"` to give `/Applications/Herdr.app` the dark icon (`icon-dark.icns`). Run it again after a Herdr update.
- Mods: hardlinks, made by `link-mods.sh`. Herdr (checked on 0.1.9) does not load svg files through a symlink, whether it links the folder or a file.
- A `git pull` or an editor can replace a linked file and break the hardlink. Run `link-mods.sh` again to fix it.
- Never put stock Herdr mods (`workspace-chrome`, ...) in `herdr-app/mods/`. A Herdr update rewrites them.

## 4. Hyprland binds (`Linux` and `~/.config/hypr` exists)

```bash
ln -s "$DOTFILES/hypr/aerospace.lua" ~/.config/hypr/aerospace.lua
```

Append this to `~/.config/hypr/bindings.lua` if `require("hypr.aerospace")` is not already there:

```lua
-- AeroSpace-style ALT binds and app rules, from the dotfiles repo.
require("hypr.aerospace")
```

## 4b. Linux machine config (`linux/`, `Linux` only)

`linux/` is a snapshot of the live Omarchy config: Hyprland files, Solaar rules, user systemd units, the bar and menu, custom shell plugins, Espanso, WirePlumber and the root-owned system files. Apps rewrite many of these files, so they are copies, not links.

- Machine → repo: run `scripts/sync-config`, then check `git diff`.
- Repo → machine: copy each file back to its live path. Names match the live paths (`hypr/` → `~/.config/hypr/`, `systemd-user/` → `~/.config/systemd/user/`, `bin/` → `~/.local/bin/`, `omarchy/` → `~/.config/omarchy/`). Run `systemctl --user daemon-reload` after.
- `system/` needs root. Install `nightly-poweroff` with `sudo install -m 755` to `/usr/local/bin/`. Put the `.service` and `.timer` files in `/etc/systemd/system/`, then `sudo systemctl enable --now nightly-poweroff.timer`. The `.conf` files go to `/etc/modprobe.d/` and `/etc/systemd/logind.conf.d/`.
- `dock/shell.qml.patch` applies to `~/.local/share/dock/qml/shell.qml`: a click on the focused app hides it.
- `hypr/aerospace.lua` is the exception: it is linked (section 4), not copied.
- `scripts/solaar-keep-diverted` (started from `~/.config/hypr/autostart.lua`) re-applies the MX Master gesture-button diversion every 2 minutes.

## 4c. AeroSpace and trackpad swipe (`Darwin` only)

AeroSpace is used for its workspaces, not for tiling. Every new window floats (`.aerospace.toml`); `alt-shift-space` tiles one, `alt-shift-enter` makes one fullscreen. A 3-finger trackpad swipe switches workspaces ([acsandmann/aerospace-swipe](https://github.com/acsandmann/aerospace-swipe), patched).

1. Install AeroSpace 0.21 or later: `brew install --cask nikitabobko/tap/aerospace`. If brew refuses the untrusted tap, run `brew trust nikitabobko/tap` first. Older AeroSpace speaks an older socket protocol and the swipe fails.
2. `.aerospace.toml` calls scripts at `~/dotfiles/scripts/`. If `DOTFILES` is not `~/dotfiles` and `~/dotfiles` is absent, run `ln -s "$DOTFILES" ~/dotfiles`.
3. Run `$DOTFILES/scripts/aerospace-swipe-setup`. It is safe to run again. It:
   - clones the swipe to `~/.local/share/aerospace-swipe`, checks out the pinned commit and applies `aerospace-swipe/main.m.patch`;
   - builds it (it tries older SDKs if the default SDK does not match the Command Line Tools);
   - copies `aerospace-swipe/config.json` to `~/.config/aerospace-swipe/` if absent (3 fingers, natural, skip empty workspaces, `swipe_tolerance: 1`);
   - installs and loads the launch agent `com.acsandmann.swipe` (RunAtLoad, KeepAlive);
   - turns off the macOS 3-finger swipe between full-screen apps (`TrackpadThreeFingerHorizSwipeGesture = 0`, both trackpad domains, and `-currentHost com.apple.trackpad.threeFingerHorizSwipeGesture = 0`). The 4-finger system swipe stays on.
4. Ask the user to grant Accessibility. You cannot do this step. System Settings → Privacy & Security → Accessibility: enable `AeroSpace` and `~/.local/share/aerospace-swipe/AerospaceSwipe.app`. Then run `launchctl kickstart -k gui/$(id -u)/com.acsandmann.swipe`. The kickstart matters: after a grant, the app relaunches itself outside launchd, and then KeepAlive does not cover it.
5. Start AeroSpace: `open -a AeroSpace`. `start-at-login` in the config handles later logins.
6. The trackpad change can need a logout. Check System Settings → Trackpad → More Gestures: "Swipe between full-screen applications" must not use three fingers.

What keeps the swipe alive:

| Failure | Fix |
|---|---|
| The process exits or crashes | launchd KeepAlive restarts it |
| The Mac wakes from sleep (the event tap can die) | patch: the app exits on wake, KeepAlive restarts it |
| Accessibility is lost | patch: the app exits instead of keeping a dead tap |
| The agent is unloaded, or macOS skips it at login | `.aerospace.toml` runs `scripts/aerospace-swipe-ensure` at AeroSpace startup and on each workspace change |
| `aerospace` CLI fallback fails | patch: no `SIGCHLD` ignore, so `pclose()` works; plist sets `PATH` to find Homebrew |

Rebuilding changes the binary, and the ad-hoc signed binary then loses its Accessibility grant. Run `tccutil reset Accessibility com.example.swipe`, then do step 4 again.

## 5. Plugin managers (clone only if the target is absent)

| Repo | Target |
|---|---|
| `https://github.com/ohmyzsh/ohmyzsh.git` | `${ZSH:-~/.oh-my-zsh}` |
| `https://github.com/zsh-users/zsh-syntax-highlighting.git` | `$ZSH/custom/plugins/zsh-syntax-highlighting` |
| `https://github.com/zsh-users/zsh-autosuggestions.git` | `$ZSH/custom/plugins/zsh-autosuggestions` |
| `https://github.com/tmux-plugins/tpm.git` | `~/.tmux/plugins/tpm` |

Use `git clone --depth 1`. For vim-plug, if `${XDG_DATA_HOME:-~/.local/share}/nvim/site/autoload/plug.vim` is absent, download it with `curl -fsSLo <path> --create-dirs https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim`.

## 6. Agent config

**`~/.agents`**
- `~/.agents` missing or a symlink → link `$DOTFILES/.agents` to `~/.agents`.
- `~/.agents` is a real directory → link per entry. Inside `skills/`, link per skill directory.

**Claude Code** (`~/.claude` also holds plugin files, so link per file, not per directory)
- `$DOTFILES/.agents/agents/*.md` → `~/.claude/agents/<name>.md`
- `$DOTFILES/.agents/commands` → `~/.claude/commands`
- `$DOTFILES/.claude/CLAUDE.md` → `~/.claude/CLAUDE.md`
- `$DOTFILES/.claude/RTK.md` → `~/.claude/RTK.md`
- `$DOTFILES/.claude/settings.local.json` → `~/.claude/settings.local.json` (skip if the source is missing; it is gitignored)
- `$DOTFILES/.claude/hooks/*` (files only) → `~/.claude/hooks/<name>`
- `$DOTFILES/.agents/skills/*/` → `~/.claude/skills/<name>`
- **Copy, do not link**, only if absent: `$DOTFILES/.claude/settings.json` → `~/.claude/settings.json`. Claude Code rewrites it at runtime with internal host names, and this repo is public.

**Agent browser** (`Linux` only). `~/.claude.json` is not in this repo, so register the MCP by hand:
- `claude mcp add -s user playwright -- npx @playwright/mcp@latest --cdp-endpoint http://localhost:9222`
- Run `$DOTFILES/scripts/agent-browser` in a Herdr pane first. It starts headless Chromium on port 9222 and shows the active tab with Kitty graphics. Without it, the MCP cannot connect.

**Codex** — copy only if absent. Codex rewrites `config.toml`, and the two configs are meant to diverge.
- `$DOTFILES/.codex/AGENTS.md` → `~/.codex/AGENTS.md`
- `$DOTFILES/.codex/config.toml` → `~/.codex/config.toml`

## 7. Verify

- `ls -l ~/.zshrc ~/.tmux.conf ~/.claude/CLAUDE.md` shows links into `$DOTFILES`.
- `tmux source-file ~/.tmux.conf` prints no error.
- `zsh -ic exit` prints no error.
- `Darwin`: `aerospace reload-config` prints no error. `pgrep -fl AerospaceSwipe` shows one process. The last line of `/tmp/swipe.err` starts with `Loaded config` or says Accessibility is granted. Ask the user to swipe with 3 fingers.
