# video-in-motion

Keeps video, and the other functions BMW locks if the owner chooses, usable
while the car moves, on iDrive 7. It needs no coding and no button
sequence. The [Video in motion app](../../apps/robertn_video_in_motion)
controls it and installs it.

Only passengers should watch video while the car moves. Whether a screen
the driver can see may show video while driving depends on the country.

## How it works

The HMI has one speed-lock service, `CHmiSpeedlockService`, with two locks:

| Lock | Key | What follows it |
|---|---|---|
| video | `video` | video sources, TV, the owner's manual's videos, Android Auto's video lock |
| everything else | `others` | keyboards, address entry, messages, widget editing, CarPlay's and Android Auto's limits, the driving status apps get |

Each lock has a test-mode flag in the service that holds the lock off. The
tool writes the two flags in the running HMI's memory. The HMI takes them in
at its next speed, gear or brake signal. The flags start cleared with each
HMI, so the tool runs once per HMI (`BindsTo=hmi.service`).

The tool changes no code, file or coding of the HMI. It finds the service
by the class's type information, and the flags by the code of their two
setters, in `HmiMain3D` or, on older firmware, in `libhmispeedlock.so`.
Anything it does not recognise leaves the HMI as it is (`unsupported`). It
searches once per HMI start and then sleeps until the app asks for
something.

`video` is on and `others` off until the owner chooses. The choice is saved
in `/var/opt/video-in-motion/settings`. Stopping or removing the tool gives
both locks back to BMW.

A phone can have limits of its own, which this does not touch.

## No restart

BMW's recovery manager restarts the head unit when a service it does not
know ends, and it reads the services it knows only when the head unit
starts. So a new service must not run before the next start, and the deploy
tool does not start one.

The tool is therefore in use before its service is: `activate`, which the
deploy tool runs at the end of an install, starts the daemon as an ordinary
process of the installer. It applies the choice at once and serves the app
until the head unit's next start, when the service takes over. On an update
with the service running, `activate` restarts the service, which the
recovery manager knows by then. `deactivate`, run before a removal, stops a
daemon that `activate` started.

## Socket

`/dev/shm/video-in-motion/control.sock`, `0660 root:tm_oap_app`,
newline-delimited JSON:

```json
{"cmd":"set","video":1}
{"ev":"status","state":"active","video":1,"others":0}
```

- `set` takes `video`, `others` or both, `0` or `1` (`1`: usable while
  driving).
- `status` comes on connect, as the answer to each line, and to every client
  on a change. A choice that could not be saved is not taken; the status
  says what holds.
- `state`: `starting` (looking for the service), `active`, or `unsupported`.

## Build and test

```sh
make test      # the daemon against test/fake_hmi.cpp (Linux x86-64)
make target    # the head-unit binary (Docker)
```
