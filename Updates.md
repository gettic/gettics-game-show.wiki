# Updates

## The hub

There are two ways:

- **Online:** in the host page's **Hub** section, tap "Check for updates" (tap twice). It gets the newest release. It
  needs a LAN cable with internet.
- **USB stick:** put `gsb-hub-<version>.tar.gz` and its `.sig` file from the
  [latest release](https://github.com/gettic/gettics-game-show/releases/latest) on a stick and plug it into the hub.

What happens:

- If a new version fails to start, the hub goes back to the previous one by itself.
- Quizzes are never touched.
- When a release brings new hub radio firmware, the radio is updated too.

## The buzzers

The buzzer firmware can take updates over Wi-Fi, but the hub has no button to send them yet. Until then, update a
buzzer by [flashing](Flashing) it from the browser. Afterwards, pair it again from the host page.

## Signing

Only updates signed by the project are accepted.

- One signing key signs the hub updates and the buzzer firmware.
- Its public half is in [`hub/pi/keys/`](https://github.com/gettic/gettics-game-show/tree/main/hub/pi/keys). The
  private key is kept only as a GitHub secret.
- The release files are built and signed by GitHub Actions from the repository
  ([release.yml](https://github.com/gettic/gettics-game-show/blob/main/.github/workflows/release.yml)).
- `SHA256SUMS.txt` in each release has the checksums of all the files.
