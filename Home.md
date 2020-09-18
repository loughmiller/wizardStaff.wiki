The **Wizard Staff** is an LED art project I built for burning man.  My playa name is Wizard, and every wizard needs a staff, so naturally I was required to build one.  I'm using the wiki as a wiki/blog.  Blog entries are linked in the sidebar over there -->

# Timeline / Overview
The staff is mostly just a stick with LEDs, but it has a couple of extra features.  So far, every staff has supported both sound reactivity to go with the music and "color stealing."   Color stealing uses an RGB sensor chip to read the color of whatever it's touching, relay that color to the staff, and then the staff turns that color.  It's a fun trick.

## Mark I
### 2017
I built the first Wizard Staff for the 2017 burn.  This is me making final tweaks before my first night out with it:

![Mark I](https://github.com/loughmiller/wizardStaff/blob/master/media/2017-08-26-mark-I-tuning.jpg?raw=true)

It broke less than 24 after I arrived.  PVC should not be used for structural applications.  However, I was able to repair it to last through the week.  

![Mark I Broken](https://github.com/loughmiller/wizardStaff/blob/master/media/2017-08-27-mark-I-broken.jpg?raw=true)

It came in at a solid 12lbs, and while it was cool, I was tired of carrying it around by the end.

Specs:
|||
|---|---|
| LEDs | 360 |
| Batteries | 4 x 18650 |
| Battery Life | 12 hours |
| Weight | 12 lbs |


## Mark II
### 2018

[![Mark II - 2018 Burning Man Demo](https://img.youtube.com/vi/S0FuzwLwwU0/0.jpg)](https://youtu.be/S0FuzwLwwU0)

2018 came and I rebuilt the staff from the ground up.  Structurally, I moved away from wood and PVC to an aluminum tube.  Software and hardware were upgraded.  I built a Lithium Ion battery back from scratch to power it.  My primary goal was reduced weight, but I also was able to make it more durable and more than triple the LEDs.  This was a hugely improved staff.

|||
|---|---|
| LEDs | 1312 |
| Batteries | 4 x 18650 |
| Battery Life | 3.5 hours |
| Weight | ~3 lbs |
| fps | 17 |

### 2019
2019 was all about software improvements.  Having more time to grok the FFT instructions and get a better fundamental understanding of how notes relate to frequencies (it's exponential, not linear), I was able to improve the sound reactivity to make it more "in sync" with the music.  During the 2019 improvements, I realized the staff was only running about 17 frames/sec.  This really inhibited the visualizations, so for 2020 my goal was speed.

## Mark III
### 2020
I initially set out to improve the frame rate performance of the staff and increase battery life.  However, I ran across some denser LEDs, and I bought a 3D printer in early 2020, so I wanted to print some parts for the staff to reduce the "jank factor" a bit.  The battery pack and electronics package were both very hacky solutions in the Mark II staff.  This led to the decision to rebuild from scratch yet again.

Target specs for the Mark 3:
|||
|---|---|
| LEDs | 2000 |
| Batteries | 9 x 18650 |
| Battery Life | 6 hours |
| Weight | ~4 lbs |
| fps | 120 |

Additional lights and additional runtime targets require adding more batteries, so I've added a bit of weight.  I'm currently mid-rebuild and am trying to update with blog entries on the right hand side above.

Latest video:

[![Mark III - LEDs Attached!](https://img.youtube.com/vi/mCLYP1BWumM/0.jpg)](https://www.youtube.com/watch?v=mCLYP1BWumM)