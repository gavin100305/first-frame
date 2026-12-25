# First Frame

A web animation skill for coding agents. Pick a piece of the page people will recognize, build it in the opening shot, and move it into place.

In Rowgrain, six squares assemble into the logo. The name unfolds beside the symbol and holds at center long enough to read. The whole wordmark moves to its home in the header and the background lights up from that corner. A photo portfolio might instead develop its hero image in a mask that contracts to the final crop.

## Install

Run this in your website project with the [skills CLI](https://skills.sh/docs/cli).

```sh
npx skills add gavin100305/first-frame --skill first-frame
```

Choose your coding agent when prompted. To target one directly, add `--agent codex` or `--agent claude-code`. Start a fresh session in the project so it can discover the skill.

If you already have a local copy, replace `gavin100305/first-frame` with the path to the folder containing this README.

For a Codex-only installation without the CLI, copy the entire [skills/first-frame](skills/first-frame) folder to `$CODEX_HOME/skills/first-frame` or, if CODEX_HOME is unset, `~/.codex/skills/first-frame`. Keep the references and the agents directory alongside SKILL.md. One installation per agent is enough.

## Try it

In Codex, use the skill by name.

> Use $first-frame to give my homepage a skippable entrance. Build the symbol from my existing logo, reveal the name beside it, then move the pair into the header. Preserve the current layout. Test it on mobile and desktop.

In another agent, select `first-frame` using its skill menu or ask it to use the First Frame skill. To steer the design, name the element you want to follow.

> Start with the actual waveform from the player. Let the playhead draw it, then settle it into the player. Keep playback paused until I press Play.

The agent edits the target project. The skill adds no runtime package of its own. Check the transition with motion enabled, skip it midway, then try the main action. With reduced motion enabled you should go straight to the usable page.

## Inside

- [Skill instructions](skills/first-frame/SKILL.md) guide design and implementation.
- [Direction examples](skills/first-frame/references/direction.md) cover brand marks, images, and live product scenes.
- [Implementation notes](skills/first-frame/references/implementation.md) include browser animation code and cleanup guidance.
- [Browser checks](skills/first-frame/references/checks.md) cover the opening, interruption, and final layout.

Created by [Gavin Soares](https://github.com/gavin100305).
