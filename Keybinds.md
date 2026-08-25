If you are switching from a non-keyboard oriented way of using a computer, I'll admit that having to learn new keybinds for everything is annoying.

If you're used to a tiling WM already, the keybinds are pretty much the defaults (except for the shell stuff). Vim homerow keybinds are available alongside the arrow keys for moving focus and windows.

I can promise you that once you get the hang of these keybinds, it'll feel natural and you'll be super fast. My ~~baby~~ lil brother made the switch in just a few days!

Note that the screenshot key is just the print screen key, there's no alias for that. The Super key is equivalent to the Windows key (if you're on a Mac keyboard and want to configure it to be Command, you can change that in the sway config)

If you are inside an ags widget like the emoji picker, clipboard, recording menu, lockscreen, or power menu, it will steal your focus. Anything typed there will be directly sent to ags instead of the program you're in (except for the status bar). The shell will accept just a pure keybind, so you dont need to hold anything. For example, just press `Super + Shift + S` to open the power menu and then simply pressing `R` will reboot. Icons shown are just for design, they don't actually work and MUST be operated by this keybind.

### Opening programs

|                     |                          |
| ------------------- | ------------------------ |
| `Super + Enter`     | Open foot                |
| `Super + E`         | Open Zen browser         |
| `Super + Shift + E` | Open lightbrowse         |
| `Super + N`         | Open Nemo (file manager) |
| `Super + Shift + N` | Open Nemo as root        |
| `Super + Q`         | Close current window     |
|                     |                          |

### Shell stuff

|                                     |                                                                                                                       |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `Super + Z`                         | Toggle info area                                                                                                      |
| `Super + Space`                     | Toggle app launcher                                                                                                   |
| `Super + .`                         | Toggle emoji picker                                                                                                   |
| `Super + X`                         | Close aside status menu widget                                                                                        |
| `Super + Ctrl + Z`                  | Toggle quicksettings                                                                                                  |
| `Super + Ctrl + V`                  | Toggle calendar                                                                                                       |
| `Super + Ctrl + X`                  | Toggle bluetooth menu                                                                                                 |
| `Super + Ctrl + C`                  | Toggle wifi menu                                                                                                      |
| `Super + P`                         | Toggle password menu (needs auth)                                                                                     |
| `Super + Ctrl + P`                  | Save a new password                                                                                                   |
| `Super + V`                         | Toggle clipboard history [(more keybinds)](#clipboard)                                                                |
| `Super + R`                         | Toggle recording menu [(more keybinds)](#recording-menu)                                                              |
| `Super + Shift + S` or power button | Power menu [(more keybinds)](#power-menu)                                                                             |
| `Super + C`                         | Hide last notification                                                                                                |
| `Super + M`                         | Activate first action of the oldest notification                                                                      |
| `Super + S`                         | Toggle streaming mode                                                                                                 |
| `Super + O`                         | Toggle light/dark theme                                                                                               |
| `Super + T`                         | Toggles focus mode (social media apps like Discord or Slack can't be launched, to be used alongside a Pomodoro timer) |
| `Super + B`                         | Toggles the blue light filter, for use in outdoor/light environments                                                  |
|                                     |                                                                                                                       |

Note that you can use your scrollwheel over the media widget or quicksettings area to adjust the mpd or system volume. This is usually faster than just using your vol up or down keys. A keyboard potentiometer knob is also much quicker and more precise - I recommend using one!

### Media

|                    |                                                    |
| ------------------ | -------------------------------------------------- |
| `Super + Ctrl + S` | Play/pause mpris                                   |
| `Super + Ctrl + D` | Next mpris track                                   |
| `Super + Ctrl + A` | Previous mpris track                               |
| `Super + /`        | Toggle mpd playing                                 |
| `Super + Ctrl + .` | Next mpd track                                     |
| `Super + Ctrl + ,` | Previous mpd track                                 |
| `Super + >`        | Next playlist (for both mpd and the wallpaper)     |
| `Super + <`        | Previous playlist (for both mpd and the wallpaper) |
|                    |                                                    |

### Sway

|                                              |                                               |
| -------------------------------------------- | --------------------------------------------- |
| `Super + Shift + left/h/right/j/up/k/down/l` | Move window                                   |
| `Super + left/h/right/j/up/k/down/l`         | Move focus                                    |
| `Super + Tab`                                | Switch to previous workspace                  |
| `Ctrl + Super + right/l/left/h`              | Next/previous workspace                       |
| `Super + mouse scroll up/down`               | Next/prev workspace                           |
| `Ctrl + Super + Shift + right/l/left/h`      | Move window to next/prev workspace            |
| `Ctrl + Super + Scroll Up/down`              | Move window to next/prev workspace            |
| `Super + -`                                  | Move window to the scratchpad                 |
| `Super + =`                                  | Show the next scratchpad window               |
| `F11`                                        | Toggle fullscreen                             |
| `Super + F`                                  | Toggle between floating & tiling window state |
| `Print`                                      | Screenshot                                    |
|                                              |                                               |

### Sideview

The sideview is a persistent window that hosts multiple webkit pages.

|                      |                                                                                                                                                           |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Super + Ctrl + Q`   | Show plan website (hardcoded to my own [planning site](https://github.com/amazinaxel/plan), please change it to whatever you use like Trello or Milanote) |
| `Super + Ctrl + W`   | Show AI website (I have it configured to Claude, if you don't pay for it you can change it to ChatGPT)                                                    |
| `Super + Ctrl + E`   | Shows a configured website (right now it's set to a Skript documentation site, change it to whatever you want!)                                           |
| `Super + G`          | Toggles sideview width                                                                                                                                    |
| `Super + A`          | Toggle focus on the sideview                                                                                                                              |
| `Super + Ctrl + Tab` | Hide the sideview                                                                                                                                         |
| `Super + Ctrl + R`   | Destroy all of the sideview webviews to free memory (basically a hard reset)                                                                              |
|                      |                                                                                                                                                           |

### Clipboard

|         |                                                             |
| ------- | ----------------------------------------------------------- |
| `Enter` | Select entry                                                |
| `C`     | Copy 2nd most recent entry                                  |
| `E`     | Edit selected image with swappy (images only)               |
| `G`     | Open the selected file in gthumb                            |
| `S`     | Show the selected file in Nemo                              |
| `M`     | Compress the selected video [(more keybinds)](#compression) |
| `W`     | Wipe the history                                            |
|         |                                                             |

### Compression

|         |                    |
| ------- | ------------------ |
| `Tab`   | Change target size |
| `Enter` | Start compressing  |
|         |                    |

### Recording Menu

|         |                          |
| ------- | ------------------------ |
| `Space` | Start recording          |
| `C`     | Clip last 30 seconds     |
| `R`     | Toggle microphone        |
| `Q`     | Toggle recording quality |
|         |                          |

### Power Menu

|     |             |
| --- | ----------- |
| `L` | Lock screen |
| `S` | Sleep       |
| `H` | Hibernate   |
| `R` | Reboot      |
| `Q` | Shut down   |
|     |             |
