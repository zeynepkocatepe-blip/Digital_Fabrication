---
title: "Assignment 4: Building a Pinball Machine with Raspberry Pi Pico"
date: 2026-12-29
draft: false
assignment: 4
---

I made a small pinball machine with a Raspberry Pi Pico 2. There are two red buttons at the front, one for each flipper. I wanted to be able to change the path of the ball, so I made obstacles that I could move around the board.

## Getting the first servo to move

I connected the Pico to my Mac with a USB cable and opened Thonny. At first, Thonny was running Python on my Mac. I held down BOOTSEL while plugging in the Pico and tried to install MicroPython. The first time, it stopped at 17% and I got an input/output error.

I tried again and selected MicroPython (Raspberry Pi Pico) in Thonny. This time I could see “Raspberry Pi Pico2 with RP2350” in the shell. I connected the orange signal wire of my first SG90 servo to GP0. My first test just made it turn one way and then back again.

## Adding the buttons

I started with one button and one servo. I connected one side of the button to a GPIO pin and the other to GND. With `Pin.PULL_UP`, pressing the button gives me a 0. That’s why I used `== 0` in the code.

Then I added a second SG90 and another button. I used a mini breadboard to share connections between the two servos.

## Cutting the box

My teacher designed the wooden box. I used the design file to cut the pieces on the xTool laser cutter and assembled them myself. The wood was about 3 mm thick.

{{< figure src="IMG_5333.jpg" width="400" alt="Cutting the panel with the two button holes on the xTool" >}}

{{< figure src="IMG_5339.jpg" width="400" alt="The slots along the sides of the wooden panels" >}}

The two rectangular openings near the bottom are for the servos. The rest of the board has six rows of five plus-shaped holes. I used these holes to attach my obstacles.

{{< figure src="IMG_5340.jpg" width="400" alt="My assembled box before I added the parts" >}}

## Making the obstacles fit

I drew a small flower and a bigger wave in Onshape. The flower only needed one peg. I first planned to use two for the wave, but I changed it to three in an L shape: one at the top left and two in the row below it.

The hardest part was measuring the distance between the centers of the holes. There was nothing in the middle to measure from. So I measured from the left tip of one plus to the left tip of the next one. I did the same thing vertically using the top tips. I got **29.7 mm across** and **24.9 mm down**.

Each hole was about 10.2 mm across and the arms were 2.5 mm wide. I drew each peg using two overlapping rectangles, both 10 mm by 2.3 mm. That gave me a little extra room to fit the pegs into the wood.

My first wave looked too narrow. I changed it to 51 mm wide and 43 mm tall, then extruded it by 7 mm. I used Linear Pattern to make a second one. When I copied the peg sketch to the opposite face, some of the crosses ended up outside the wave. I had to check the direction of the sketch as well as the spacing. Turning it 90 degrees would swap the two distances.

{{< figure src="obstacles.png" width="600" alt="My obstacle designs" >}}

[My obstacle designs in Onshape](https://cad.onshape.com/documents/5287321e3c8ccf326da96bb3/w/3cc401465d4f7e59541a4720/e/e593a5624c17c82ddca32d7f?renderMode=0&uiState=6b336cad082871fe91dc34ef)

## Putting the flippers and electronics together

I sketched the flipper in Onshape with rounded ends and made it wider where it attaches to the servo. I 3D printed the flippers in black and the obstacles in pink.

{{< figure src="flippers.png" width="600" alt="My flipper designs" >}}

I also designed two balls with different diameters in Onshape to see which size would work better with the distance between the obstacles and the flippers.

{{< figure src="balls.png" width="400" alt="My pinball designs" >}}

I fitted the servos into the two openings and put the buttons through the front panel. Underneath the board, I taped down the breadboard and some of the wires.

{{< figure src="IMG_5562.jpg" width="600" alt="The Pico, mini breadboard, two servos and button wires under the board" >}}

[My flipper in Onshape](https://cad.onshape.com/documents/d0018ee91375488ee9d1ae7c/w/65c09e8af3a438dc7fb2a409/e/f20a7f0e2e819d9a0ce395eb?renderMode=0&uiState=6b336c74c6e24813a7a9b323) · [My pinball model in Onshape](https://cad.onshape.com/documents/ccb092d834d0425e872afbc5/w/90ae154b561f433c0ea4ff1a/e/4a6e598e668f6c1abc046317?renderMode=0&uiState=6b336c9045fdcb1e452acb82)

## Why the second servo needed different code

I originally used the same two values in the same order for both servos. Once I put the flippers on opposite sides, I needed one to turn clockwise and the other counterclockwise so both tips would go up. In this version I swapped 7100 and 2730 for servo 2 only.

MicroPython file

```python
from machine import Pin, PWM
from time import sleep

servo1 = PWM(Pin(0))
servo2 = PWM(Pin(1))

servo1.freq(50)
servo2.freq(50)

button2 = Pin(12, Pin.IN, Pin.PULL_UP)
button1 = Pin(18, Pin.IN, Pin.PULL_UP)

while True:
    if button1.value() == 0:
        servo1.duty_u16(7100)
    else:
        servo1.duty_u16(2730)

    if button2.value() == 0:
        servo2.duty_u16(2730)
    else:
        servo2.duty_u16(7100)

    sleep(0.02)
```

## My assembled pinball machine

{{< figure src="IMG_5622.jpg" width="500" alt="Two pink waves, two flowers and the black flippers above the red buttons" >}}

I put one wave in the top left and the other farther down on the right. I placed the flowers in the spaces between them. If I want to try a different layout, I can move the pink pieces without cutting another board.

One thing I still need to check is whether the flippers work when I plug the Pico in without my Mac. When I tried that, they didn’t move. I had been running the file from Thonny, so my next step is to check that it’s saved on the Pico itself as `main.py` and test both buttons again.
