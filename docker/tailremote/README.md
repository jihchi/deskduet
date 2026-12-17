# Run TailRemote on DeskDuet with labwc

The image adds TailRemote to DeskDuet 8.1.0 (Ubuntu 26.04, labwc). DeskDuet
starts and supervises TailRemote as `ubuntu`. Keep the default `USER`. The
image does not need a GPU, a Tailscale login inside Docker, or host networking.

The Dockerfile fetches [upstream TailRemote](https://github.com/LewisOrton/tailremote/tree/1337acd67440b6a2463724e3be6c0294875066b2)
and applies [three patches](patches/) in order: labwc display detection, CPU
H.264 encoding with x264, and Docker networking with private token input.
No TailRemote fork is required. The patches modify [AGPL-3.0 software](https://github.com/LewisOrton/tailremote/blob/1337acd67440b6a2463724e3be6c0294875066b2/LICENSE).

To upgrade TailRemote, change the commit in `Dockerfile`, review the patches
against that revision, then repeat the startup and browser tests below.
Confirm that you can see the desktop, click a window and type in a terminal.

From the repository root, build the image and test startup without publishing
ports. The test removes its container when it finishes.

```sh
sh docker/tailremote/test.sh tailremote-deskduet:labwc
```

On a Linux host with Tailscale connected, run this temporary desktop in Bash.
The address check prevents Docker from publishing on all interfaces if
Tailscale has no IPv4 address. Allow only trusted clients in your Tailnet
access rules. HTTP runs inside the encrypted Tailscale connection. Do not
publish these ports on a public address.

```bash
ip=$(tailscale ip -4) && test -n "$ip" && \
docker run -d --rm --name tr-desktop --shm-size=512m \
  -e WEB_PASSWORD="$(openssl rand -hex 24)" -e TAILREMOTE_DIRECT_IP="$ip" \
  -p "$ip:17442:7442/tcp" -p "$ip:17443-17450:17443-17450/udp" \
  tailremote-deskduet:labwc
```

After startup, print the private viewer link on the host. Anyone who can
reach these ports and has this link can control the desktop. Do not share it.

```bash
token=$(docker exec -u ubuntu tr-desktop cat /tmp/runtime-ubuntu/tailremote.token) && \
  printf 'http://%s:17442/?token=%s\n' "$(tailscale ip -4)" "$token"
unset token
```

The TCP port serves the page. The UDP ports carry WebRTC video and input.
`TAILREMOTE_DIRECT_IP` sets `--direct-ip` so the browser connects to the
host instead of Docker's private address. Keep the same UDP port numbers on
both sides. Without this setting, TailRemote uses its local addresses and
chooses a free UDP port as usual.

If Chrome stays on “Connecting to host”, check that the browser allows
WebRTC over UDP. In Playwright on macOS, Chrome needed the launch argument
`--webrtc-ip-handling-policy=default` in a separate test profile. Do not
change a managed browser policy. The test did not require microphone access.

Run `docker stop tr-desktop` to remove the container, its token and all files
in this temporary desktop. A TailRemote process restart alone keeps the token.
