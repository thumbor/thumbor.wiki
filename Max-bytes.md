Usage: max_bytes(number-of-bytes)

## Description

This filter automatically degrades the quality of the image until the image is under the specified amount of bytes.

## Arguments

number-of-bytes - The maximum number of bytes for the given image.

## Example

http://thumbor-server/filters:max_bytes(40000)/some/image.jpg

[[tom_before_brightness.jpg|frame|alt=Picture before the max_bytes filter]]

[[tom_after_max_bytes.jpg|frame|alt=Picture after 10000 max_bytes]]