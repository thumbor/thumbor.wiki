Usage: fill(<color>)

## Description

This filter permit to return an image sized exactly as requested wherever is its ratio by filling withj predetermined color the missing parts. Usually used with "fit-in"

## Arguments

* color - the color code (like in HTML) or hexadecimal rgb experession


## Example

http://localhost:8888/unsafe/fit-in/300x300/filters:fill(blue)/https://github.com/globocom/thumbor/wiki/tom_before_brightness.jpg

http://localhost:8888/unsafe/fit-in/300x300/filters:fill(f00)/https://github.com/globocom/thumbor/wiki/tom_before_brightness.jpg

[[eagle_after_sharpen.jpg|frame|alt=Picture after the sharpen filter]]

http://localhost:8888/unsafe/fit-in/300x300/filters:fill%28add8e6%29/https://github.com/globocom/thumbor/wiki/tom_before_brightness.jpg
