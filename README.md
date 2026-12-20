# GridRider Bridge

Releases of `gridrider-bridge`, the command-line Bluetooth bridge for
[GridRider](https://gridrider.app). This repository holds signed release builds only.

The bridge finds your smart trainer and heart-rate strap, stays connected to them, and relays
them to GridRider in your browser, so the ride works in any browser (Safari, Firefox, iPad)
and on a different device from the one doing the Bluetooth.

## Install

macOS or Linux, with Homebrew:

```
brew install jclement/tap/gridrider-bridge
```

Or download the archive for your system from [Releases](../../releases), check it against
`checksums.txt`, and put `gridrider-bridge` on your PATH.

## Use

1. Run `gridrider-bridge`. On a Mac, allow your terminal to use Bluetooth when asked.
2. It finds your trainer and heart-rate strap by itself. If it picks the wrong one, select the
   right one and press `enter`; `f` forgets a device.
3. Press `c` to copy your bridge code. On [gridrider.app](https://gridrider.app), open the
   DEVICES tab, choose TRAINER, and paste the code.
4. Next time, just start the bridge and open the site.

Your bridge code is a secret: anyone with it can read your ride data and set your trainer's
resistance. `gridrider-bridge code --new` replaces it.

If the page goes away mid-ride, or you quit the bridge, it puts the trainer on a flat road.

`gridrider-bridge update` updates it in place, after checking the release's signature.
