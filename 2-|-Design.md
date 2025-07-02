# Conceptual Design

## Requirements

# Mechanical Design

## Size

## Reflector

# Electrical Design

## LED

I originally intended to use [these 3–9 W RGB LEDs from Adafruit](https://www.adafruit.com/product/2524), but the lack of a white channel worried me. Using red, green, and blue LEDs simultaneously to produce "mixed" white light works in a pinch, but a proper white LED looks much nicer and consumes less power.

Instead, I used [4(ish) W CHANZON 8-pin RGBW LEDs](https://a.co/d/f1eBwvx). They have a similar package to the Adafruit LEDs -- I couldn't find much information about it so I'm not sure if this is a standard LED package or if they might come from the same manufacturer. The 8-pin package is convenient since each of the four RGBW channels has its own anode and cathode exposed. Making them common anode or common cathode is as simple as soldering the corresponding pins together. I say "4(ish) W" because the product title and description say 4W multiple times, but the provided datasheet (well, the provided JPEG of one single table of data, of which one row pertains to this LED...) lists it as 3W. Adding up the listed figures ($`V_{f,R} = 2.0 \textendash 2.2 \mathrm{V}; \ V_{f,GBW} = 3.0 \textendash 3.2 \mathrm{V}; \ I_{f,ALL} = 280 \textendash 350 \mathrm{mA}`$) gives a maximum of 4.13 W, but I'm not optimistic about their lifespan running at maximum power output.

CHANZON sells small hexagonal heat sinks for mounting these LEDs which also break the 8 LED pins out to solder pads. I purchased some and found them helpful for testing and debugging, but ultimately did not use them as part of the final product. Moreover, their small size should have an early hint to me that my plans for heat sinking were overkill, but alas...

## Power

While I initially prioritized the ability to plug a light into a USB-C charging cable to charge the internal lithium battery, I realized that this requires the light to be 'benched' until it's charged, so I would need to build multiple spare lights to swap in as others charged. Instead, using easily removable batteries means when a light dies, the dead batteries can be swapped for fresh ones, and the light can be running again within seconds while the dead batteries charge. This requires extra batteries rather than additional lights (which would require batteries anyways!).

I intended for the light to be powered by lithium ion batteries -- perhaps 18650 cells. However, after considering several different design concepts, I concluded that using rechargeable AA batteries was a cheaper and simpler solution.

The lights need to be battery-powered, but I also consider it important that they accept power from the USB-C port.
- Being unable to program, debug, or demo a light because its batteries are dead/removed would be extremely inconvenient.
- While I did not ultimately include battery charging circuitry on the PCB, ensuring power can be sourced from USB-C makes this a simpler future addition if needed.
- If the lifetime of the 4xAA batteries are insufficient, a high-capacity USB power bank can be used to power the light continuously for days at a time.

## GPIO

# Firmware Design

## Basic Firmware

## WLED