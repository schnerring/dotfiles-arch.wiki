# `rclone` for Google Drive

Installation and configuration of `rclone` for Google Drive.

## Installation

    sudo pacman -S rclone
    yay -S rclone-browser

## Configuration

The following will start the interactive configuration process

    rclone config

Default options are sufficient, except the following:

- choose a `name` that is recognizable (e.g. `gdrive`)
- choose `"drive"` as storage type
- don't configure as `team drive`

## Test Configuration

The `name` `gdrive` is assumed:

    rclone lsd gdrive:

## Aliases

### gddown

    rclone sync gdrive: $GOOGLE_DRIVE --progress

### gdup

    rclone sync $GOOGLE_DRIVE gdrive: --progress

## See also

- [rclone](https://rclone.org)
- [rclone docs - Google Drive](https://rclone.org/drive/)
