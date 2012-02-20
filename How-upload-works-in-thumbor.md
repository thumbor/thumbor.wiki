thumbor provides a /upload end-point so you can use it as a central point for all your imaging needs.

This way you can send thumbor your original images by doing a simple post to its urls.

## Enabling upload end-point

thumbor comes with the upload end-point disabled by default. In order to enable it, just set the ``ENABLE_ORIGINAL_PHOTO_UPLOAD`` configuration in your thumbor.conf file to ``True``.

thumbor will then use the storage specified in the ``ORIGINAL_PHOTO_STORAGE`` configuration to save your originals. To create your own storage check the [[Creating my own Storage]] page.

If you want your thumbor service to allow image deletions, simply set the ``ALLOW_ORIGINAL_PHOTO_DELETION`` configuration to ``True``.

By the reasons outlined in the first catch below and because putting images might result in attackers changing your original images (read more about the verbs at [[Posting, Putting and Deleting]]), thumbor won't allow putting by default. If you want to allow putting, just change the ``ALLOW_ORIGINAL_PHOTO_PUTTING`` configuration to ``True``.

## Uploading catches

The first catch is security. You most surely don't want people all over the web messing around with your upload end-point. If you do want it to be open, skip to the next catch.

In order to ensure that thumbor remains secure, you must do something like only allowing the /upload route in your nginx or apache webserver for the local network, or something like that. Just be advised that the /upload route is NOT safe to

The second catch relates to how thumbor stores loaded files.

The third and minor catch is about the verbs. You can read more about it in [[Posting, Putting and Deleting]].