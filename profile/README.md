```

 ▄▄▄▄▄▄                             ▀▀█     ▄▄▄▄    ▄               █    ▀
 █       ▄▄▄    ▄ ▄▄  ▄▄▄▄▄   ▄▄▄     █    █▀   ▀ ▄▄█▄▄  ▄   ▄   ▄▄▄█  ▄▄▄     ▄▄▄
 █▄▄▄▄▄ █▀ ▀█   █▀  ▀ █ █ █  ▀   █    █    ▀█▄▄▄    █    █   █  █▀ ▀█    █    █▀ ▀█
 █      █   █   █     █ █ █  ▄▀▀▀█    █        ▀█   █    █   █  █   █    █    █   █
 █      ▀█▄█▀   █     █ █ █  ▀▄▄▀█    ▀▄▄  ▀▄▄▄█▀   ▀▄▄  ▀▄▄▀█  ▀█▄██  ▄▄█▄▄  ▀█▄█▀
```

Open source software by [FormalSnake](https://github.com/FormalSnake). We
build native desktop apps and an operating system you assemble from the Linux
distro you already like, all declared in code.

## FormalOS

Pick a distro, apply your config, and every machine you own ends up the same.

| Project | What it is | Status |
|---|---|---|
| [FormalSpec](https://github.com/FormalStudio/formalspec) | Declare your machines in Starlark, pin every version in one lockfile, and keep Linux and macOS hosts identical. Switch distros without a USB stick | Early |
| [FormalSpec installer](https://github.com/FormalStudio/formalspec) | A bootable ISO that installs Fedora, Bazzite, Arch, CachyOS, Ubuntu, Debian, openSUSE, Void or AerynOS with a preset, or restores your machines from a git repo | In progress |
| [Dwerg](https://github.com/FormalStudio/dwerg) | A Wayland desktop in Rust with a built-in compositor and AirPods controls | In development |
| [FormalShell](https://github.com/FormalStudio/FormalShell) | A desktop shell for Hyprland in Rust: bar, launcher, panels, notifications, lock screen and greeter, coloured from your wallpaper | Pre-alpha |
| [formalos-website](https://github.com/FormalStudio/formalos-website) | The site at [os.formalsnake.dev](https://os.formalsnake.dev) | Live |

## Native apps

Built on NativeDesktop, so each app looks like it belongs on the platform it runs on.

| Project | What it is |
|---|---|
| [NativeDesktop](https://github.com/FormalStudio/NativeDesktop) | A Rust toolkit for desktop apps. You describe a window once, and it renders with AppKit on macOS and GPUI on Linux, Windows and the web. Docs at [native.formalsnake.dev](https://native.formalsnake.dev) |
| [Lynk](https://github.com/FormalStudio/lynk-browser) | A keyboard-first browser for macOS and Linux: Chromium through CEF with native chrome |
| [FormalMusic](https://github.com/FormalStudio/formalmusic) | YouTube Music for Linux, with its own playback daemon |

## Apple ecosystem

On Omarchy, start with the [Arch packages](https://github.com/FormalStudio/omarchy-packages) for Messages, AirPods and iPhone.

| Device or service | What you can do |
|---|---|
| [AirPods](https://github.com/FormalStudio/omarchy-pods/tree/formalshell) | Check both buds and the case, switch listening modes and adjust ear detection from the Omarchy bar. FormalShell uses the same daemon. [Dwerg](https://github.com/FormalStudio/dwerg) talks to AirPods directly. |
| [LibrePods](https://github.com/FormalStudio/librepods/tree/linux-ble-adv-monitor) | Follow AirPods Bluetooth advertisements with our Linux fork |
| [iPhone Bridge](https://github.com/FormalStudio/omarchy-iphone/tree/le-bearer) | Read and dismiss notifications, check the phone’s battery and control music. [ancs4linux](https://github.com/FormalStudio/ancs4linux/tree/reconnect-advert) handles notifications over Bluetooth. |
| [FormalShell](https://github.com/FormalStudio/FormalShell) | Mirror an iPhone screen and receive AirPlay streams through UxPlay |
| [Petrel](https://github.com/FormalStudio/petrel) | Serve iMessage from your Mac with System Integrity Protection on. Each Mac user can pair their own devices. |
| [Messages](https://github.com/FormalStudio/messages) | Send iMessages on Linux, Windows and macOS through Petrel or BlueBubbles. [Set up Messages and Petrel on Omarchy](https://github.com/FormalStudio/omarchy-packages#messages-and-petrel) |

## Nothing and CMF

[Nothingctl](https://github.com/FormalStudio/nothingctl) controls noise cancellation and EQ on Linux and Windows. Its live JSON feed powers headset controls in FormalShell. There’s an [Arch package](https://github.com/FormalStudio/omarchy-packages) for custom bars.

## Contributing

Each repo has its own README with build steps. Open an issue before you start on a large change, so we can agree on the approach first.
