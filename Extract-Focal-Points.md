Usage: extract_focal()

## Description

This filter only works when the original image is also a thumbor URL. It works by adding to the list of focal points the first explicit crop (in the format /LEFTxTOP:RIGHTxBOTTOM/) found in the original image.

After the explicit crop segment is found, this filter changes the original image to be the one found in the explicit crop segment.

## Example

[[https://upload.wikimedia.org/wikipedia/commons/thumb/2/22/Turkish_Van_Cat.jpg/546px-Turkish_Van_Cat.jpg|frame|alt=Original Image]]

Cat's eye cropped:

http://localhost:8888/unsafe/100x150:300x200/https://upload.wikimedia.org/wikipedia/commons/thumb/2/22/Turkish_Van_Cat.jpg/546px-Turkish_Van_Cat.jpg

[[extract1.jpg|frame]]

A bigger image based on above's crop with the extract_focal() filter:

http://localhost:8888/unsafe/300x100/filters:extract_focal()/localhost:8888/unsafe/100x150:300x200/https://upload.wikimedia.org/wikipedia/commons/thumb/2/22/Turkish_Van_Cat.jpg/546px-Turkish_Van_Cat.jpg

[[extract2.jpg|frame]]

Without the filter that would be the result:

http://localhost:8888/unsafe/300x100/localhost:8888/unsafe/100x150:300x200/https://upload.wikimedia.org/wikipedia/commons/thumb/2/22/Turkish_Van_Cat.jpg/546px-Turkish_Van_Cat.jpg

[[extract3.jpg|frame]]