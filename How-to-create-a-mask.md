# How to create a mask using CreateMask
This page will walk you through the process of creating an accurate mask for a 3D UV resin printer using CreateMask software.

## What you will need
* A [multimeter](https://www.google.nl/search?q=multimeter).
* A [LDR](http://nl.farnell.com/c/optoelectronics-displays/photo-light-dependent-resistors-ldr) (light dependent transistor). Any will do.
* A mask-frame for your printers LCD screen. Like [this one for example for the Wanhao Duplicator D7](https://www.thingiverse.com/thing:2519936).
* A Windows computer.
* A version of [CreateMask](https://github.com/Devoney/CreateMask/Releases). _(You could also build it yourself using [Visual Studio](https://www.visualstudio.com/vs/community/) and downloading the repository.)_
* A set of homogeneous grey masks. Preferably with a pixel intensity difference of 16, or less, apart. (8 bit, so from 0 to 255). Thus 0,15,31,47,... up to 255.
* [Optional:] A holder for the LDR. This to make sure the LDR is always facing the LCD at the same angle. Preferably as orthogonal as possible. The holder should fit inside a hole of the mask-frame. Not every LDR has the same dimensions, so I didn't upload a design. It is easy to create and print one yourself.

## How it works
_(This describes an overview of the process. We will go over each step to take in detail in the next section.)_
First we will create a curve of the LDR with known mask intensities.



