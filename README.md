# Underwater Photo Fix

![Underwater Photo Fix](https://raw.githubusercontent.com/sabertoothlyon/portfolio/master/images/underwater.jpg)

Bring back the reds the ocean took.

- Drop in a dive photo or video
- Mask the subject so it warms up fully while the water stays blue
- Before/after and split comparison, fine-tune like a dive light

Live: https://sabertoothlyon.github.io/underwater/
- Big photos (panoramas, 48 MP) are scaled to the device GPU limit for preview/export instead of failing silently
- Auto fix tells deep-blue scenes (blue >> green, almost no red recorded) from cyan-cast reef shots: the first get an exposure/contrast lift with the blue tamed, the second get red compensation from the green channel and neutralized sand
