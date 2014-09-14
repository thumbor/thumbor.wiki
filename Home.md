[[logo-thumbor.png|frame]]

http://thumbor.org

[<img src="https://secure.travis-ci.org/thumbor/thumbor.png?branch=master">](http://travis-ci.org/thumbor/thumbor) [![PyPi version](https://pypip.in/v/thumbor/badge.png)](https://crate.io/packages/thumbor/) [![PyPi downloads](https://pypip.in/d/thumbor/badge.png)](https://crate.io/packages/thumbor/)

# What people say about thumbor

#### "Thumbor made our lives better. We moved to Thumbor and now, we cannot live without it" - From [Properati](http://www.properati.com.ar/).

#### "Thumbor allows Yipit to iterate quickly on new designs. Our initial Thumbor installation took less than an hour to set up, and we haven't had to spend much time thinking about it since then." - From [Yipit](http://yipit.com/).

#### "With Thumbor we can quickly iterate and make changes to our layouts serving the optimal image format each time. Thumbor is awesome!" - From [oony](http://oony.com)

#### "Thumbor helps us in decoupling applications from our storage backend. We were able to move from a centralized NFS storage to a distributed storage with a simple plug-in. Thumbor is really comfortable for Ops." - From [Viadeo](http://viadeo.com)

# What's Thumbor

Thumbor is a smart imaging service. It enables on-demand crop, resizing and flipping of images.

It features a VERY smart detection of important points in the image for better cropping and resizing, using state-of-the-art face and feature detection algorithms (more on that in [[Detection Algorithms]]).

Using thumbor is very easy (after it is running). All you have to do is access it using an URL for an image, like this:

**http://thumbor-server/unsafe/300x200/smart/s.glbimg.com/et/bb/f/original/2011/03/24/VN0JiwzmOw0b0lg.jpg**

That URL would show an image of the big brother brasil participants in 300x200 using smart crop. There are several other options to the image URL configuration. You can check them in the [[Usage]] page. For more details on the /unsafe part of the URL, check the [[Security]] page.
 
The safe url for the above URL would look like (check [[Security]] for more details):

**http://thumbor-server/K97LekICOXT9MbO3X1u8BBkrjbu5/300x200/smart/s.glbimg.com/et/bb/f/original/2011/03/24/VN0JiwzmOw0b0lg.jpg**

# WARNING

> Release 4.0.0 introduces a breaking change if you are using either the GraphicsMagick or the OpenCV Imaging engines. Please read the [[Release Notes]] for more information.

### [Want to know how many kb thumbor would save for your website?](http://thumborize.me)
### [[Getting Started]]
### [[Who's using it]]

## Installing
* [[Requirements]]
* [[Installing]]

## Usage
* [[Usage]]
* [[Running]]
* [[Configuration]]
* [[Logging]]

## Security and Hosting
* [[Security]] 
* [[Hosting]]
* [[Scaling Thumbor]]

## Uploading Original Pictures (new API)
* [[How to upload images]]

## Uploading Original Pictures (old API)
* [[How Upload works in thumbor]]
* [[Creating my own Storage]]
* [[Posting, Putting and Deleting]]

## Crop, Resize, Detection and Filters
* [[Crop and Resize Algorithms]] and [[Detection Algorithms]]
* [[Enabling Detectors]] and [[Available Detectors]]
* [[Custom Detection]]
* [[Lazy Detection]] and [[Available Lazy Detectors]]
* [[Filters]]

## Thumbor Extensible Parts
* [[Image Loader]] and [[Image Storage]]
* [[Result Storage]]
* [[Custom Error Handling]]
* [[Libraries]]
* [[Plugins]]

## Others
* [[Release Notes]]
* [[Licensing]]
* [[Hacking on thumbor]] - If you want to extend thumbor go here!
* [[The Team]]
