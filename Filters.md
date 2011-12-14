# Filters

Thumbor (as of 2.0) has support for image filters. Filters usually apply some post-processing to the images and they can be chained and applied in order.

Currently it has the following built-in filters:

* Brightness
  * brightness(x) where -100 <= x <= 100
* Contrast
  * contrast(x) where -100 <= x <= 100
* Noise
  * noise(x) where 0 <= x <= 100. Adds some noise to the image, x is the amount of noise applied.
* RGB
  * rgb(r,g,b) where -100 <= r,g,b <= 100. Increment or decrement individual color components for each pixel.
* Round Corner
  * round_corner(a|b,r,g,b) where 0 <= a <= width/2, 0 <= b <= height/2.