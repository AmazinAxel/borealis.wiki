This flake has an entirely custom-coded shell built with ags which takes a very unique approach aimed for keyboard-oriented usability over having looks. Nonetheless I have made it follow a consistent Nord-themed design style, adopting the scrollwheel on elements where it's helpful.

## Status/aside area

The first thing you'll notice is that there is no bar or UI when the shell starts. Everything is controlled via keybinds, and by default everything is hidden.

To open the status area, press control+Z. This will persist on whichever monitor is active, and can have its visibility toggled with the same command.

<img width="189" height="526" alt="image" src="https://github.com/user-attachments/assets/81bb7af3-3d01-4e8a-9768-becb9dcaf735" />

Now, the cool thing about the status area is that there is actually no buttons! Nothing in the status menu is clickable. However, you may use your scrollwheel on either the mpris/mpd player to adjust `mpd` volume (this persists and is only for `mpd`! Mpris volume control is not possible through this menu). Scrolling over the time/icon area of the status menu will adjust the system volume. This is very convenient for desktops or setups without a rotary encoder/dial who want quick yet precise volume control.

Other than volume control with the mouse, you can also control it through the quicksettings menu. To open this, press control+super+Z. This opens as an *aside stauts widget* which means your screen darkens (you cannot click outside of the widget) and you get automatic keyboard control of the widget. You can use your arrow keys and space/enter to select any options while inside of this menu. The quicksettings menu gives you fast access to volume & brightness controls, as well as a simple audio output sink selector.

<img width="569" height="509" alt="image" src="https://github.com/user-attachments/assets/c8345ff6-98a8-4602-bbce-f5c4198a5fb7" />

Next, you can press control+super+X to open the Bluetooth device menu. When you first open the menu, you'll see a big bluetooth button and no listed devices. This just means that Bluetooth is off to save battery. Simply press space/enter and Bluetooth will be powered on and your saved devices will be shown automatically. 

<img width="420" height="519" alt="image" src="https://github.com/user-attachments/assets/beb1d084-46f2-4227-b66d-edffe08e8636" />

You can press control+super+C to open the network menu (do you see the key pattern yet?). I'll admit that this is probably one of the slowest menus because of the reloading time but it is pretty full-featured, allowing you to connect to saved networks quickly and allows you to connect to locked networks as well. It integrates nicely with iwd as well!

Note that in the preview below, I've blurred the network names for privacy. Note that if you enable steamer mode, this list will pop up with a warning, preventing you from seeing the list while streaming.

<img width="433" height="613" alt="image" src="https://github.com/user-attachments/assets/300f3456-aea8-44f4-b0e3-3541e1d57e65" />

Finally, you can press control+super+V to open the calendar. It's quite basic and deviates from the traditional arrow button control - you have to use tab/shift+tab and space/enter to switch between months and years. This is because we're using the built in Gtk.Calendar widget.

<img width="584" height="571" alt="image" src="https://github.com/user-attachments/assets/48df85c2-3918-41e2-b0e6-c8a266d30d70" />

# todo


## Other useful features

Press super+L to toggle dark/light them globally. This does not change the shell but it'll update GTK apps and Zen to use that theme. You can also use super+B to toggle the blue light filter. These two options work great if you're outside and want to increase readabilty.

You can also use super+T to toggle focus mode. Use a pomodoro timer in tandem with this feature to prevent yourself from opening social media apps like Discord so you can lock in. This is denoted by a flag icon in the status menu.

Use super+S to toggle streaming mode, which is meant for when you're streaming on Discord or Twitch and don't want others to see your wifi menu or notifications by accident. This is mostly for privacy purposes. This is denoted by a bell strikethrough icon in the status menu.

<img width="70" height="191" alt="image" src="https://github.com/user-attachments/assets/f4fcd224-8f06-45e9-a0ff-82e21f2b2444" />

<img width="70" height="191" alt="image" src="https://github.com/user-attachments/assets/b1718dd3-ddc2-4370-b369-0623a048d2aa" />


***

I highly recommend reading [Keybinds](https://github.com/AmazinAxel/flake/wiki/Keybinds) next.
