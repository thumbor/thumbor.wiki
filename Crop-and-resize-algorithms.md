thumbor tries to perform the least amount of cropping possible to resize your image to the exact size you specified, without changing the aspect of it.

### Cropping the image

Before resizing the image, thumbor crops it so it has the same aspect as the desired dimensions. Let's see an example to clarify this concept.

Consider an 800x600 (width x height, in pixels) image and say we want a 400x150 thumbnail of it. The first thing thumbor needs to do is calculate the proportion of the images:

\[800 / 600 = 1.333\]
\[400 / 150 = 2.666\]

Now that they don't match, thumbor defines if the image needs horizontal or vertical cropping. We never crop both ways, since we don't need to. Here's an example of how thumbor would crop width or height using centered alignment:

[[crop-width-height.png]]