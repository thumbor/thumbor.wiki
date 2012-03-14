The thumbor team is very concerned about security and vulnerabilities of the service. Even though the team strive to cover most scenarios, if you know any flaws or vulnerabilities, please contact the team or create a ticket here.

## URL Tampering

Consider the following URL for an image: `http://some.server.com/unsafe/300x300/smart/path/to/image.jpg`.

Now let's say that some malicious user wants to overload your service. He can easily ask for other sizes in loops or worse, like:

```
http://some.server.com/unsafe/300x301/smart/path/to/image.jpg
http://some.server.com/unsafe/300x302/smart/path/to/image.jpg
http://some.server.com/unsafe/300x303/smart/path/to/image.jpg
...
http://some.server.com/unsafe/300x9999/smart/path/to/image.jpg
...
http://some.server.com/unsafe/9999x9999/smart/path/to/image.jpg
```

And that's not even counting varying the available options.

Other than that, the user can ask for images that do not exist, thus forcing us to perform useless http GET operations or filesystem operations.

We classified both scenarios above as **URL Tampering**.
### Stopping Tampering

In order to prevent users from tampering with the URL, thumbor provides a configuration called `SECURITY_KEY`. This is the key used to encrypt and decrypt the url.

The process is very straightforward. The web server that has the page using thumbor's image encrypts the url with the **SECURITY_KEY**. When end-users access the page and thus load the image, thumbor uses the same key to decrypt the image configuration and then processes it.

The secure endpoint looks like this: `/<some encrypted base64 string>/path/to/image.jpg`.

We keep the original path in the url for SEO reasons. thumbor also stores a hash of the original image path in the encrypted string. This serves the purpose of stopping users from using a valid encrypted options string with a different image then the one originally intended.

### Encryption method

We intend to supply toolkits in many languages that automate the encryption process, but we might need help from the community in this direction.

Let's use as an example the url `http://some.server.com/unsafe/300x200/smart/path/to/image.jpg`.

In order to convert that to a "safe" url, we must encrypt the part `/300x200/smart` and also add to that a hash of the image path `/path/to/image.jpg`:

1. Calculate the security key using the same **SECURITY_KEY** as thumbor server. The actual key is calculated concatenating the specified key as many times as needed to complete 16 characters.
1. Generate an md5 hash of the image path into an `image_hash` variable.
1. Append the `image_hash` to the end of the configurations url into an `options_url` variable (i.e.: `/300x200/smart/my_image_hash`).
1. Right pad the `options_url` with `{` characters until it has a multiple of 16 as length. (i.e: `/300x200/smart/my_image_hash{{{{`)
1. Encrypt the `options_url` string using the AES-128 algorithm with the 16-bytes key into an `encrypted` variable.
1. Encode the `encrypted` string using base64-encoding into an `encrypted_options` variable.
1. Append the original image url to the `encrypted_options`, like: `/sjkqjjriqwirisjdfjaskdasjdsad/path/to/image.jpg`.

That last step gets you the actual safe URL. thumbor uses `urlsafe_b64decode` method of the native python's base64 module. This method replaces some characters in the base64 string so it becomes more url friendly.

The description of this method is: [reference](http://docs.python.org/library/base64.html)

```
base64.urlsafe_b64encode(s)
Encode string s using a URL-safe alphabet, which substitutes 
- instead of + and _ instead of / in the standard Base64 alphabet. 
The result can still contain =.

base64.urlsafe_b64decode(s)
Decode string s using a URL-safe alphabet, which substitutes
- instead of + and _ instead of / in the standard Base64 alphabet.
```

## Implementations

### PHP

Need mcrypt module enabled.

    <?php
    // parameters
    $cmd = "fit-in/560x420/filters:fill(green)"; //transformation command
    $path = "my/big/image.jpg"; //original image path
    $key = "MY_SECURE_KEY"; //Crypto key
    $server = "thumbor-server"; // Thumbor host
    $port = ":8888"; // Thumbor port
    
    // Code
    $msg = $cmd .'/'. md5($path);
    $msg .= str_repeat('{',16 - strlen($msg)%16);
    
    $key = "MY_SECURE_KEY";
    $key = substr(str_repeat($key,16),0,16);
    
    //chiffrement
    $encrypted_data = mcrypt_encrypt (MCRYPT_RIJNDAEL_128, $key, $msg, MCRYPT_MODE_ECB);
    
    echo "http://$server$port/", strtr(base64_encode($encrypted_data ),'/+','_-'),"/",$path,"\n";

Results in :

    http://thumbor-server:8888/lfcBvO4PIwuukgT6cY_PJrWEqhLWXcKiGEqLOyRseBO7IzyUg-AlK-ftcy68VgcOKlewVp6N12rEkjjZyEJwo13vEbGmm96kDjbBP84piPk=/my/big/image.jpg