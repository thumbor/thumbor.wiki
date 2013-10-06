# Thumbor Imaging Service

[<img src="https://secure.travis-ci.org/globocom/thumbor.png?branch=master">](http://travis-ci.org/globocom/thumbor) [![PyPi version](https://pypip.in/v/thumbor/badge.png)](https://crate.io/packages/thumbor/) [![PyPi downloads](https://pypip.in/d/thumbor/badge.png)](https://crate.io/packages/thumbor/) [![codeq](https://codeq.io/github/globocom/thumbor/badges/master.png)](https://codeq.io/github/globocom/thumbor/branches/master)

Thumbor is a smart imaging service. It enables on-demand crop, resizing and flipping of images.

It also features a VERY smart detection of important points in the image for better cropping and resizing, using state-of-the-art face and feature detection algorithms (more on that in [[Detection Algorithms]]).

Using thumbor is very easy (after it is running). All you have to do is access it using an URL for an image, like this:

**http://thumbor-server/unsafe/300x200/smart/s.glbimg.com/et/bb/f/original/2011/03/24/VN0JiwzmOw0b0lg.jpg**

That URL would show an image of the big brother brasil participants in 300x200 using smart crop. There are several other options to the image URL configuration. You can check them in the [[Usage]] page. For more details on the /unsafe part of the URL, check the [[Security]] page.
 
The safe url for the above URL would look like (check [[Security]] for more details):

**http://thumbor-server/K97LekICOXT9MbO3X1u8BBkrjbu5/300x200/smart/s.glbimg.com/et/bb/f/original/2011/03/24/VN0JiwzmOw0b0lg.jpg**

# WARNING

> The graphicsmagick engine has an issue with GIF images right now. Most GIF images will error out. We are working on a fix. If you need to update thumbor or graphicsmagick, we strongly recommend using PIL engine.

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