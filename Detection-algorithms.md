If the smart mode of thumbor has been specified in the uri (by the /smart portion of it), thumbor will use it's smart detectors to find focal points.

thumbor comes pre-packaged with two focal-point detection algorithms: facial and feature. First it tries to identify faces and if it can't find any, it tries to identify features (more on that below).

## Facial Detection

thumbor uses OpenCV to detect faces. OpenCV returns the rectangle coordinates for the faces it identifies. Thumbor supports changing the file that OpenCV uses for identifying faces. We can see the algorithm in action below:

[[face_detection_original.jpg|frame|alt=Original image]]
[[face_detection_alt.jpg|frame|alt=The areas identified by haarcascade_frontalface_alt.xml]]

After retrieving these squares from OpenCV, thumbor calculates the _center of mass_ of the image using _weighted average_.

Consider that OpenCV returned 3 squares at _(10, 10, 100, 100)_, _(150, 100, 100, 100)_, _(300, 300, 80, 50)_, being _(x, y, width, height)_, as such:

[[faces_found_example.png|frame|alt=Faces at 10, 10 - 150, 100 - 300, 300]]

In order to find the _center of mass_ for all the faces, we must first find the center and weight of each rectangle. We define weight in this scenario as the area of the rectangle.

So, for the faces in our example (**_x_**,**_y_** being the coordinates of the rectangle's center and **_z_** the rectangle weight):

**Face 1** - \(x = (10 + 100) / 2 = 55\), \(y = (10 + 100) / 2 = 55\), \(z = 100 * 100 = 10000\)

**Face 2** - \(x = (150 + 100) / 2 = 125\), \(y = (100 + 100) / 2 = 100\), \(z = 100 * 100 = 10000\)

**Face 3** - \(x = (300 + 80) / 2 = 190\), \(y = (300 + 50) / 2 = 175\), \(z = 80 * 50 = 4000\)

In order to find the _center of mass_ we'll do a _weighted average_ of the X and Y coordinates of the faces using:

**Horizontal Axis - X** \(((55 * 10000) + (125 * 10000) + (190 * 4000)) / 24000 = 106\)

**Vertical Axis - Y** \(((55 * 10000) + (100 * 10000) + (175 * 4000)) / 24000 = 93\).

So for the faces found by OpenCV in that image we have the _center of mass_ of the picture being 106x93.

### Using Focal Points for Cropping

After finding the center of mass we can use it as the focal point for cropping. Given an image of 800x600 and a focal point at 106x93, we need to determine the percentage that needs to be cropped from the top, bottom, left and right sides of the image.

To determine the percentage we use simple math to figure how far from the top and the left side the _center of mass_ is:

**From the left**
\[106 / 800 * 100 = 13.25\]

**From the top**
\[93 / 600 * 100 = 15.50%\]

Using the same example from the [[Crop and resize algorithms]] page, we need to crop 300px out of the height of the image. In possession of the percentages of crop above, we can calculate how much we need to crop out of the top and bottom with:

**Top**
\[300 * 13.25 / 100 ~= 40\]

**Bottom** - just subtract top (40px) from the amount of crop (300px)
\[300 - 40 = 260\]

So, now we now we have to remove 40px out of the top of the picture and 260px out of the bottom of the picture. In an 800x600 picture, that means cropping from (0, 40) to (800, 340), resulting in an 800x300px image.

Had the algorithm decided to crop width instead, we would just use the left and right points, like this:

**Left**
\[300 * 15.50 / 100 ~= 47\]

**Right** - just subtract left (47px) from the amount of crop (300px)
\[300 - 47 = 253 \]

In an image of 800x600, that means cropping from (47, 0) to (547, 600), resulting in a 500x600px image. This would not be the case for this image, though.

## Feature Detection

If no faces are found in the picture, we still try to find important features in the image, provided by the Good Features to Track Algorithm in OpenCV (http://bit.ly/evAU95).

According to OpenCV documentation, this algorithm finds _"important"_ corners in the image. It then returns a list of (x, y) values being x the horizontal coordinate and y the vertical one.

We can see the detection taking place in the following images:

[[feature_detection_original.jpg|frame|alt=Original image]]
[[feature_detection.jpg|frame|alt=The areas identified by the good features algorithm]]

The cropping based in these features is analogous to the face one, except that all points have a weight of 1.0 and are already their centers.

Let's consider that we found 3 feature points: 10x15, 30x40, 25x60. To find the center of mass we would do \((10 + 30 + 25) / 3 ~= 22\) to find the horizontal component and \((15 + 40 + 60) / 3 ~= 39\) for the vertical one. This means that our center of mass in this scenario is 22x39.

Given an image of 800x600 and a center of mass of 22x39, let's find the left and top percentages:

**From the left**
\[22 / 800 * 100 = 2.75\]

**From the top**
\[93 / 600 * 100 = 6.50%\]

Assuming we are cropping 300px of the height, we'll crop top and bottom according to:

**Top**
\[300 * 2.75 / 100 ~= 9\]

**Bottom** - just subtract top (9px) from the amount of crop (300px)
\[300 - 9 = 291\]

In an image of 800x600, that means cropping from (0, 9) to (800, 309), resulting in a 800x300px image.

If we were cropping 300px of the width instead, we would crop left and right according to:

**Left**
\[300 * 6.50 / 100 ~= 20\]

**Bottom** - just subtract left (20px) from the amount of crop (300px)
\[300 - 20 = 280\]

In an image of 800x600, that means cropping from (20, 0) to (520, 600), resulting in a 500x600px image.