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

## Why not jfrog/boost

[boost](https://github.com/jfrog/boost) does this too, with more polish
(caching, OTel tracing, a curated tool list). But it's a closed-source
binary gated behind a preview EULA, and only actively filters 7 specific
tools — `git` and modern `npm` weren't among them when we benchmarked it,
so it added process overhead with zero compression on both. trimsan is
generic: it collapses `\r` spam from *any* command, no tool list required.

If boost's curated filters (caching, structured tracing) matter more to you
than being generic and auditable, use boost instead.
