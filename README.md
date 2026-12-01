# MirthSync Plugin for Mirth Connect

This repository contains Saga-IT's **MirthSync** plugin for [Mirth / NextGen Connect](https://github.com/nextgenhealthcare/connect).  
The plugin embeds the [`mirthsync`](https://github.com/SagaHealthcareIT/mirthsync) CLI so administrators can pull, push, and inspect channel configuration from within the Mirth Administrator UI or directly on the server.

Key capabilities:

- Unified **server and client execution**: run mirthsync either on the Mirth server or locally inside the Administrator UI.
- **Session-aware authentication**: automatically reuses the current user's `JSESSIONID` when no username/password is provided; tokens/passwords are never persisted.
- **Opinionated presets** for common pull/push and Git actions (both server and client targets) with sane defaults such as `/api/<MIRTH_VERSION>` URLs.
- Built-in **Git helpers** (status, log, diff, etc.) that understand Mirth's constraints (e.g., color disabled, helpful error messages when repos are absent).
- **Signed jars** and packaged dependencies ready for installation (`mirthsync-plugin.zip`).
- **GitHub Actions** workflow to build on every push/PR and publish tagged releases automatically.

---

## Repository Layout

```
├── client/    # Swing UI & Administrator integration
├── server/    # Servlet + REST endpoints invoked by Mirth
├── shared/    # Constants, DTOs, and API interfaces shared by client/server
├── libs/      # Runtime/compile-time dependency stubs (populated by build)
├── certificate/keystore.jks  # Self-signed cert used for jarsigning
├── build.sh   # Orchestrates Maven build, signs jars, assembles plugin zip
└── .github/workflows/build-release.yml  # CI/CD workflow
```

Each Maven module produces one jar (`mirthsync-plugin-{server|shared|client}.jar`) which is bundled and signed during the build.  
External runtime libraries (including mirthsync) are copied to `mirthsync-plugin/libs/` and referenced from `plugin.xml`.

---

## Prerequisites

- **Java 17** (Temurin/Adoptium recommended)
- **Maven 3.9+**
- **Git**
- Access to a Mirth Connect or Open Integration Engine 4.5.2, 4.6.0 or 4.7.0 environment (the exact versions listed in `mirth.plugin.compatible_versions` in `pom.xml`)
- Optional: custom signing certificate/keystore (default self-signed cert lives in `certificate/keystore.jks`; password is `storepass` and alias `selfsigned`)

The plugin depends on [`com.saga-it:mirthsync`](https://clojars.org/com.saga-it/mirthsync), which is published on [Clojars](https://clojars.org) and resolved automatically during the Maven build. The embedded CLI version is pinned in `server/pom.xml` and `client/pom.xml` (currently **3.10.0**); bump both together, and publish that mirthsync release to Clojars first.

---

## Building Locally

```bash
git clone https://github.com/SagaHealthcareIT/mirthsync-plugin.git
cd mirthsync-plugin
./build.sh
```

What the script does:

1. Runs `mvn install package` across the multi-module project.
2. Copies mirthsync + runtime dependencies into `mirthsync-plugin/libs/`.
3. Signs any unsigned shared libs plus the three module jars using `certificate/keystore.jks`.
4. Generates `plugin.xml` via the `mirth-plugin-maven-plugin`.
5. Packages everything into `mirthsync-plugin.zip` in the repo root.

> Note: the script prints repeated `jansi ... is not executable` warnings on GitHub-hosted runners; these are harmless.

---

## Installing into Mirth Connect

1. **Stop** Mirth Connect.
2. Copy `mirthsync-plugin.zip` into `<mirth-install>/custom-plugins/`.
3. **Start** Mirth Connect. The plugin will be extracted and jars validated.
4. Launch the Administrator and navigate to **Settings → MirthSync** to configure.

To upgrade, remove the previous `mirthsync-plugin` directory under `<mirth-install>/custom-plugins/` and drop in the new zip before restarting.

---

## Using the Plugin

From **Settings → MirthSync** inside the Administrator UI:

- **Connection**  
  - Server URL automatically appends `/api/<PlatformUI.SERVER_VERSION>` (e.g., `https://localhost:8443/api/4.5.2`).  
  - Username/password fields are optional; if blank, the servlet injects the current session token.

- **Execution Mode**  
  - *Run on server*: executes mirthsync beans on the Mirth server.  
  - *Run locally*: executes mirthsync inside the Administrator JVM (target directories can be browsed via file chooser).  
  - For Git actions, connection inputs are disabled because they are not required.

- **Presets**  
  - Default presets cover server and client pulls, Git status/log/diff (working tree & staged).  
  - URLs always include the correct `/api/<version>` suffix.  
  - Users can save/delete custom presets; names are shared across all users (via plugin properties).

- **Flags & Toggles**  
  - Includes mirthsync options like `--force`, `--include-configuration-map`, `--git-init`, `--delete-orphaned`, etc.  
  - Deploy after push: “Deploy channels after push” (`--deploy`), “Deploy all together” (`--deploy-all`), “Deploy only changed channels” (`--deploy-changed`, mirthsync 3.7.0+) and, with it, “Also deploy new channels” (`--deploy-new`).  
  - “Sort unordered collections” (on by default, mirthsync 3.8.0+): on pull, sorts collections Mirth stores in no fixed order (code template context types, library/alert channel IDs, the configuration map, etc.) so pulled XML stays stable and diffs stay clean. Uncheck it to keep the server's order (`--no-sort-unordered`). Expect a one-time commit that only reorders elements the first time you pull with “Force overwrite” checked after upgrading; without it, a pull does not overwrite existing files.  
  - “Allow interactive prompts” is currently disabled with a tooltip (“Currently unsupported”).

- **Upgrading to plugin 0.0.8 (mirthsync 3.10.0)**  
  - mirthsync 3.10.0 writes the JavaScript of a Database Reader or Database Writer to its own `.js` file, as it already does for JavaScript Reader and Writer scripts. After upgrading, run one pull with “Force overwrite” checked in each target directory and commit the result. Without “Force overwrite”, the pull writes the new `.js` files but keeps the existing channel XML, which still holds the script, so a push ignores edits to the new files.
  - The same pull can change XML files that hold an emoji or another character above U+FFFF: the character is now written as itself, where earlier versions wrote a reference such as `&#128512;`.
  - “Deploy all together” (`--deploy-all`) now deploys only the channels the push sent. Earlier versions deployed every channel on the server, even with “Restrict to path” set.
  - See the [3.10.0 changelog](https://github.com/SagaHealthcareIT/mirthsync#3100) in the mirthsync README for the full list.

- **Upgrading to plugin 0.0.7 (mirthsync 3.9.0)**  
  - mirthsync 3.9.0 changes some file and folder names so that a target directory works on Windows. `%`, `" * : < > ? |` and control characters are percent encoded (for example `:` becomes `%3A`), trailing dots and spaces are encoded, Windows device names such as `AUX` have their last character encoded, and names longer than 240 bytes are shortened with a hash. Other names are unchanged. See [Upgrading to 3.9.0](https://github.com/SagaHealthcareIT/mirthsync#upgrading-to-390) in the mirthsync README.
  - Upgrade everyone who works on the same target directory or Git repository together, including CLI and VS Code extension users.
  - In each target directory, push any changes made with the older plugin first. Then run one pull with “Force overwrite” and “Delete orphaned files on pull” both checked, “Restrict to path” empty and “Skip disabled channels” unchecked. Review the result and commit it.
    - Without “Delete orphaned files on pull”, the old files stay next to the new ones. Without “Force overwrite”, existing XML is kept, so a renamed channel, group, template, library or alert gets a second XML file and the next push uploads both.
    - With a restrict path or with disabled channels skipped, the orphan cleanup still deletes the old files of the items it skipped but does not write their new ones.
  - Update “Restrict to path” values (the saved setting and any presets) that name an affected item to the new names. It now takes only the item it names, and mirthsync warns in the output when it matches nothing.

- **Git Metadata & Commands**  
  - Git author/email pre-filled from the current Mirth user and cannot be toggled read-only (per design).  
  - Git command field supports arbitrary sub-commands (e.g., `diff --cached`, `log -n 5`). Color/pager flags are automatically suppressed.

- **Output Panel**  
  - ANSI escape codes and non-XML-safe characters are stripped to keep Mirth’s serializer happy.  
  - Git-style syntax highlighting is applied (adds/removes/hunks/headers), and you can pop the output into a detached window.  
  - Session tokens/passwords are redacted everywhere.

---

## Continuous Integration / Releases

- `.github/workflows/build-release.yml` builds on every push and pull request targeting `main`.
- On tagged pushes matching `v*`, the workflow:
  - Rebuilds the plugin using `build.sh`
  - Uploads `mirthsync-plugin.zip` and a SHA-256 checksum
  - Publishes both assets to the GitHub Release associated with the tag

To cut a release:

```bash
git tag v1.0.0
git push origin v1.0.0
```

The GitHub Action will attach the installable zip to that release automatically.

---

## Development Notes

- Maven property `mirth.plugin.path` (default `mirthsync-plugin`) defines the staging folder for assembled artifacts.
- The build script signs jars with the self-signed keystore in `certificate/` for local development. Official release signing is handled externally after the CI build.
- When adding dependencies that must ship with the plugin (e.g., new clojure libs), drop them into `libs/runtime/{client|shared}` so the build script can bundle and sign them.
- Remember that Mirth’s Jersey stack serializes via XStream/MOXy. Avoid immutable Java collections or custom DTOs unless you register converters; we stick to primitives and `ArrayList`/`LinkedHashMap`.

---

## About & Commercial Support

The MirthSync plugin is built and maintained by [Saga IT, LLC](https://saga-it.com). For hands-on help:

- [Mirth Connect consulting & development](https://saga-it.com/services/mirth-connect)
- [Open Integration Engine (OIE) services](https://saga-it.com/services/open-integration-engine)
- [mirthsync CLI](https://github.com/SagaHealthcareIT/mirthsync) and the [VS Code extension](https://saga-it.com/products/mirthsync-vscode)

---

## Contributing

Issues and pull requests are welcome!  
When submitting changes:

1. Run `./build.sh` and ensure `mirthsync-plugin.zip` is produced without errors.
2. Include details on how the change impacts the client/server modules.
3. If applicable, update this README, presets, or build/release automation.

For significant features, open an issue first so we can align on expectations.  
Thanks for helping improve the MirthSync plugin!
