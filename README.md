# RoamRun install and launch, or OTA publish (Bitrise Step)

A Bitrise Step that installs an `.ipa` on your iPhone or iPad and launches it, from a build, over
Tailscale, with [roamrunctl](https://github.com/mh-mobile/RoamRun/tree/main/Rust/roamrunctl). The
device stays where it is (at home, at the office); the build reaches it through your tailnet. Or
it puts the `.ipa` on the OTA page of a Mac running [RoamRun](https://github.com/mh-mobile/RoamRun),
from which your devices install it.

The Step joins the tailnet itself (Bitrise's Step Library had no Tailscale Step when this was
written). It installs Tailscale with Homebrew, runs it in userspace (no root, nothing changed in the
build machine's network settings) and gives roamrunctl Tailscale's HTTP proxy into the tailnet
(`ROAMRUNCTL_PROXY`, roamrunctl 0.10.0 or later). Then it does one of three things. The first
two are as [RoamRun's CI guide](https://github.com/mh-mobile/RoamRun/blob/main/docs/ci.md)
describes them:

- **`roamrun_key`**: roamrunctl runs on the build machine, with the device's pairing from a Secret.
  Nothing of yours runs while the build does.
- **`relay_address`**: a machine of yours runs `roamrunctl mcp --http` and keeps the device's key;
  the build sends it the `.ipa`, and the relay installs and launches.
- **`ota_server`**: a Mac of yours running RoamRun puts the `.ipa` on its OTA page, through the
  Mac's OTA server, as [RoamRun's OTA guide](https://github.com/mh-mobile/RoamRun/blob/main/docs/ota.md#from-a-ci-job)
  describes it. The build operates no device. See [To the OTA page](#to-the-ota-page).

It runs on macOS stacks with macOS 15 or later only: Homebrew's Tailscale had ready-built packages
for macOS 15 and later when this was written, and the Step stops on an older macOS (Bitrise's stack
reports list each stack's macOS; the stacks with Xcode 16.3 and later had macOS 15 or later).

## Usage

The Step isn't in Bitrise's Step Library: add it in `bitrise.yml` (the Workflow Editor's YAML view),
by its git URL and tag. After Xcode Archive & Export, with the key on the build machine:

```yaml
- xcode-archive@6:
    inputs:
      - distribution_method: development
      - automatic_code_signing: api-key
- git::https://github.com/mh-mobile/bitrise-step-roamrun.git@1.5.0:
    inputs:
      - tailscale_auth_key: $TS_AUTHKEY
      - roamrun_key: $ROAMRUN_KEY
```

Through a relay, after the same Xcode Archive & Export:

```yaml
- git::https://github.com/mh-mobile/bitrise-step-roamrun.git@1.5.0:
    inputs:
      - tailscale_auth_key: $TS_AUTHKEY
      - relay_address: 100.x.y.z:9090
      - relay_token: $RELAY_TOKEN
      - device_name: phone
```

`ipa_path` defaults to `$BITRISE_IPA_PATH`, which Xcode Archive & Export sets when it runs before
this Step.

## What to prepare

- **The device**: an iPhone or iPad with iOS/iPadOS 27 or later, Developer Mode on, Tailscale on it
  and signed in to your tailnet, on Wi‑Fi (a device on cellular alone doesn't accept these
  connections), and unlocked once since it started.
- **The `.ipa`**, signed with a development profile that lists the device (ad hoc wasn't tried): the device in
  your team's device list, and code signing set up on Bitrise for Xcode Archive & Export. The runs
  below used an App Store Connect API key (a paid Apple Developer Program team) and the Apple
  Development certificate; [RoamRun's Bitrise page](https://github.com/mh-mobile/RoamRun/blob/main/docs/bitrise.md)
  (from RoamRun 0.10.0) says where each goes.
- **A Tailscale auth key** (admin console › Settings › Keys; an OAuth client wasn't tried): Reusable,
  Ephemeral, a tag such as `tag:ci`, and a short expiry (90 days at most; when it has expired,
  `tailscale up` fails and the Step with it: make a new one). Your policy's `tagOwners` has to name
  the tag: [the CI guide](https://github.com/mh-mobile/RoamRun/blob/main/docs/ci.md#tailscale-a-tag-and-an-oauth-client)
  shows the lines (its OAuth client is for GitHub Actions; here the auth key takes its place).
- **Your tailnet's policy**: one that allows everything needs nothing more; the runs below used
  one. A narrowed one has to let the tag reach, with `relay_address`, the relay's one port; with
  `ota_server`, the OTA server's one port; with
  `roamrun_key`, the device on TCP: its pairing port (one of 49152–49167) and a tunnel port the
  device names anew each time, with no range known, so in effect any TCP port. A narrowed policy
  wasn't tried.
- **The device's key** (for `roamrun_key`), made once beside the device; after that, nothing of it
  needs to run:
  - on a Mac with [RoamRun](https://github.com/mh-mobile/RoamRun) that the device is paired with:
    `roamrun key create <device> key.json --as ci`;
  - or on any machine on the device's Wi‑Fi with
    [roamrunctl](https://github.com/mh-mobile/RoamRun/tree/main/Rust/roamrunctl#install):
    `roamrunctl pair control --to <the device's Tailscale name> --as ci`, which saves it where
    roamrunctl keeps devices (`~/.config/roamrunctl/devices/` on macOS and Linux).

  Either asks you to pick the name under Settings › Privacy & Security › Developer Mode on the
  device and enter the code shown. [The CI guide](https://github.com/mh-mobile/RoamRun/blob/main/docs/ci.md#a-pairing-for-ci)
  has the details.
- **Or a relay** (for `relay_address`): roamrunctl 0.9.0 or later on a machine of yours, running
  `roamrunctl mcp --http <port> --allow tag:ci --token-file <file> --allow-install <device>`, as
  [the CI guide](https://github.com/mh-mobile/RoamRun/blob/main/docs/ci.md#on-the-relay) sets it up.
- **Bitrise Secrets** (the app's Workflow Editor › Secrets, "Expose for Pull Requests" off):
  `TS_AUTHKEY`, and `ROAMRUN_KEY` (the key file pasted whole), `RELAY_TOKEN` or `OTA_TOKEN`. These
  inputs take Secrets only. The relay's address and the device's name needn't be Secrets: Bitrise
  hides every occurrence of a Secret's value in the log, and in the runs below a device named
  `relay`, kept as a Secret, put `[REDACTED]` into roamrunctl's messages wherever the word appeared.

One device takes one install at a time: they aren't coordinated, and a relay refuses a second one
while the first runs. Keep builds that install on one device from running at the same time (the
Hobby plan used below allows one concurrent build, by its Plan & Billing page; other ways weren't
looked into).

## To the OTA page

With `ota_server`, the Step runs `roamrunctl ota <ipa> --server <ota_server>` (roamrunctl 0.12.0 or
later), with `ota_server_token` as its token. The build goes on the OTA page of a Mac running
RoamRun, and the devices install it from there. It ran with the Bitrise CLI on a Mac, not on bitrise.io
(see What was tried).

```yaml
- xcode-archive@6:
    inputs:
      - distribution_method: ad-hoc
      - automatic_code_signing: api-key
- git::https://github.com/mh-mobile/bitrise-step-roamrun.git@1.5.0:
    inputs:
      - tailscale_auth_key: $TS_AUTHKEY
      - ota_server: 100.x.y.z:9091
      - ota_server_token: $OTA_TOKEN
      - ipa_path: $BITRISE_IPA_PATH
```

What it needs, as [RoamRun's OTA guide](https://github.com/mh-mobile/RoamRun/blob/main/docs/ota.md#from-a-ci-job)
says:

- **The `.ipa`**, exported `ad-hoc` (Release Testing) with a profile that lists the devices, or
  `enterprise`. The Mac's OTA server refuses a development build.
- **On the Mac**: the RoamRun app (0.12.0 or later) running, since it serves the page; MagicDNS and
  HTTPS certificates turned on in your tailnet; and the OTA server, kept running beside it, with a
  token of its own (not a relay's):

  ```sh
  (umask 077 && mkdir -p ~/.config/roamrun && openssl rand -hex 32 > ~/.config/roamrun/ota-token)
  roamrun mcp --http 9091 --allow tag:ci --allow-ota --token-file ~/.config/roamrun/ota-token
  ```

  `ota_server` is the address it prints as it starts, with the port. The token file's content goes
  into the Secret `OTA_TOKEN`.
- **Your tailnet's policy** has to let the tag reach the OTA server's port.
- **One publishing build at a time.** The server keeps one upload: another build's upload, starting
  before this one's `ota` call, replaces it. roamrunctl sends its own again once; builds that overlap
  more than that can fail.

The Step passes when the build is stored. The page shows it within about 30 seconds while the
RoamRun app runs. `replace: "yes"` adds `--replace` (the builds the page lists under the same
version and build number are dropped), and `install_timeout` is given as `--timeout`.

## Who can operate the device

Whoever can start a build, or push to a branch that builds, can read the Secrets (a Script Step can
print any of them):

- the auth key joins your tailnet as the tag, and reaches whatever your policy lets the tag reach
  (with a policy that allows everything, every machine of yours), until it is revoked in the admin
  console or expires;
- with the device's key, they can see and operate the device until its entry is removed from the
  device's Developer Mode list (the `--as` name for `roamrun key create`; for `roamrunctl pair
  control`, the Tailscale name of the machine that made it);
- with the relay's token, they can use the relay's tools on the device while the relay runs; stop
  it, or restart it with a new token, to take that back;
- with the OTA server's token, they can put builds on the OTA page while the server runs, and do
  nothing else there.

Bitrise gives a pull request's build no Secrets unless they are exposed to pull requests; with them
empty, the Step stops and says so. Exposing them gives whoever can open a pull request the same, and each
pull request's build joins your tailnet.

## Inputs

| Input | |
|---|---|
| `tailscale_auth_key` | The auth key, a Secret. Required. |
| `roamrun_key` | The device's pairing, a Secret: a file `roamrun key create` wrote, or one `roamrunctl pair control` saved. Give this or `relay_address`. |
| `relay_address` | The relay's address and port, as `roamrunctl mcp --http` printed them. Give this or `roamrun_key`. |
| `relay_token` | With `relay_address`, the relay's token, a Secret (required). |
| `device_name` | With `relay_address`, the device as the relay names it (required). With `roamrun_key`, any name for it on the build machine (default `device`). |
| `ipa_path` | The `.ipa` to install (with `ota_server`, to publish). Default `$BITRISE_IPA_PATH`. Leave it empty to launch `bundle_id` without installing. |
| `bundle_id` | The app to launch. Leave it empty to launch the app the `.ipa` holds. |
| `launch_app` | `no` to install without launching. Default `yes`. (With no `.ipa`, `bundle_id` is launched whatever this says.) |
| `install_timeout` | With `relay_address`, the most seconds to wait for the install. By default, what the relay gives the upload and the install, and a minute more. With `ota_server`, roamrunctl's `--timeout` for publishing; by default, roamrunctl's. |
| `ota_server` | The Mac's OTA server address and port. Give it alone, without `roamrun_key`, `relay_address`, `relay_token`, `device_name` and `bundle_id`. `launch_app` isn't used with it. |
| `ota_server_token` | With `ota_server`, its token, a Secret (required). |
| `replace` | With `ota_server`, `yes` to drop the builds the page lists under the same version and build number. Default `no`. |
| `roamrunctl_version` | The roamrunctl release to download. Default `0.15.0`; 0.10.0 or later, and with `ota_server`, 0.12.0 or later. |
| `roamrunctl_path` | A roamrunctl to use instead of downloading one, such as a build not released yet. |

## What it does

1. Checks the inputs and the machine, and stops with a message before anything is downloaded or
   started.
2. Downloads roamrunctl for the machine from RoamRun's release, checks it against the release's
   `roamrunctl-SHA256SUMS`, and unpacks it into a folder of its own under `/tmp`.
3. `brew install tailscale`, then `tailscaled --tun=userspace-networking
   --outbound-http-proxy-listen=127.0.0.1:0` with its state in that folder, and `tailscale up` with the
   auth key from a file there (not on the command line), as `bitrise-<build number>`, without
   Tailscale's DNS. roamrunctl gets the proxy's port as `ROAMRUNCTL_PROXY`.
4. With `roamrun_key`: `roamrunctl key import -` reads the key from standard input into that folder.
   Then `roamrunctl install … --launch` (or `install`, or `launch`).
   With `relay_address`: `roamrunctl install … --relay <relay> --launch`.
   With `ota_server`: `roamrunctl ota <ipa> --server <ota_server>`, with the token in
   `ROAMRUNCTL_TOKEN`.
5. Logs out of Tailscale, stops tailscaled and removes the folder, whether the Step passed or not.

Nothing is passed on to later Steps. If Bitrise stops the Step for its timeout or for no output,
the Bitrise CLI kills it, and step 5 doesn't run (not tried): on bitrise.io the machine is
discarded, and Tailscale removes an ephemeral machine some time after it goes offline; with the
Bitrise CLI on a Mac of your own, stop the `tailscaled` left running and remove the `/tmp/rr.*`
folder.

## What was tried

On 2026-10-24 (UTC), on bitrise.io (Hobby plan; stack Xcode 27.1, machine M2 Pro Medium), with this
Step at its first commit on `main` and roamrunctl 0.10.0 built from RoamRun's `release/0.10.0`
(given as `roamrunctl_path`: 0.10.0 wasn't released yet), from a private repository, on an iPhone
15 Pro (iOS 27.0) at home, unlocked; the auth key Reusable, Ephemeral, `tag:ci`, on a tailnet whose
policy allowed everything; a minimal SwiftUI app, development-signed:

| Workflow | Result |
|---|---|
| `roamrun_key` (a file `roamrun key create` wrote), an `.ipa` (21 KB) signed on a Mac and committed | installed and launched; the Step took 26 s |
| `relay_address` (a MacBook Pro, Homebrew roamrunctl 0.9.0), the same `.ipa` | installed (5 s) and launched; the Step took 16 s |
| Xcode Archive & Export (`distribution_method: development`, signing by an App Store Connect API key and the development certificate), then `roamrun_key` with the default `ipa_path` | installed and launched; the Step took 21 s |

Each time, Homebrew poured Tailscale 1.104.1's ready-built package and the machine joined as
`bitrise-<build number>`. After the first, the machine wasn't in the tailnet's machines, and a look
at the device showed the app in front.

The changes since that commit (among them the checks of `roamrunctl_version` and of tailscaled's
socket, the umask around brew, step.yml's wording and this README) ran through `scripts/check-refusals.sh` and the CI workflow, and
through `step.sh` with stand-ins for brew, Tailscale and roamrunctl; not on bitrise.io.

After roamrunctl 0.10.0's release, on 2026-10-24 (UTC), the `roamrun_key` workflow ran once more
with this Step's 1.0.0 and no `roamrunctl_path`: it downloaded roamrunctl 0.10.0 from the release,
checked it against `roamrunctl-SHA256SUMS`, and installed and launched the same `.ipa`; the Step took
27 s.

1.1.0 downloads roamrunctl 0.11.0 by default; that change ran through `scripts/check-refusals.sh`
and the CI workflow, not on bitrise.io. roamrunctl 0.11.0 itself installed and launched through a
relay from GitHub Actions, as the RoamRun docs say.

1.2.0 downloads roamrunctl 0.12.0 by default and adds `ota_server`; those changes ran through
`scripts/check-refusals.sh` and `scripts/check-dispatch.sh` (stand-ins for brew, Tailscale and
roamrunctl) on a Mac, not on bitrise.io. On 2026-11-03 (UTC), the `ota` workflow of this
repository's `bitrise.yml` ran with the Bitrise CLI on a MacBook Pro (macOS 27), with this Step at
8eb6d37 and no `roamrunctl_path`: it downloaded roamrunctl 0.12.0, Homebrew poured Tailscale
1.104.4, the machine joined as `bitrise-local` with a signed auth key (`tag:ci`, a tailnet with
Tailnet Lock), and a 1 MB Ad Hoc `.ipa` went to the OTA server of the same MacBook Pro (RoamRun
0.12.0's `roamrun mcp --http --allow-ota`): stored, and the page listed it (the build had been taken
off the page first). The Mac was already in the tailnet itself; the Step's own machine was a second
one.

Not tried: a pull request's build, `bundle_id`, `launch_app: no`, `install_timeout`, an Intel Mac, a
Step stopped by its timeout, an iPad, a larger `.ipa`, `ota_server` on bitrise.io, and roamrunctl
0.12.0 in the other two ways.

1.3.0 downloads roamrunctl 0.13.0 by default and changes nothing else; that ran through
`scripts/check-refusals.sh` and `scripts/check-dispatch.sh` on a Mac and the CI workflow, and the
v0.13.0 archives were fetched and checked against `roamrunctl-SHA256SUMS` as the Step does, not on
bitrise.io or with a device.

1.4.0 downloads roamrunctl 0.14.0 by default and changes nothing else; it was checked the same way,
with the v0.14.0 archives, not on bitrise.io or with a device.

1.5.0 downloads roamrunctl 0.15.0 by default and changes nothing else; it was checked the same way,
with the v0.15.0 archives, not on bitrise.io or with a device.

## License

MIT
