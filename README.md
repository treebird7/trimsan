# trimsan

Run a noisy command, strip the scrollback, keep the signal.

Wraps any command and collapses `\r`-redrawn progress bars (`git clone`,
package installs, etc.) down to their final state, and drops consecutive
duplicate lines. No config, no daemon, no telemetry — one bash script.

## Usage

```bash
trimsan git clone --progress https://github.com/some/repo.git
trimsan npm ci
trimsan <any command>
```

Exit code is preserved from the wrapped command.

## Install

As a plain script:

```bash
cp bin/trimsan ~/bin/trimsan   # or anywhere on your PATH
chmod +x ~/bin/trimsan
```

As a CLI, via [Bun](https://bun.sh):

```bash
bun link          # from a clone of this repo, for local dev
# or, once published: bun add -g trimsan
```

## Note

Most modern CLIs (git, npm, docker, pip, wget's default mode, gradle,
vercel...) check `isatty()` and suppress `\r`-progress output entirely when
stdout is piped — which it always is for an agent's shell tool. trimsan only
helps when a command is actually forced into progress-bar mode (e.g.
`git clone --progress`, `wget --progress=bar:force`); it's a no-op otherwise.
