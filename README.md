# DisplayToggle

Turn a Mac display off and back on without unplugging it. A free menu bar app for macOS 13 or later, from [Float-On](https://float-on.dev/displaytoggle).

**Download the latest version from [Releases](../../releases/latest).** Each release has a SHA-256 checksum file.

![Opening the menu, choosing Show Only This Display, answering the question about the mirrored display, then Turn On All](img/demo.gif)

## Why I made it

I wanted one desk for coding on a Mac and gaming on a PC, switching monitors between them. Windows can turn a display off or mirror it from its settings. A Mac keeps every connected monitor on until you unplug it.

Unplugging cables every time was a chore. Video switchers add lag and cost money. I wanted something small and simple that does what Windows already does, so I made DisplayToggle.

## What it does

- Turn any display off or on from the menu bar.
- **Show Only This Display** leaves one display on and turns the rest off.
- **Turn On All** brings everything back, including mirroring.
- Change resolution and refresh rate, and start or stop mirroring.
- Mirrored displays: Show Only and Turn Off ask whether to turn the mirrored display off too, or keep it on without mirroring.
- Optional **Confirm After Turning Displays Off** (off by default): after Turn Off or Show Only, a window on every display that is on asks whether to keep the setup, and turns everything back on after 10 seconds if you don't answer. Useful with a dummy display or older monitors that don't respond consistently to input changes. If you use a dummy display, keep remote desktop running so you can click Keep from another device.
- Optional Launch at Login.

## Safety

Turning screens off is only useful if you can always get them back.

- **Quitting** turns your displays back on. If one can't be turned on, DisplayToggle asks before it quits.
- **Logging out or restarting** restores everything, because changes last only for the current login.
- **Unplugging** a display that's on turns the others back on.
- The last display that's on can't be turned off from the menu.

## Known bugs

No known bugs. If you find one, email [support@float-on.dev](mailto:support@float-on.dev).

## Privacy

DisplayToggle collects nothing and sends nothing. It only changes your display setup, on this Mac.

## Good to know

DisplayToggle uses an undocumented macOS function to turn displays off, so it can't be in the Mac App Store, and a future macOS update could break it. Releases are signed with a Developer ID and notarized by Apple, so they open without a Gatekeeper warning.

## Support

See [float-on.dev/support](https://float-on.dev/support), or open an [issue](../../issues) here.
