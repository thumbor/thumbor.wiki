Usage: quality(amount)

## Description

This filter changes the overall quality of the JPEG image (does nothing for PNGs or GIFs).

## Arguments

amount - 0 to 100 - The quality level (in %) that the end image will feature. The default quality is 80 %.

## Example

http://thumbor-server/filters:quality(40)/some/image.jpg

[[tom_before_brightness.jpg|frame|alt=Picture before the quality filter]]

[[tom_after_quality.jpg|frame|alt=Picture after 10% quality]]