# Installing and configuring `rclone` for Google Drive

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

## See also

[rclone docs - Google Drive](https://rclone.org/drive/)