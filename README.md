# NULL_ROOM 3D

Independent web-preview and deployment controller for the 3D version of NULL_ROOM.

- Private source of truth: `elizuchith362-create/NULL_ROOM` → `release/3d-latest`
- Dedicated public deployment repository: this repository
- The other AI's `NULL_ROOM-public` repository is not modified.
- Source code and 3D assets remain in the private repository; this repository checks out the source during CI and publishes only the tested Godot Web export to GitHub Pages.

## One-time setup

### 1. Create a fine-grained GitHub token

Create a fine-grained personal access token for your account with:
- Repository access: **Only select repositories** → `NULL_ROOM`
- Repository permissions: **Contents: Read-only**

Do not paste the token into ChatGPT or commit it to a file.

### 2. Add it as an Actions secret

In this repository, open **Settings → Secrets and variables → Actions → New repository secret**.

- Name: `NULL_ROOM_SOURCE_READ_TOKEN`
- Secret: the fine-grained token created above

### 3. Enable GitHub Pages

Open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions** (if it has not already been enabled automatically).

### 4. Run the first deployment

Open **Actions → NULL ROOM 3D Regression Tests and Pages Deploy → Run workflow** and select branch `release/3d-latest`.

The workflow checks out the private 3D source, runs Godot smoke tests and the browser regression suite, exports the Web build, and deploys only when all required tests pass.

## Preview address

`https://elizuchith362-create.github.io/NULL_ROOM-3D/`

The address becomes available after the first successful Pages deployment.
