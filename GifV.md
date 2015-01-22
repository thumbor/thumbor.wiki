(EXPERIMENTAL)
Usage: gifv()

## Description

This filter converts a gif to a mp4 or webm.
filters:gifv() to mp4
filters:gifv(webm) to webm
Still has some issues with variable frame rate gifs.

## Arguments

format - nothing to generate mp4 and webm to generate webm.

## Example

http://thumbor-server/unsafe/300x200/filters:gifv()/some/image.gif

## Html Example

```html
  <video autoplay loop id="video">
    <source type="video/mp4" src="http://thumbor-server/unsafe/filters:gifv()/some/image.gif">
    <source type="video/webm src="http://thumbor-server/unsafe/filters:gifv(webm)/some/image.gif">
  </video>
```
