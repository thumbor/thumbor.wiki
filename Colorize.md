## Colorize

### Usage

colorize(redPercentage, greenPercentage, bluePercentage, fillColor)

### Description

Blends the fill color with the image pixels.

### Arguments

redPercentage - The percentage of the fill color to blend per pixel. Excepts an integer. Can range from -100 to 100.
greenPercentage - The percentage of the fill color to blend per pixel. Excepts an integer. Can range from -100 to 100.
bluePercentage - The percentage of the fill color to blend per pixel. Excepts an integer. Can range from -100 to 100.
fillColor - A 6 digit hex value for the fill color.

### Example

Without filter:
![colorize_before](https://cloud.githubusercontent.com/assets/51312/5078393/6cf7e7ee-6e7a-11e4-9231-8ae1d349a98d.png)

With filter:
![colorize_after](https://cloud.githubusercontent.com/assets/51312/5078396/7403adf2-6e7a-11e4-97ff-0f948b50e92b.png)

http://thumbor-server/filters:colorize(35,40,50,79A8B2)/some/image.jpg