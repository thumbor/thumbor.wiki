# Usage

Using thumbor is really straightforward. There's a single endpoint for retrieving images. It is a **VERY** configurable endpoint, though.

## Endpoint Form

> **http://_<thumbor-server>_/AxB,CxD/-Ex-F/HALIGN/VALIGN/SMART/_<image-uri>_**

* _<thumbor-server>_ is the address of the service currently running;
* AxB,CxD means manually crop the image at top-left point AxB and bottom-right point CxD;
* -Ex-F means resize the image to be ExF of height per width size. The minus signs mean flip horizontally and vertically;
* HALIGN is horizontal alignment of crop;
* VALIGN is vertical alignment of crop;
* SMART means using smart detection of focal points;
* _<image-uri>_ is the public URI for the image you want resized.