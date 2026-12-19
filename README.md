# Rage Skills

I watched xQc yell “SWARM IT” and made it a Codex command.

Four Markdown skills for the moments when you know exactly what's wrong and have zero interest in writing a spec.

| You type | What Codex does |
| --- | --- |
| `$xqc swarm it. Find the dropped frames.` | Splits independent work across available agents. One lead checks the result. |
| `$slop-prompt dude, stop losing my place when I open a track.` | Turns the complaint into an observable check, builds the fix and tries the awkward case. |
| `$no-aura this boss looks like every other boss.` | Finds the generic detail and builds a signature around the game's world. |
| `$fire-everybody third fix. Still saves twice.` | Tests which assumption failed before touching the code again. Keeps your files. |

## Install for one project

From your project root, run this in Bash or Zsh. It skips existing skill folders. Review [the skills](skills) before installing.

```sh
git clone --depth 1 https://github.com/ifeelvoid/rage-skills.git && (
  mkdir -p .agents/skills || exit 1
  for name in xqc slop-prompt no-aura fire-everybody; do
    dest=".agents/skills/$name"
    if [ -e "$dest" ] || [ -L "$dest" ]; then
      echo "Skipping $dest"
      continue
    fi
    cp -R "rage-skills/skills/$name" "$dest" || exit 1
  done
)
```

Start a new Codex session in that project. Type `$xqc` to check discovery. For a single skill, copy just its folder from [skills](skills) into your project's `.agents/skills/`.

## Try them together

> $fire-everybody $xqc We tried debounce twice. Figure out why one click writes two rows. Use local test data.

A useful split is one agent reproducing the click while another traces writes. The lead checks whether the duplication starts in the UI or on the server, then verifies a second intentional click still works.

Codex can select skills from ordinary language. For more consistent routing, add this optional paragraph to your project's `AGENTS.md`:

> Use slop-prompt for rough implementation requests, no-aura for generic creative work, and fire-everybody when a fix fails. Use xqc to delegate independent coding tasks in parallel when allowed. Combine relevant skills. Keep solo work solo and questions read-only. Workers must not delegate further.

These are instructions. They add no permissions, background processes or API keys. Parallel work depends on your agent settings and can use more tokens. If delegation is unavailable, xqc runs locally and says so.

Inspired by [the clip](https://x.com/Bitflicker64/status/2133185490094563478). Independent fan project by IFEELVOID. No affiliation with xQc or OpenAI.

## License

[MIT](LICENSE) © 2026 IFEELVOID.
