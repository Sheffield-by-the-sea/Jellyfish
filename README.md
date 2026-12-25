# The Sheffield-by-the-Sea EMF2026 audio-reactive light-up Jellyfish! 
Everything you need to print parts, order circuit boards, and flash the firmware is here. 

![Completed Jellies](images/JellyBloomTest.jpeg)

There is an excellent write-up on the project over at [Pimoroni Learn](https://learn.pimoroni.com/article/building-sound-reactive-jellyfish)


## About the project 

These Jellyfish are the brainchild of Alex ([Mastodon](https://mastodon.social/@GlitchEngine), [GitHub](https://github.com/AlexJMcIntyre)) and were created with a little help (and a not so little amount of sewing) from friends. 

They were created for display at [Electromagnetic Field](https://www.emfcamp.org) but would look good basically anywhere.

This project contains everything you need to make a Jelly of your very own, including the 3D print files, firmware and optional (but encouraged) circuit boards. 

## Hardware

As this is microcontroller code it is very dependent on the hardware, which in this case is the [Raspberry Pi Pico 2 W
](https://shop.pimoroni.com/products/raspberry-pi-pico-2-w?variant=54852252991867).

We don't use the wireless functionality of Pico 2 W in this project so we could have used the non-wireless version. However, using the 'W' version means we have the option to repurpose the Jellyfish as smart lighting, notification lights or other fun connected projects after the festival.

## Power
To reduce the initial power consumption when the jellyfish is plugged in, we keep the WS2812 LEDs off for the first second and limit their brightness to 50%.
My inexpensive USB measuring device (KEWEISI V20) recorded a consumption of 14 mAh over 10 minutes. For my 2600 mAh 18650 Li-ion cell, this would mathematically translate to a runtime of approximately 30 hours.
In noisy environments, it will be more.
Note: This is not a hard current limit! If you're using a power bank, make sure it can supply enough current.
That said, I'm using one of the cheapest single-cell power banks myself, and it works just fine. So don't worry too much!
The 50% brightness limit is primarily intended to extend battery life. If you don't need this restriction, you can change it in jell_led.cpp.

## License

This project is licensed under the MIT License - see the LICENSE.md file for details

## Acknowledgments

- [Pimoroni](https://shop.pimoroni.com) - for providing us with a few parts salvaged from their floor 
