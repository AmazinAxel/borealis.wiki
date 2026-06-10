This flake has an entirely custom-coded shell built with ags which takes a very unique approach aimed for keyboard-oriented usability over having looks. Nonetheless I have made it follow a consistent Nord-themed design style, adopting the scrollwheel on elements where it's helpful.

## Status/aside area

The first thing you'll notice is that there is no bar or UI when the shell starts. Everything is controlled via keybinds, and by default everything is hidden.

One of the nicest features about this status area is its built-in mpd player. I regularly play background music, and streaming from Spotify unnecessarily uses up a lot of bandwidth. My playlists are synced to the homelab and then sent to my devices so I always have the latest music built into my shell, available for offline use. And the best part is that it's only keyboard-controllable and the mpd volume is controllable separately, so if you're in a call or streaming or playing a game, you can have nice ambient music (without ads!) playing in the background. It's integration with the shell means that whenever you switch your playlist, the wallpaper changes. The windows/widgets pull from this updated background, effectively acting as a system theme that changes upon playlist change. It makes for a highly dynamic and moody experience. 

To open the status area, press control+Z. This will persist on whichever monitor is active, and can have its visibility toggled with the same command.

<img alt="image" src="https://github.com/user-attachments/assets/81bb7af3-3d01-4e8a-9768-becb9dcaf735" />

Now, the cool thing about the status area is that there is actually no buttons! Nothing in the status menu is clickable. However, you may use your scrollwheel on either the mpris/mpd player to adjust `mpd` volume (this persists and is only for `mpd`! Mpris volume control is not possible through this menu). Scrolling over the time/icon area of the status menu will adjust the system volume. This is very convenient for desktops or setups without a rotary encoder/dial who want quick yet precise volume control.

Other than volume control with the mouse, you can also control it through the quicksettings menu. To open this, press control+super+Z. This opens as an *aside status widget* which means your screen darkens (you cannot click outside of the widget) and you get automatic keyboard control of the widget. You can use your arrow keys and space/enter to select any options while inside of this menu. The quicksettings menu gives you fast access to volume & brightness controls, as well as a simple audio output sink selector.

<img alt="image" src="https://github.com/user-attachments/assets/c8345ff6-98a8-4602-bbce-f5c4198a5fb7" />

Next, you can press control+super+X to open the Bluetooth device menu. When you first open the menu, you'll see a big bluetooth button and no listed devices. This just means that Bluetooth is off to save battery. Simply press space/enter and Bluetooth will be powered on and your saved devices will be shown automatically. 

<img alt="image" src="https://github.com/user-attachments/assets/beb1d084-46f2-4227-b66d-edffe08e8636" />

You can press control+super+C to open the network menu (do you see the key pattern yet?). I'll admit that this is probably one of the slowest menus because of the reloading time but it is pretty full-featured, allowing you to connect to saved networks quickly and allows you to connect to locked networks as well. It integrates nicely with iwd as well!

Note that in the preview below, I've blurred the network names for privacy. Note that if you enable steamer mode, this list will pop up with a warning, preventing you from seeing the list while streaming.

<img alt="image" src="https://github.com/user-attachments/assets/300f3456-aea8-44f4-b0e3-3541e1d57e65" />

Finally, you can press control+super+V to open the calendar. It's quite basic and deviates from the traditional arrow button control - you have to use tab/shift+tab and space/enter to switch between months and years. This is because we're using the built in Gtk.Calendar widget.

<img alt="image" src="https://github.com/user-attachments/assets/48df85c2-3918-41e2-b0e6-c8a266d30d70" />

## Launcher

Super+space opens the launcher. It has a really cool background which takes the wallpaper, blurs it, and applies a nice little border. You'll see that this is consistent with the recording and clipboard menus as well. The launcher can only open apps (fuzzy search) and certain apps may not be visible if focus mode is enabled.

<img alt="image" src="https://github.com/user-attachments/assets/f383a197-f822-4d49-b3f1-76bc054250e3" />

<img alt="image" src="https://github.com/user-attachments/assets/f331cab6-743e-4ae9-8bdc-c42ea1825fcf" />

## Sidebar Chat (no longer included in new versions of the shell)

This feature has been removed in place of the new sideview service integrating Claude or your favorite web-based AI service.

~~Originally using HCAI (Hack Club's free AI service), I've switched over to Groq inference since it is faster, more reliable, and also free. Unfortunately, Claude Pro does not offer API access at this time so I can't integrate that into the system without using a webview (which I might switch to eventually). You can delete & expand the chat through the buttons on the top. This is mostly useful for quick questions and study help.~~

<img alt="image" src="https://github.com/user-attachments/assets/144d1095-dd80-4093-8351-221420e9ee54" />

<img alt="image" src="https://github.com/user-attachments/assets/d925e4d1-669a-4628-bc24-d2c8e7ab16f7" />

## Clipboard manager

Super+V opens the clipboard history. You can quickly copy the 2nd to last entry here with C, or select an old entry or even edit past screenshot images with E. By default the last 20 clipboard entries are saved. If streamer mode is enabled, only the first two clipboard entries are shown for privacy.

<img alt="image" src="https://github.com/user-attachments/assets/31581e32-aae7-4835-8478-efdac1518440" />

## Lockscreen

When you sleep or lock your computer, you will see a very basic PAM lockscreen. It is written with ags and intentionally does not blur the background for privacy purposes. It is not very secure, so you should aim to use a disk encryption lock instead for most purposes. However, it is effective and fast.

<img alt="image" src="https://github.com/user-attachments/assets/91951e23-c95b-45fa-a962-13126fab3c9a" />

## Notifications

By default, you'll get system sync notifications if you have not synced the computer with the homelab. If you've synced and your downloads folder is large, you'll get prompted to clean out your downloads. Notifications will appear as normal from apps like Discord and Thunderbird and they do have action buttons. Note that there is no 'close notification' button - you must use super+C to clear the last notification. 

<img alt="image" src="https://github.com/user-attachments/assets/379e63ff-9551-4f68-8f90-6d437fb5ed9a" />

<img alt="image" src="https://github.com/user-attachments/assets/8a40ffee-1645-4ca9-b1fb-536a943ffade" />

## OSD

The OSD appears quickly when you modify your brightness or volume. It's especially useful for when using the mousewheel/rotary encoder or keyboard controls.

<img alt="image" src="https://github.com/user-attachments/assets/43771136-607e-4807-bac4-623588b7df9f" />

## Power menu

Using super+shift+S opens the power menu. You can't actually click any of these buttons, but instead must use a keycode corresponding to a power action. S = (s)leep, Q = shutdown/(q)uit, R = (r)estart, L = (l)ock. 

<img alt="image" src="https://github.com/user-attachments/assets/d93eccec-483c-4727-9650-dd90e3a8d132" />

## Sideview

The sideview window is a built in webkit-powered webview that allows you to quickly access commonly used websites like an AI chat (Claude) or a planning app or documentation sites. This enables you to not have to keep a browser open for these tasks, and it'll persist on the side throughout workspaces. It's width is adjustable and webviews are cached so that you can reopen them quickly. If you need additional memory, you can destroy them and they won't load until accessed.

<img alt="image" src="https://github.com/user-attachments/assets/e7e3371f-720c-47ae-a55b-92d1ae3b674b" />

<img alt="image" src="https://github.com/user-attachments/assets/34b2414e-ebc9-4357-b208-946e0bc9fbdf" />


## Record menu

Screen recording is super easy, and you can even clip (up to the last 30s) too. Open the menu with super+R and press C to clip the last 30 seconds. Press q to adjust the quality (between medium and ultra) and r to toggle microphone recording. Then press space to start recording, and a recording indicator will appear in the status menu. When you're done, the video will be automatically available in your clipboard and you'll get a notification to view the clip or open the folder where it's stored!

<img alt="image" src="https://github.com/user-attachments/assets/8dbbc0c8-7dac-45ad-89b5-2979435ade61" />

<img alt="image" src="https://github.com/user-attachments/assets/c143adf3-790e-4652-9768-d99913724e04" />

<br>
<img alt="image" src="https://github.com/user-attachments/assets/5078e5ea-e124-4f88-a4b3-58dfcb15cf03" />

## Workspace view

When you switch workspaces, the workspace view will be shown on the top left briefly before flying out. It gives you a quick, rough view of your workspace placement and active/empty workspaces. It appears on the active monitor and cannot be toggled permanently unlike the status menu. The blue tile is active, while light gray tiles are occupied and dark gray tiles are unoccupied.

<img alt="image" src="https://github.com/user-attachments/assets/04de7925-744b-49f4-ab89-877a6b5b77f8" />

## Emoji picker

Probably the most simple widget of them all, pressing super+. opens the emoji picker which is literally just a Gtk.Entry with emoji entry support. You can either type directly in the widget or click the emoji icon to open up a larger view. Upon entering an emoji, the widget automatically closes and saves the emoji to your clipboard automatically.

<img alt="image" src="https://github.com/user-attachments/assets/a7a8192c-ea29-4a2d-a278-fe84df6b5482" />

That's about it for shell features! As you can see, it's highly keyboard-focused with few mouse options. Try it out!

## Other useful features

Press super+L to toggle dark/light them globally. This does not change the shell but it'll update GTK apps and Zen to use that theme. You can also use super+B to toggle the blue light filter. These two options work great if you're outside and want to increase readabilty.

You can also use super+T to toggle focus mode. Use a Pomodoro timer in tandem with this feature to prevent yourself from opening social media apps like Discord so you can lock in. This is denoted by a flag icon in the status menu.

Use super+S to toggle streaming mode, which is meant for when you're streaming on Discord or Twitch and don't want others to see your wifi menu or notifications by accident. This is mostly for privacy purposes. This is denoted by a bell strikethrough icon in the status menu.

<img alt="image" src="https://github.com/user-attachments/assets/f4fcd224-8f06-45e9-a0ff-82e21f2b2444" />

***

I highly recommend reading [Keybinds](https://github.com/AmazinAxel/flake/wiki/Keybinds) next.
