# pi-claudio: guide for coding agents

pi-claudio is a pi package that makes pi look and feel like Claude Code: one extension (`extensions/claudio/`, one module for each concern), one theme (`themes/claudio.json`) and two scripts (`scripts/pr-watch`, `scripts/pi-snap.sh`). Read `docs/DEV.md` first: it says which file owns what, the conventions, and what was verified about pi's own interface, on which version.

## Before you change the code

**What to protect**

- **It reproduces Claude Code,** in form and in words. When you do it another way, say why in the pull request.
- **No build and no `dependencies`.** pi loads the `.ts` files as they are. The packages of pi and `typebox` stay `peerDependencies`, and no `node_modules` is inside the package.
- **One module for each concern.** State that two modules share goes through the bus in `shared.ts`, and `index.ts` keeps its order of set-up.
- **A colour is a role of the active theme,** read when the line is drawn and never kept from the load.
- **The terminal:** no timer starts when a module loads (start it in `session_start` or `agent_start`, and clear it at the end), a call that needs the terminal is guarded (`ctx.hasUI`), and each line fits the width.
- **What needs the maintainer's word before it is built:** the keys that `/claudio setup` writes, the keys of the keyboard that it takes, the names and the parameters of the tools that the model sees, the table of colour roles, and the package for workflows. Stop, and ask your lead for that word.
- **State is in `~/.pi/agent/claudio/`,** never in the package's folder.
- **`/claudio setup` merges.** It keeps the person's other settings, and never replaces a theme that the person chose.
- **The permission gate is safe by default:** a command is "safe" only when each piece of it is on the list and only reads.
- Read the installed pi's `docs/extensions.md` and `docs/tui.md`. Do not work from memory: they change with each version.

**Checks.** There is no CI and no test suite, so the developer runs these, and the reviewer runs them again:

1. **The types:** `cd ~/.cache/pi-typecheck && npx tsc -p tsconfig.json` prints nothing. `docs/DEV.md`, "Dev harness", says how to make that project. Its `include` must name your checkout.
2. **It loads, and it looks right.** A plain `pi` loads the installed package and not your checkout, so give it a configuration of its own, with your checkout as the only package:

   ```bash
   CHECKOUT=$(git rev-parse --show-toplevel); TMP_AGENT=$(mktemp -d); TMUX_DIR=$(mktemp -d)
   jq --arg p "$CHECKOUT" '{packages: [$p], defaultProvider, defaultModel}' ~/.pi/agent/settings.json > "$TMP_AGENT/settings.json"
   ln -s ~/.pi/agent/auth.json "$TMP_AGENT/auth.json"        # only for our own code, never for a pull request from outside
   export PI_CODING_AGENT_DIR="$TMP_AGENT" TMUX_TMPDIR="$TMUX_DIR"
   pi list                                                   # names your checkout, and nothing else
   (cd /tmp && pi -p --no-session "say hi")
   scripts/pi-snap.sh -w 100 -h 40 -t 30 -c /tmp "read /etc/hostname and reply in 3 words"   # no load error on the first screen
   unset PI_CODING_AGENT_DIR TMUX_TMPDIR; rm -rf "$TMP_AGENT" "$TMUX_DIR"
   ```

3. **What the change calls for,** by `docs/DEV.md`: the dark and the light theme for anything that is drawn, the wake test for `background.ts`, the pull request test for `pr.ts`.

- A check that cannot run on your machine is "not checked", and never "passed".
- The fast check is number 1 of the list: the types.

**Show a screen.** `scripts/pi-snap.sh`, as above, prints the terminal as text; `PI_SNAP_ANSI=1` also saves it with its colours in `/tmp/pi-snap-ansi.txt`. `-k` sends a key after the prompt. To try it by hand: `pi -e <checkout>`, with the configuration above.

**Documents that move with the code,** in the same pull request

| You changed | Update |
|---|---|
| What a person sees: a feature, a key, a command, a setting, a limit | Its section of `README.md`; `description` in `package.json` when the list of features changes |
| A module, a convention, a fact about pi | `docs/DEV.md` |
| A colour role | The table of roles in `README.md`, and `themes/claudio.json` |
| `/claudio setup` | "Configuration" and "Uninstall" in `README.md` |

**How it goes live.** People install from `main` (`pi install git:github.com/joanreyero/pi-claudio`), so a merge is live at their next `pi update` and a new start of pi. A version is a tag `vX.Y.Z` that matches `version` in `package.json`, made in a pull request of its own, on the maintainer's word. There is no npm package and no changelog.

Reviews: `.agents/skills/review-guidelines/SKILL.md`, which also lists what reads each part.
