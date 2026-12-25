<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner.svg" width="640" alt="appimg — Turn AppImages into desktop applications.">
  </picture>
</h1>

Add a local AppImage to your Linux application menu. The installer copies the app and its icon into your user account and creates a `.desktop` shortcut. No `sudo` required.

<p align="center">
  <a href="assets/demo.mp4">
    <img src="assets/demo.gif" width="800" alt="Installing WizTreeNix with appimg, finding it in Rofi, and launching it">
  </a>
</p>

## Install appimg

If you already have the project, run just the last command from its directory.

```sh
git clone https://github.com/ncvq/appimg.git
cd appimg
install -Dm755 install ~/.local/bin/appimg
```

Run `command -v appimg` to check that your shell can find it. If the command prints nothing, add this line to `~/.bashrc` (Bash) or `~/.zshrc` (Zsh) and open a new terminal.

```sh
export PATH="$HOME/.local/bin:$PATH"
```

## Add an AppImage

From any directory, pass the path to one trusted AppImage. Quote paths that contain spaces.

```sh
appimg ~/Downloads/Obsidian.AppImage
appimg "$HOME/Downloads/My Application.AppImage"
```

`appimg` makes the installed copy executable and refreshes the desktop database. Search for the app by name in your application launcher. You can move or delete the original download.

## Update an app

To update an app, run the same command with the newer AppImage. The installer matches apps by the filename of the embedded `.desktop` entry. It refuses to overwrite an unrelated shortcut with the same name.

```sh
appimg ~/Downloads/Obsidian-1.9.0.AppImage
```

## Requirements

Install Bash, GNU coreutils, awk, sed, grep, file, 7z and desktop-file-utils. The app itself may require FUSE.

The installer reads the archive with 7z without running the app. It supports Type 2 AppImages that contain both of the following items.

- One top-level `.desktop` file
- A named PNG icon at the archive root or in a sized icon directory such as `usr/share/icons/hicolor/256x256/apps/`

The shortcut keeps display metadata and a trailing file or URL field code. It omits custom launch arguments, desktop actions and MIME associations. Apps that require special launch arguments may need manual setup.

## Uninstall an app

The installer prints the shortcut path when it finishes. Its filename without `.desktop` is the app ID.

Remove both paths below from `$XDG_DATA_HOME` (default `~/.local/share`), replacing `<app-id>` with that ID.

- `applications/<app-id>.desktop`
- `appimages/<app-id>/`

## Testing

The isolated integration test uses WizTreeNix as a sample AppImage.

```sh
./test "/path/to/WizTreeNix.AppImage"
```
