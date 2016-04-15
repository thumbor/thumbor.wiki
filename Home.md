[[logo-thumbor.png|frame]]

http://thumbor.org

[![Travis CI Badge](https://api.travis-ci.org/thumbor/thumbor.svg?branch=master)](http://travis-ci.org/thumbor/thumbor)
[![PyPi version](https://img.shields.io/pypi/v/thumbor.svg)](https://crate.io/packages/thumbor/) [![PyPi monthly downloads](https://img.shields.io/pypi/dm/thumbor.svg)](https://crate.io/packages/thumbor/)

# This wiki is outdated. for the latest docs go to [Thumbor Docs](http://thumbor.readthedocs.org/en/latest/index.html)

# What's Thumbor

Thumbor is a smart imaging service. It enables on-demand crop, resizing and flipping of images.

It features a VERY smart detection of important points in the image for better cropping and resizing, using state-of-the-art face and feature detection algorithms (more on that in [[Detection Algorithms]]).

Using thumbor is very easy (after it is running). All you have to do is access it using an URL for an image, like this:

**http://thumbor-server/unsafe/300x200/smart/s.glbimg.com/et/bb/f/original/2011/03/24/VN0JiwzmOw0b0lg.jpg**

That URL would show an image of the big brother brasil participants in 300x200 using smart crop. There are several other options to the image URL configuration. You can check them in the [[Usage]] page. For more details on the /unsafe part of the URL, check the [[Security]] page.
 
The safe url for the above URL would look like (check [[Security]] for more details):

**http://thumbor-server/K97LekICOXT9MbO3X1u8BBkrjbu5/300x200/smart/s.glbimg.com/et/bb/f/original/2011/03/24/VN0JiwzmOw0b0lg.jpg**

### [[Getting Started]]
### [Who's using it](http://thumbor.readthedocs.org/en/latest/whos_using_it.html)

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
* [[Optimizers]]
* [[Libraries]]
* [[Plugins]]
* [[Url Signer]]

## Others
* [[Release Notes]]
* [[Licensing]]
* [[Hacking on thumbor]] - If you want to extend thumbor go here!
* [[The Team]]