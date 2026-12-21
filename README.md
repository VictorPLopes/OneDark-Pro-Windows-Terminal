# OneDark-Pro Terminal Ports

- [OneDark-Pro Terminal Ports](#onedark-pro-terminal-ports)
  - [Notice](#notice)
  - [Intro](#intro)
  - [OneDark-Pro Prompt](#onedark-pro-prompt)
  - [Screenshots](#screenshots)
    - [OneDark-Pro Color Scheme](#onedark-pro-color-scheme)
    - [Linux (CachyOS) + Ghostty + Fish + OneDark-Pro + Starship Prompt OneDark-Pro preset](#linux-cachyos--ghostty--fish--onedark-pro--starship-prompt-onedark-pro-preset)
    - [Windows 11 + Windows Terminal + Powershell + OneDark-Pro + Starship Prompt OneDark-Pro preset](#windows-11--windows-terminal--powershell--onedark-pro--starship-prompt-onedark-pro-preset)
  - [Installation Instructions](#installation-instructions)
    - [X11 Installation](#x11-installation)
    - [iTerm color schemes](#iterm-color-schemes)
    - [Terminator color schemes](#terminator-color-schemes)
    - [Konsole color schemes](#konsole-color-schemes)
    - [Terminal color schemes](#terminal-color-schemes)
    - [PuTTY color schemes](#putty-color-schemes)
      - [New Session Method](#new-session-method)
      - [Modify Session Method](#modify-session-method)
      - [Other PuTTY Recommendations](#other-putty-recommendations)
    - [Xfce Terminal color schemes](#xfce-terminal-color-schemes)
    - [FreeBSD vt color schemes](#freebsd-vt-color-schemes)
    - [MobaXterm color schemes](#mobaxterm-color-schemes)
    - [LXTerminal color schemes](#lxterminal-color-schemes)
    - [Visual Studio Code color schemes](#visual-studio-code-color-schemes)
    - [Windows Terminal color schemes](#windows-terminal-color-schemes)
    - [Alacritty color schemes](#alacritty-color-schemes)
    - [Ghostty color schemes](#ghostty-color-schemes)
    - [Otty color schemes](#otty-color-schemes)
    - [Rio color schemes](#rio-color-schemes)
    - [Termux color schemes](#termux-color-schemes)
    - [Vim color schemes](#vim-color-schemes)
    - [Ptyxis color schemes](#ptyxis-color-schemes)
    - [Generic color schemes](#generic-color-schemes)
    - [Machine-readable schemes (JSONL)](#machine-readable-schemes-jsonl)
  - [Credits](#credits)
  - [Support me](#support-me)
  - [Changelog](#changelog)

## Notice

This repo is a "soft-fork" (is this a term?) of [iTerm Color Schemes](https://github.com/mbadolato/iTerm2-Color-Schemes), with only the files pertaining to my OneDark-Pro color scheme contribution. It was made out of "convenience" and as a means to showcase my work, but **I recommend using the upstream repository instead** to stay up-to-date with 3rd-party changes and use all of their themes and tools. Everything in my repo should also be in theirs.

Most of the ports here were generated using iTerm Color Schemes' tools, and most of the documentation here is copied and/or adapted from theirs.

## Intro

I like to keep my software consistent and uniform, which is why I try to use the same color scheme on most of my apps. This is why I made this set of terminal color scheme ports of my favorite Visual Studio Code theme, [Binaryify's OneDark-Pro](https://github.com/Binaryify/OneDark-Pro). It includes OneDark-Pro themes for iTerm (iTerm2), Terminal, Konsole, PuTTY, Xresources, XRDB, Remmina, Termite, XFCE, Tilda, FreeBSD VT, Terminator, Kitty, Ghostty, Otty, MobaXterm, LXTerminal, Microsoft's Windows Terminal, Alacritty, Vim

Screenshots below and in the [screenshots](screenshots/) directory.

## OneDark-Pro Prompt

Regardless of your terminal of choice, I highly recommend using it with [Starship Prompt](https://github.com/starship/starship) and [my OneDark-Pro preset](https://github.com/VictorPLopes/OneDark-Pro-Starship).

## Screenshots

### OneDark-Pro Color Scheme

![OneDark-Pro Color Scheme](/screenshots/onedark-pro.png)

### Linux (CachyOS) + Ghostty + Fish + OneDark-Pro + [Starship Prompt OneDark-Pro preset](https://github.com/VictorPLopes/OneDark-Pro-Starship)

![OneDark-Pro Ghostty](/screenshots/onedark-pro-ghostty.png)

### Windows 11 + Windows Terminal + Powershell + OneDark-Pro + [Starship Prompt OneDark-Pro preset](https://github.com/VictorPLopes/OneDark-Pro-Starship)

![OneDark-Pro Windows Terminal](/screenshots/onedark-pro-windows-terminal.png)

## Installation Instructions

### X11 Installation

To install under the [X Window System](https://www.x.org/):

- Import the .xrdb file of the scheme:

  #include "/home/victorpl/OneDark-Pro-Terminal/xrdb/OneDark-Pro.xrdb"

- Use the `#define`s provided by the imported .xrdb file:

  Rxvt*color0: Ansi_0_Color
  Rxvt*color1: Ansi_1_Color
  Rxvt*color2: Ansi_2_Color
  Rxvt*color3: Ansi_3_Color
  Rxvt*color4: Ansi_4_Color
  Rxvt*color5: Ansi_5_Color
  Rxvt*color6: Ansi_6_Color
  Rxvt*color7: Ansi_7_Color
  Rxvt*color8: Ansi_8_Color
  Rxvt*color9: Ansi_9_Color
  Rxvt*color10: Ansi_10_Color
  Rxvt*color11: Ansi_11_Color
  Rxvt*color12: Ansi_12_Color
  Rxvt*color13: Ansi_13_Color
  Rxvt*color14: Ansi_14_Color
  Rxvt*color15: Ansi_15_Color
  Rxvt*colorBD: Bold_Color
  Rxvt*colorIT: Italic_Color
  Rxvt*colorUL: Underline_Color
  Rxvt*foreground: Foreground_Color
  Rxvt*background: Background_Color
  Rxvt*cursorColor: Cursor_Color

  XTerm*color0: Ansi_0_Color
  XTerm*color1: Ansi_1_Color
  XTerm*color2: Ansi_2_Color
  XTerm*color3: Ansi_3_Color
  XTerm*color4: Ansi_4_Color
  XTerm*color5: Ansi_5_Color
  XTerm*color6: Ansi_6_Color
  XTerm*color7: Ansi_7_Color
  XTerm*color8: Ansi_8_Color
  XTerm*color9: Ansi_9_Color
  XTerm*color10: Ansi_10_Color
  XTerm*color11: Ansi_11_Color
  XTerm*color12: Ansi_12_Color
  XTerm*color13: Ansi_13_Color
  XTerm*color14: Ansi_14_Color
  XTerm*color15: Ansi_15_Color
  XTerm*colorBD: Bold_Color
  XTerm*colorIT: Italic_Color
  XTerm*colorUL: Underline_Color
  XTerm*foreground: Foreground_Color
  XTerm*background: Background_Color
  XTerm*cursorColor: Cursor_Color

- Store the above snippets in a file and pass it in:

  xrdb -merge YOUR_FILE_CONTAINING_ABOVE_SNIPPETS

- Open new XTerm or Rxvt windows to see the changes.

- Adapt this procedure to other terminals as needed.

### iTerm color schemes

There are 3 ways to install an iTerm theme:

- Direct way via keyboard shortcut:

  - Launch iTerm 2. Get the latest version at <a href="http://www.iterm2.com">iterm2.com</a>
  - Type CMD+i (⌘+i)
  - Navigate to **Colors** tab
  - Click on **Color Presets**
  - Click on **Import**
  - Click on the **schemes** folder
  - Select the **OneDark-Pro.itermcolors** profile
  - Click on **Color Presets** and choose a color scheme

- Via iTerm preferences (go to the same configuration location as above):

  - Launch iTerm 2. Get the latest version at <a href="http://www.iterm2.com">iterm2.com</a>
  - Click on **iTerm2** menu title
  - Select **Preferences...** option
  - Select **Profiles**
  - Navigate to **Colors** tab
  - Click on **Color Presets**
  - Click on **Import**
  - Select the `OneDark-Pro.itermcolors` file in the [schemes](schemes/) folder \* Click on **Color Presets** and choose it

### Terminator color schemes

Edit your Terminator configuration file (located in: `$HOME/.config/terminator/config`) and add the configurations for OneDark-Pro to the `[profiles]` section. The `terminator/` directory contains the config snippets you'll need. Just paste the configurations into the `[profiles]` sections, and you're good to go!

At a minimum, this is all you need. You can customize the fonts and other aspects as well, if you wish. See the Terminator documentation for more details.

An example config file that includes the code snippet for the Symfonic theme would look like this:

```ini
[global_config]
 [keybindings]
 [profiles]
   [[default]]
  palette = "#1a1a1a:#f4005f:#98e024:#fa8419:#9d65ff:#f4005f:#58d1eb:#c4c5b5:#625e4c:#f4005f:#98e024:#e0d561:#9d65ff:#f4005f:#58d1eb:#f6f6ef"
  background_image = None
  use_system_font = False
  cursor_color = "#f6f7ec"
  foreground_color = "#c4c5b5"
  font = Source Code Pro Light 11
  background_color = "#1a1a1a"
   [[OneDark-Pro]]
  palette = "#3f4451:#e05561:#8cc265:#d18f52:#4aa5f0:#c162de:#42b3c2:#d7dae0:#4f5666:#ff616e:#a5e075:#f0a45d:#4dc4ff:#de73ff:#4cd1e0:#e6e6e6"
  background_color = "#282c34"
  cursor_color = "#528bff"
  foreground_color = "#abb2bf"
  background_image = None
 [layouts]
   [[default]]
  [[[child1]]]
    type = Terminal
    parent = window0
  [[[window0]]]
    type = Window
    parent = ""
 [plugins]
```

### Konsole color schemes

Copy the theme from the `konsole` directory to `$HOME/.config/konsole` (in some versions of KDE, the theme directory may be located at `$HOME/.local/share/konsole`), restart Konsole and choose your new theme from the profile preferences window.

If you want to make the themes available to all users, copy the .colorscheme files to `/usr/share/konsole`.

### Terminal color schemes

Just double click on the theme in the `terminal` directory

### PuTTY color schemes

#### New Session Method

This method creates a new blank session with JUST colors set properly.

Download the `colorscheme.reg` file and import the registry changes by right-clicking and choosing Merge. Choose "Yes" when prompted if you're sure. Color scheme will show up as a new PuTTY session with all defaults except entries at `Window > Colours > Adjust the precise colours PuTTY displays`.

#### Modify Session Method

This method modifies an existing session and changes JUST the color settings.

Download the `colorscheme.reg` file. Open the file with a text editor and change the color scheme portion (`OneDark-Pro` below) to match the session you want to modify:

```reg
[HKEY_CURRENT_USER\Software\SimonTatham\PuTTY\Sessions\OneDark-Pro]
- CHANGE TO (EXAMPLE) -
[HKEY_CURRENT_USER\Software\SimonTatham\PuTTY\Sessions\root@localhost]
```

**NOTE**: Some special characters will need to be changed to their Percent-encoded representation (IE, Space as `%20`). To quickly find the right session name view the top-level entries at `HKEY_CURRENT_USER\Software\SimonTatham\PuTTY\Sessions\` with `regedit.exe`.

#### Other PuTTY Recommendations

```plaintext
Window > Appearance
 Font: Consolas, bold, 14-point
 Font quality:
  ( ) Antialiased   ( ) Non-Antialiased
  (O) ClearType    ( ) Default
Window > Colours
 [X] Allow terminal to specify ANSI colours
 [X] Allow terminal to use xterm 256-colour mode
 Indicate bolded text by changing:
  ( ) The font  (O) The colour   ( ) Both
 [ ] Attempt to use logical palettes
 [ ] Use system colours
```

### Xfce Terminal color schemes

Copy the `colorschemes` folder to `~/.local/share/xfce4/terminal/` and restart Terminal.

### FreeBSD vt color schemes

Append OneDark-Pro from `freebsd_vt/` to `/boot/loader.conf`
or `/boot/loader.conf.local` and reboot.

### MobaXterm color schemes

Copy the theme content from `mobaxterm/` and paste the content to your `MobaXterm.ini` in the corresponding place (`[Colors]`).

### LXTerminal color schemes

Copy the theme content from `lxterminal/` and paste the content to your `lxterminal` in the corresponding place (`[general]`).

### Visual Studio Code color schemes

Install [Binaryify's OneDark-Pro theme](https://github.com/Binaryify/OneDark-Pro) as an extension for Visual Studio Code and apply it.

### Windows Terminal color schemes

Copy the theme content from `windowsterminal/` and paste the content to your `profiles.json` in the corresponding place (`"schemes"`). Then specify the name of your theme (`"OneDark-Pro`) by `"colorScheme"` in `"profiles"`.

### Alacritty color schemes

Copy the theme content from `alacritty/` and paste the content to your alacritty config file, at `~/.config/alacritty/alacritty.toml`. You can also set your theme by adding the following line at your config's 1st line `import = ["~/.config/alacritty/themes/OneDark-Pro.toml"]`.

### Ghostty color schemes

Copy theme files from `ghostty/` into `~/.config/ghostty/themes/` (or paste the content into your Ghostty config). Set `theme = OneDark-Pro` in `~/.config/ghostty/config`.

If Ghostty reports a theme not found after an upgrade, run `ghostty +list-themes` — Ghostty’s **bundled** theme names can change between releases (for example Ghostty 1.2.0). Themes from this repository keep stable file names under `ghostty/`.

### Otty color schemes

Copy `.ottytheme` files from `otty/` into `~/.config/otty/themes/` (Windows: `%APPDATA%\otty\themes\`), then pick the theme in Settings → Appearance → Themes, or set `theme = OneDark-Pro` in Otty’s config.

You can also import a file via Settings → Appearance → Import Theme → Otty, double-click an `.ottytheme` in Finder, or:

```sh
otty import ./otty/OneDark-Pro.ottytheme --activate
```

Otty can also import iTerm2, Kitty, Alacritty, and Ghostty theme files from this repository if you prefer those formats. See [Otty theme docs](https://docs.otty.sh/customization/themes).

### Rio color schemes

Copy the theme file from `rio/` and paste to your rio theme config directory (typically `~/.config/rio/themes/`).
Then specify `OneDark-Pro` as the name of your theme in the `theme` field in the [config file](https://raphamorim.io/rio/docs/#configuration-file).

### Termux color schemes

Copy the theme content from `termux/` and paste the content to `~/.termux` directory as `~/.termux/colors.properties` file and run `termux-reload-settings` to apply the theme.

### Vim color schemes

Copy the theme content from `vim/` and paste the content to `~/.vim/colors/` directory. In Vim, use `:colorscheme OneDark-Pro` to apply the colorscheme.

### Ptyxis color schemes

Copy the theme file from `ptyxis/` and paste into `~/.local/share/org.gnome.Ptyxis/palettes`, then restart Ptyxis. The new theme(s) should now be available in the global palette list in `Preferences > Appearance > Palette (may need to select 'Show All Palettes')` and `Preferences > Profiles > OneDark-Pro > Color > Palette`.

### Generic color schemes

These schemes work with any terminal emulator with support for the OSC 4 escape code (including the Linux console, GNOME Terminal, and more).

Copy the shell script from `generic/` and paste the script to `~/bin/set-colors.sh`, or wherever you prefer to put shell scripts.
Then add `bash ~/bin/set-colors.sh` to your shell's config file (`~/.bashrc`, `~/.zshrc`, etc).

For GNOME’s modern terminal (Ptyxis), prefer the dedicated `ptyxis/` palettes instead of OSC scripts.

### Machine-readable schemes (JSONL)

Committed machine-readable sources:

- `yaml/*.yml` — one YAML file per scheme (best for importers / Nix without XML)
- `windowsterminal/*.json` — Windows Terminal JSON objects

## Credits

- [Binaryify](https://github.com/Binaryify) for the [OneDark-Pro color scheme](https://github.com/Binaryify/OneDark-Pro)
- Atom for the original One Dark theme, which is what OneDark-Pro was forked from
- [Mark Badolato](https://github.com/mbadolato) and [iTerm Color Schemes](https://github.com/mbadolato/iTerm2-Color-Schemes) contributors for the tools used to generate these themes, and for much of the documentation here.

## Support me

If you like this theme, and my work, you can always support me via **[Ko-fi](https://ko-fi.com/victorplopes)**.

<a href='https://ko-fi.com/S6S7DTZCA' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi2.png?v=3' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>

## [Changelog](./CHANGELOG.md)
