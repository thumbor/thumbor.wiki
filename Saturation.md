## Saturation

### Usage

saturation(percentage)

### Description

Scales the color saturation of an image based on the given percentage.

### Arguments

percentage - Expects a decimal percentage, probably between 0.0 and 2.0. A value of 0.0 yields a grayscale image, 1.0 the original image, and 2.0 an image twice as saturated.

### Example

Without filter
![before_saturation](https://cloud.githubusercontent.com/assets/51312/5078523/70ced444-6e7b-11e4-9dea-40a3a7b02f16.jpg)

With filter
![after_saturation](https://cloud.githubusercontent.com/assets/51312/5078527/76e561cc-6e7b-11e4-90fe-e12e2994299b.jpg)

http://thumbor-server/filters:saturation(0.20)/some/image.jpg