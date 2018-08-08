If the smart mode of thumbor has been specified in the uri (by the /smart portion of it), thumbor will use it's smart detectors to find focal points.

thumbor comes pre-packaged with two focal-point detection algorithms: facial and feature. First it tries to identify faces and if it can't find any, it tries to identify features (more on that below).

## Facial Detection

For instructions on how to get facial detection coordinates see [Metadata Endpoint usage](https://github.com/globocom/thumbor/wiki/Usage#metadata-endpoint)

thumbor uses OpenCV ([[http://opencv.org]]) to detect faces. OpenCV returns the rectangle coordinates for the faces it identifies. Thumbor supports changing the file that OpenCV uses for identifying faces. We can see the algorithm in action below:

[[face_detection_original.jpg|frame|alt=Original image]]
[[face_detection_alt.jpg|frame|alt=Red rectangles are the areas identified as faces]]

After retrieving these squares from OpenCV, thumbor calculates the _center of mass_ of the image using _weighted average_.

Consider that OpenCV returned 3 squares at _(10, 10, 100, 100)_, _(150, 100, 100, 100)_, _(300, 300, 80, 50)_, being _(x, y, width, height)_, as such:

[[faces_found_example.png|frame|alt=Faces at 10x10, 150x100, 300x300]]

In order to find the _center of mass_ for all the faces, we must first find the center and weight of each rectangle. We define weight in this scenario as the area of the rectangle.

So, for the faces in our example (**_x_**,**_y_** being the coordinates of the rectangle's center and **_z_** the rectangle weight):

**Face 1** - \(x = 10 + 100 / 2 = 60\), \(y = 10 + 100 / 2 = 60\), \(z = 100 * 100 = 10000\)

**Face 2** - \(x = 150 + 100 / 2 = 200\), \(y = 100 + 100 / 2 = 150\), \(z = 100 * 100 = 10000\)

**Face 3** - \(x = 300 + 80 / 2 = 340\), \(y = 300 + 50 / 2 = 325\), \(z = 80 * 50 = 4000\)

In order to find the _center of mass_ we'll do a _weighted average_ of the X and Y coordinates of the faces using:

**Horizontal Axis - X** \(((60 * 10000) + (200 * 10000) + (340 * 4000)) / 24000 = 165\)

**Vertical Axis - Y** \(((60 * 10000) + (150 * 10000) + (325 * 4000)) / 24000 = 141\).

(Thanks @jarnix for setting us straight on the docs math)

So for the faces found by OpenCV in that image we have the _center of mass_ of the picture being _165x141_.

### Using Focal Points for Cropping

After finding the center of mass we can use it as the focal point for cropping. Given an image of _800x600_ and a focal point at _165x141_, we need to determine the percentage that needs to be cropped from the top, bottom, left and right sides of the image.

To determine the percentage we use simple math to figure how far from the top and the left side the _center of mass_ is:

**From the left** - \(165 / 800 * 100 = 20.62\%\)

**From the top** - \(141 / 600 * 100 = 23.50\%\)

Using the same example from the [[Crop and resize algorithms]] page, we need to crop _300px_ out of the height of the image. In possession of the percentages of crop above, we can calculate how much we need to crop out of the top and bottom with:

**Top** - \(300 * 0.235 ~= 70\)

**Bottom** - just subtract top (_70px_) from the amount of crop (_300px_) - \(300 - 70 = 230\)

So, now we know we have to remove _70px_ out of the top of the picture and _230px_ out of the bottom of the picture. In an _800x600_ picture, that means cropping from _(0, 70)_ to _(800, 370)_, resulting in an _800x300px_ image.

Assuming we would crop 300px horizontally, the cropping would be:

**Left** - \(300 * 0.2062 ~= 61\)

**Right** - just subtract left (_61px_) from the amount of crop (_300px_) - \(300 - 61 = 239\)

In an image of _800x600_, that means cropping from _(61, 0)_ to _(561, 600)_, resulting in a _500x600px_ image. This would not be the case for this image, though.

## Feature Detection

If no faces are found in the picture, we still try to find important features in the image, provided by the Good Features to Track Algorithm in OpenCV ([[http://bit.ly/evAU95]]).

According to OpenCV documentation, this algorithm finds _"important"_ corners in the image. It then returns a list of _(x, y)_ values.

We can see the detection taking place in the following images:

[[feature_detection_original.jpg|frame|alt=Original image]]
[[feature_detection.jpg|frame|alt=The points identified by the good features algorithm]]

The cropping based in these features is analogous to the face one, except that all points have a weight of **_1.0_** and are already their centers.

Let's consider that we found **3** feature points: _10x15_, _30x40_, _25x60_. To find the center of mass we would do \((10 + 30 + 25) / 3 ~= 22\) to find the horizontal component and \((15 + 40 + 60) / 3 ~= 39\) for the vertical one. This means that our center of mass in this scenario is **_22x39_**.

Given an image of _800x600_ and a center of mass of _22x39_, let's find the left and top percentages:

**From the left** - \(22 / 800 * 100 = 2.75\%\)

**From the top** - \(93 / 600 * 100 = 6.50\%\)

Assuming we are cropping _300px_ of the height, we'll crop top and bottom according to:

**Top** - \(300 * 0.0275 ~= 9\)

**Bottom** - just subtract top (_9px_) from the amount of crop (_300px_) - \(300 - 9 = 291\)

In an image of _800x600_, that means cropping from _(0, 9)_ to _(800, 309)_, resulting in a _800x300px_ image.

If we were cropping _300px_ of the width instead, we would crop left and right according to:

**Left** - \(300 * 0.065 ~= 20\)

**Right** - just subtract left (_20px_) from the amount of crop (_300px_) - \(300 - 20 = 280\)

In an image of _800x600_, that means cropping from _(20, 0)_ to _(520, 600)_, resulting in a _500x600px_ image.