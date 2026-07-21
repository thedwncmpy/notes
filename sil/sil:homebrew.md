[TOC]

---

# Homebrew Study Guide for `ns.rb`

This note explains the background you need to understand and maintain `ns.rb`, plus the practical workflow for stable releases, `--HEAD`, taps, and local CLI development.

## 1. Core Concepts

### Formula

A formula is a Ruby file that tells Homebrew how to fetch, install, and test a CLI, library, or source-based package.

Your `ns.rb` file is a formula.

### Cask

A cask is a Ruby file that tells Homebrew how to install a prebuilt macOS artifact such as:

- `.app`
- `.pkg`
- `.dmg`
- `.zip`

Use casks mainly for GUI apps or vendor installers, not for a shell CLI like `ns`.

### Tap

A tap is a Git repository or local directory that contains formulae, casks, or custom `brew` commands.

Examples:

- `homebrew/core`
- `homebrew/cask`
- `yourname/homebrew-tap`

For your own CLI, a custom tap is the normal distribution path.

Formulae and taps are commonly used together:

- tap = the repository that stores the package definitions
- formula = the specific package definition inside that repository

Example:

- `my/tap` is the tap
- `ns` is the formula inside that tap
- `brew install my/tap/ns` means "install the `ns` formula from the `my/tap` tap"

### Upstream

In Homebrew, `upstream` means the original project source that the formula tracks.

For `ns.rb`, there are two possible upstream sources:

- stable upstream: the GitHub release tarball declared in `url`
- HEAD upstream: the Git repo and branch declared in `head`

### Package Definitions

"Package definitions" means the Homebrew metadata that describes how a package should be installed.

For formulae, the package definition is usually the formula file itself, for example `ns.rb`.

A formula definition includes things like:

- package name
- download URL
- checksum
- dependencies
- install steps
- test steps

## 2. Homebrew Install Mental Model

For a formula install, Homebrew usually does this:

1. Reads the formula.

2. Fetches the source from `url` or `head`.

3. Verifies the checksum for stable tarballs.

4. Stages the source in a temporary build directory.

5. Runs the formula’s `install` method.

6. Copies files into a versioned keg in the Cellar.

7. Symlinks user-facing files like executables into the Homebrew prefix.

Important paths:

- `$(brew --prefix)`: Homebrew prefix, usually `/opt/homebrew` on Apple Silicon
- `$(brew --cellar)`: versioned installs live here
- `$(brew --prefix)/bin`: user-facing symlinks usually land here
- `$(brew --prefix)/opt/<name>`: symlink to the active installed version

Key point: Homebrew does not run your repo in-place. It stages a fresh copy of the source and installs from that staged copy.

Checksum verification means Homebrew computes the downloaded file's SHA-256 hash and compares it to the `sha256` declared in the formula. If they match, Homebrew knows the archive is exactly the file the formula expected. If they do not match, Homebrew stops. This is an integrity check for corruption or tampering, not decryption or encryption.

Staging the source in a temporary build directory does not necessarily mean compiling code. For a script-based CLI like `ns`, it mostly means Homebrew creates a clean temporary workspace, unpacks the source there, and runs the formula's install logic against that staged copy before installing the result into the Cellar.

For `ns`, that staging step is mainly used to:

- unpack the tarball or clone the HEAD repo
- rewrite the launcher
- copy files into Homebrew's install layout

The `$(brew --prefix)/opt/<name>` path is a stable symlink to the currently active installed version in the Cellar. It points to the installed package files, not to your source repo checkout. Example:

- `$(brew --cellar)/ns/0.1.19` = actual installed files
- `$(brew --prefix)/opt/ns` = stable alias pointing to that active installed version

## 3. Stable vs `--HEAD`

### Stable

Stable installs use the formula’s `url` and `sha256`.

That means:

- installs are release-based
- the formula points to a specific release archive
- upgrading stable requires the formula to be updated to a newer release

### `--HEAD`

HEAD installs use the formula’s `head` stanza.

That means:

- installs are commit-based
- Homebrew installs from the latest commit on the tracked branch
- this is for unreleased committed code, not uncommitted local edits

For `ns.rb`, the `head` source is:

```ruby
head "https://github.com/thedwncmpy/notion-cli.git", branch: "main"
```

So:

- `brew install ns` uses the stable release tarball
- `brew install --HEAD ns` uses the latest commit on `main`

## 4. What `livecheck` Does

`livecheck` is mainly for version detection, especially the stable release path.

In `ns.rb`:

```ruby
livecheck do
  url :stable
  strategy :github_latest
end
```

This means:

- check the stable source
- look for the latest GitHub release
- compare that with the stable version the formula currently points to

Best mental model:

- `livecheck` is mostly for stable release tracking
- it helps detect when the formula is behind the latest upstream release
- it is not the main mechanism for updating `--HEAD` installs

HEAD freshness is handled separately by Homebrew’s built-in behavior for formulas with a `head` stanza.

## 5. Formula Name vs Installed Command

The formula name and the command name are often the same, but they do not have to be.

- formula name = Homebrew package name
- installed command name = whatever the formula installs into `bin`

For `ns.rb`:

- formula name: `ns`
- installed command: `ns`

because the formula installs the launcher into Homebrew's `bin` as `ns`.

If a formula instead did something like:

```ruby
bin.install rewritten => "edwin"
```

then users would still install the Homebrew package as `ns`, but they would run the command as:

```bash
edwin
```

## 6. What `ns.rb` Is Doing

Open `ns.rb` while reading this section.

### Metadata

The top of the file defines:

- package name
- description
- homepage
- stable tarball URL
- tarball checksum
- license
- HEAD Git source

This establishes both the stable install source and the HEAD install source.

### Dependencies

The formula declares:

```ruby
depends_on "jq"
depends_on "python@3.12"
```

These are runtime dependencies that Homebrew installs first if needed.

### Install logic

The key work happens in `install`.

#### Step 1: install internal files into `libexec`

```ruby
libexec.install "lib"
```

This copies the `lib` directory into Homebrew’s private install area for the formula.

Why `libexec`:

- it is meant for internal helper files
- it keeps those files out of the global PATH

#### Step 2: rewrite the launcher for Homebrew’s install layout

The formula:

- replaces `**NS_VERSION**` in `lib/common.zsh`
- reads `bin/ns`
- rewrites repo-relative paths like `../lib/...`
- points them at the installed copy under `#{libexec}`

This is necessary because your repo layout and your Homebrew-installed layout are different.

#### Step 3: install the rewritten launcher

The formula writes a new staged file and installs it as `ns` in Homebrew’s `bin`.

That avoids overwriting the original staged `bin/ns` file.

### `caveats`

The `caveats` block prints post-install instructions. Here it explains how to enable shell completion.

### `test`

The `test do` block runs a simple smoke test:

- it runs `ns help`
- it checks for expected output

This verifies that the installed binary works in Homebrew’s test environment.

## 7. What Happens in the Background

### During a formula install

Background sequence:

1. Homebrew loads the formula DSL.

2. It fetches the source from `url` or `head`.

3. It stages the source in a temporary build directory.

4. It runs `install`.

5. It installs files into the Cellar.

6. It symlinks the public executable into the prefix.

7. It records install metadata.

For `ns`, the important detail is that the formula adapts the repo layout into a Homebrew-installed layout.

### During a tap install

Background sequence:

1. Homebrew resolves the tap.

2. It loads the formula from that tap.

3. It evaluates the formula.

4. It installs it like any other formula.

For local formula development, Homebrew may use API metadata by default, so you may need:

```bash
HOMEBREW_NO_INSTALL_FROM_API=1
```

Tap resolution is not literally "search all taps on disk in order like `PATH`", but that is still a useful mental model. In current Homebrew, formula resolution can involve both local tap checkouts and API metadata. If a formula name is unique, `brew install ns` or `brew upgrade ns` will usually resolve correctly. If you want to be explicit or avoid ambiguity, use the fully qualified name like `my/tap/ns`.

### During a cask install

Background sequence:

1. Homebrew reads the cask DSL.

2. It downloads the vendor artifact such as a `.dmg` or `.pkg`.

3. It verifies the checksum if specified.

4. It mounts or extracts the artifact.

5. It copies or runs the declared installer artifacts.

This is more artifact-oriented than formula installs.

## 8. How Stable Upgrades Work

If upstream publishes a new stable release, Homebrew cannot install it until the formula is updated to point at that release.

Stable release flow:

1. Upstream publishes a new release.

2. The formula is updated with the new `url` and `sha256`.

3. You refresh Homebrew metadata.

4. You upgrade the package.

Typical commands:

```bash
brew update
brew upgrade ns
```

Important distinction:

- `brew livecheck ns` can tell you a newer upstream release exists
- `brew upgrade ns` can only install it after the formula itself has been updated

## 9. How `--HEAD` Upgrades Work

If `ns` was installed with `--HEAD` and new commits are pushed to `main`, use:

```bash
brew upgrade --fetch-HEAD ns
```

Useful related commands:

```bash
brew outdated --fetch-HEAD ns
brew reinstall --HEAD ns
```

Key point:

- `--fetch-HEAD` tells Homebrew to check the upstream Git repo for newer commits
- this updates to the latest commit on the tracked `head` branch
- this does not use your uncommitted local repo changes

## 10. How Custom Tap Upgrades Work

For a custom tap, the formula inside the tap must be updated first.

Then the usual user flow is:

```bash
brew update
brew upgrade my/tap/ns
```

What happens:

- `brew update` refreshes the tap and formula definitions locally
- `brew upgrade my/tap/ns` installs the newer version if the updated tap points to it

If your custom tap is already installed and `ns` is the only formula with that name, `brew upgrade ns` will usually resolve to that formula correctly. Use `brew upgrade my/tap/ns` when you want to be explicit or avoid ambiguity.

## 11. What `brew update` Does

`brew update` refreshes Homebrew’s view of available package definitions. It does not upgrade installed packages by itself.

High-level effects:

- updates Homebrew itself
- updates taps
- fetches the latest formula and cask definitions
- performs any needed internal migrations

What it does not do:

- it does not upgrade installed packages by itself
- it does not reinstall your formulae by itself

`brew upgrade` is the command that installs newer versions of already-installed packages when the current formula or cask definitions say a newer version is available.

Normal pattern:

```bash
brew update
brew upgrade
```

or for one package:

```bash
brew update
brew upgrade my/tap/ns
```

## 12. Local Development Workflow for `ns`

### If you are developing the CLI itself

Use the repo directly:

```bash
./bin/ns
```

or put the repo `bin` directory first in `PATH`:

```bash
export PATH="/path/to/notion-cli/bin:$PATH"
```

This gives you immediate access to your latest local code, including uncommitted changes.

### If you are testing packaging behavior

Use Homebrew:

```bash
HOMEBREW_NO_INSTALL_FROM_API=1 brew reinstall --build-from-source --verbose ./ns.rb
brew test ns
```

If you want to validate unreleased committed code from `main`:

```bash
HOMEBREW_NO_INSTALL_FROM_API=1 brew reinstall --HEAD --build-from-source --verbose ./ns.rb
brew test ns
```

Rule of thumb:

- local app development: run from the repo
- packaging validation: reinstall through Homebrew
- latest committed unreleased code: use `--HEAD`

## 13. Codex CLI Quarantine Note

If a downloaded CLI binary gets the macOS `com.apple.quarantine` extended attribute, macOS may show a first-run trust popup even though the tool was installed through Homebrew.

You can inspect the installed binary with:

```bash
which codex
xattr "$(which codex)"
```

If you see `com.apple.quarantine`, you can remove it from the actual binary with:

```bash
xattr -d com.apple.quarantine "$(realpath "$(which codex)")"
```

This does:

- remove the quarantine attribute from that specific installed file
- stop the macOS trust popup for that binary in normal cases
- help when launching the CLI over SSH, where you cannot easily click a GUI prompt

This does not:

- change the binary contents
- mark future downloaded versions as trusted automatically

A later upgrade can install a new file that gets the quarantine attribute again, so you may need to repeat this after upgrading the CLI.

## 14. Practical Commands

```bash
# refresh Homebrew metadata
brew update

# install stable
brew install ns

# install HEAD
brew install --HEAD ns

# upgrade stable
brew upgrade ns

# upgrade HEAD
brew upgrade --fetch-HEAD ns

# reinstall from local formula
brew reinstall ./ns.rb

# reinstall local formula from HEAD source
brew reinstall --HEAD ./ns.rb

# test formula
brew test ns

# inspect install
brew info ns
brew list ns
which ns
```

## 15. Main Takeaways

- `ns.rb` is a formula, not a cask.
- The formula converts your repo layout into a Homebrew-installed layout.
- `livecheck` is mainly about stable release tracking.
- Stable upgrades depend on the formula being updated to a newer release.
- HEAD upgrades depend on newer commits existing on the tracked branch.
- For active CLI development, use the repo directly instead of Homebrew.

## 16. References

- Homebrew Formula Cookbook: https://docs.brew.sh/Formula-Cookbook
- Homebrew Tap docs: https://docs.brew.sh/How-to-Create-and-Maintain-a-Tap
- Homebrew Cask Cookbook: https://docs.brew.sh/Cask-Cookbook
- Homebrew Manpage: https://docs.brew.sh/Manpage
