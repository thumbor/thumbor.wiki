thumbor uses image storages to perform less retrievals of images from the sources, thus potentially saving expensive resources (such as outbound network).

## Pre-Packaged Storages

thumbor comes with filesytem and redis storages.

### Filesystem Storage

thumbor can store original images in the filesystem. This can potentially lead to file locks, but no extensive testing has been done to confirm it.

The file store uses the _**FILE_STORAGE_ROOT_PATH**_ configuration to save the images. It then joins the original image part of the URI to create the proper path to store the image in the filesystem.

To use the filesystem storage set the configuration option of **_STORAGE_** to 'thumbor.storages.file_storage'.

### Redis Storage

The thumbor team strongly advises the usage of Redis as a storage, since it is **REALLY** fast and has built-in features that help us invalidate old image originals.

Redis eliminates the risks of locks as well. In order to use the redis storage set the configuration option of **_STORAGE_** to 'thumbor.storages.redis'.

You also need to configure the redis connection information using the REDIS_STORAGE_SERVER, like this:

```python
REDIS_STORAGE_SERVER = {
    'port': 6379,
    'host': 'localhost',
    'db': 0
})
```