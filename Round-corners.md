Usage: round_corners(a|b,r,g,b)

## Description

This filter adds rounded corners to the image using the specified color as background.

## Arguments

a|b - amount of pixels to use as radius. The argument b is not required, but it specifies the second value for the ellipse used for the radius.

## Examples

* http://thumbor-server/filters:round_corners(20,255,255,255)/some/image.jpg
* http://thumbor-server/filters:round_corners(20|40,0,0,0)/some/image.jpg

[[tom_before_brightness.jpg|frame|alt=Picture before the rounded corners filter]]

[[tom_after_round.jpg|frame|alt=Picture after rounded corners]]