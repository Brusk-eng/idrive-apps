# Video in motion

Keeps video usable while the car moves, for passengers, on iDrive 7.

![The app](docs/page.png)

- **Video while driving** is on once installed.
- **Other locked functions while driving** is off: keyboards, address entry,
  messages and the other functions BMW locks.

The choice is saved and applies at each start. The app need not be opened
for it: the [`video-in-motion`](../../native/video-in-motion) tool, installed
with the app, applies it. After the first installation, restart the head unit
when the Store asks.

Only passengers should watch video while the car moves. Whether a screen the
driver can see may show video while driving depends on the country.

## Build and test

```sh
node tools/build.js            # the source package the head unit builds
node tools/test_page.js
```

The texts are in `locales/`; `tools/gen_locales.js` writes
`src/locales.js`, `package/locales/` and the RHMI text files from them.
