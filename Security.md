The thumbor team is very concerned about security and vulnerabilities of the service. Even though the team strive to cover most scenarios, if you know any flaws or vulnerabilities, please contact the team or create a ticket here.

## URL Tampering

Consider the following URL for an image: `http://some.server.com/300x300/smart/path/to/image.jpg`.

Now let's say that some malicious user wants to overload your service. He can easily ask for other sizes in loops or worse, like:

```
http://some.server.com/300x301/smart/path/to/image.jpg
http://some.server.com/300x302/smart/path/to/image.jpg
http://some.server.com/300x303/smart/path/to/image.jpg
...
http://some.server.com/300x9999/smart/path/to/image.jpg
...
http://some.server.com/9999x9999/smart/path/to/image.jpg
```

And that's not even counting varying the available options.

Other than that, the user can ask for images that do not exist, thus forcing us to perform useless http GET operations or filesystem operations.

We classified both scenarios above as **URL Tampering**.

### Stopping Tampering

In order to prevent users from tampering with the URL, thumbor provides a configuration called `SECURITY_KEY`. This is the key used to encrypt and decrypt the url.

The process is very straightforward. The web server that has the page using thumbor's image encrypts the url with the **SECURITY_KEY**. When end-users access the page and thus load the image, thumbor uses the same key to decrypt the image configuration and then processes it.

The secure endpoint looks like this: `/<some encrypted base64 string>/path/to/image.jpg`.

We keep the original path in the url for SEO reasons. thumbor also stores a hash of the original image path in the encrypted string. This serves the purpose of stopping users from using a valid encrypted options string with a different image then the one originally intended.