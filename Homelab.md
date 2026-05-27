As part of my past Flavortown submission, I have integrated my homelab flake into this monorepo of sorts. Discussion of how to set up your own homelab following this flake is available in the Installation and the Implicit Setup pages. This page will go into detail more about what this host does.

## It's a homelab

A homelab is a way for you to self-host services and things that you'd otherwise need other hosted services for. A homelab allows you to get away from the clutches of corporate greed (wherein this host specifically targets migration from Spotify, Microsoft (Github), and Google) by allowing you to have real control over your own data.

## It's a Pi Zero 2W

This is a very underpowered device. I've chosen it since I have a few laying around, and I thought it'd be fun to reuse a Daydream prize [(which included this kit)](https://www.amazon.com/dp/B075FLGWJL?th=1) towards another Hack Club program (and yes, I do plan on using my Orpheus Picos/Picoducky from [Flavortown](https://flavortown.hackclub.com/projects/8571) (which I got from submitting this Homelab project) towards Stardance)

<img src="https://github.com/user-attachments/assets/18c625f5-57e4-40f1-943f-32051a8c008c"/>

[*The outer case (which requires the acrylic plates) is available here*](https://cad.onshape.com/documents/bbe2d65cf6312f9e5a3048be/w/efd804d20185bdc5da277ea3/e/04839badd0cdbbd144aa88b6?renderMode=0&uiState=69a1db3dd9de8c36f6b51ffe) 

Seeing as the device has just half a gig of RAM, it doesn't make sense to run intensive programs or services. This device can't even build itself - you have to use remote deployments to update it. I have intentionally chosen lightweight services and programs for this server to run, and I have offloaded heavier tasks such as development and running Minecraft servers to my more powerful Pi 4B (bundled in this flake under the `alecdev` host).

<img src="https://github.com/user-attachments/assets/141c1ecd-eaa5-4202-8883-02e28bfd78da" />

*The `alecdev` host in a custom permapi case, running more resource-intensive services*

## USB architecture

The Pi Zero 2W has an SD card slot. It's convenient for writing an SD image to, but not so great for long-term storage given its limited read/write lifespan. As the Pi Zero 2W has an additional USB port, I've chosen to go for USB storage on this device. The SD card should ONLY be used for storing secrets and maybe a few logs here and there. Everything else must be stored on a storage medium which should be less prone to failure. (seriously - SD cards are really not durable)

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/f7ff6a65-ee7c-4f94-b252-c94f97417a9e" />

## Display

I had an old 1.44in Waveshare HAT I originally bought for my Pi 4B (for my previous homelab, running Debian) that I've now repurposed for this Pi. The HAT is the same across all Pi devices so it was just a matter of getting SPI output and GPIO working (which was probably one of the most painful parts - especially given that nixpkgs just dropped prepackaged Pi Zero-flavored kernels and I'm hesitant to pull in nix-hardware for such a small thing - eventually got it working with a simple dtoverlay).

If you are interested in this part of the server the most, you can actually read its C source code here: https://github.com/amazinaxel/homelab

## Pass store

todo
