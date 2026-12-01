> [!NOTE]
> **This is the `ladybird-wayland-fix` branch, an unofficial fork of Ladybird.**
> It adds one patch on top of Ladybird release **2026.48.2 (alpha)** that fixes Qt scaling on GNOME/Wayland.
>
> **The problem:** on native Wayland with a fractional `QT_SCALE_FACTOR` (for example `1.15` or `1.35`),
> the browser chrome scales correctly but the web page fills only part of the window, starting too high
> and leaving empty space at the right and bottom.
>
> **The fix:** the page is drawn on its own Wayland subsurface, which was placed and sized in Qt logical
> pixels (already shrunk by `QT_SCALE_FACTOR`). The patch converts these to Wayland surface coordinates,
> using the compositor's exact scale from the `wp_fractional_scale_v1` protocol. The page now fills the
> window, is shown pixel for pixel without blurring, and follows scale changes when the window moves to
> another monitor. The link-hover overlay gets the same fix.
>
> **Download:** get the AppImage from [Releases](https://github.com/mint1goose/ladybird-wayland-fix/releases/latest) (x86_64, needs glibc 2.39 or newer, such as Ubuntu 24.04, Fedora 40 or Debian 13), then:
> ```bash
> chmod +x ladybird-wayland-fix-*-x86_64.AppImage
> QT_SCALE_FACTOR=1.15 ./ladybird-wayland-fix-*-x86_64.AppImage
> ```
>
> **Or build and run from source:**
> ```bash
> git clone https://github.com/mint1goose/ladybird-wayland-fix
> cd ladybird-wayland-fix
> QT_SCALE_FACTOR=1.15 ./Meta/ladybird.py run
> ```
>
> **This is a temporary fork.** It exists only until upstream Ladybird fixes the scaling, and updates will be sporadic.
> Once there is an upstream fix, this fork will be archived. It is not affiliated with or supported by the Ladybird project.

# Ladybird

[Ladybird](https://ladybird.org) is a truly independent web browser, using a novel engine based on web standards.

> [!IMPORTANT]
> Ladybird is alpha software, so some websites won’t work, and it will crash sometimes.
> When that happens, tell us! You can report a broken site from inside the browser.
> After a crash, you can read the crash report and decide whether to send it.
> Our [privacy policy](https://ladybird.org/privacy/) has the details.

## Features

We aim to build a complete, usable browser for the modern web.

Ladybird uses a [multi-process architecture](Documentation/ProcessArchitecture.md) with a main UI process,
WebContent renderer processes, and helper processes for tasks such as networking, image decoding, compositing and media.

Documents from different sites run in separate renderer processes, each sandboxed from the rest of the system.
Image decoding and network connections are done out of process, separately for each site, to be more robust against
malicious content.

At the moment, many core library support components are inherited from SerenityOS:

- LibWeb: Web rendering engine
- LibJS: JavaScript engine
- LibWasm: WebAssembly implementation
- LibCrypto/LibTLS: Cryptography primitives and Transport Layer Security
- LibHTTP: HTTP/1.1 client
- LibGfx: 2D Graphics Library, Image Decoding and Rendering
- LibUnicode: Unicode and locale support
- LibMedia: Audio and video playback
- LibCore: Event loop, OS abstraction layer
- LibIPC: Inter-process communication

## How do I run this?

Download the alpha release for Linux or macOS from [ladybird.org](https://ladybird.org/download/).

To build it yourself, see the [build instructions](Documentation/BuildInstructionsLadybird.md).

Ladybird runs on Linux, macOS, Windows (with WSL2), and many other \*Nixes.

## How do I read the documentation?

Code-related documentation can be found in the [documentation](Documentation/) folder.

## Get in touch and participate!

Join [our Discord server](https://discord.gg/nvfjVJ4Svh) to participate in issue and development discussions.

Please read [Getting involved with Ladybird](Documentation/GettingStartedContributing.md) if you're new to Ladybird and want to help.

Before opening an issue, please see the [issue policy](CONTRIBUTING.md#issue-policy) and the [detailed issue-reporting guidelines](ISSUES.md).

The project participation guidelines can be found in [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

Ladybird is licensed under a 2-clause BSD license.
