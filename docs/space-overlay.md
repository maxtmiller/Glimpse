# Keeping the panel fixed across Spaces

## Problem

With standard AppKit behaviour, swiping between Spaces showed two copies of the panel: one sliding out with the old Space and one sliding in with the new one.

## Solution

Hand the panel to SkyLight through the [SkyLightWindow](https://github.com/Lakr233/SkyLightWindow) package after ordering it front:

```swift
panel.orderFrontRegardless()
panel.enableSkyLight()
```

The panel is also non-activating, can't become key or main, and the app runs with the `.accessory` activation policy. See `GlimpsePanel.swift` for the full window setup.

## What doesn't work

- `.canJoinAllSpaces` alone: macOS can still draw duplicates during a swipe.
- `.stationary` alone: it mainly affects Mission Control.
- `.transient`: hides the panel during Mission Control.
- Moving or reordering the panel on `activeSpaceDidChangeNotification`, or resetting its frame on a timer: doesn't fix the duplicates and can make the transition worse.
- Calling `makeKey()` or activating the app to show the panel: can tie it to the current Space.

## Reference

Based on [boring.notch's SkyLight window](https://github.com/TheBoredTeam/boring.notch/blob/main/boringNotch/components/Notch/BoringNotchSkyLightWindow.swift).
