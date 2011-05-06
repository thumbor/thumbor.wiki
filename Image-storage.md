thumbor uses image storages to perform less retrievals of images from the sources, thus potentially saving expensive resources (such as outbound network).

## Pre-Packaged Storages

thumbor comes with **filesytem**, **redis**, **mongodb** and **mysql** storages. There's also a nostorage storage for debugging or benchmarking purposes.

### Filesystem Storage

thumbor can store original images in the filesystem. This can potentially lead to file locks, but no extensive testing has been done to confirm it.

The file storage uses the _**FILE_STORAGE_ROOT_PATH**_ configuration to save the images. It then joins the original image part of the URI to create the proper path to store the image in the filesystem.

There's a _**STORAGE_EXPIRATION_SECONDS**_ option that will determine the time in seconds that a file is considered to be expired. When a file is expired, thumbor will try to retrieve the file using the specified [[Image Loader]].

To use the filesystem storage set the configuration option of **_STORAGE_** to _**'thumbor.storages.file_storage'**_.

### Redis Storage

The thumbor team strongly advises the usage of Redis ([[http://redis.io/]]) as a storage, since it is **REALLY** fast and has built-in features that help us invalidate old image originals.

Redis eliminates the risks of locks as well. In order to use the redis storage set the configuration option of **_STORAGE_** to _**'thumbor.storages.redis_storage'**_.

You also need to configure the redis connection information using the **_REDIS_STORAGE_SERVER_PORT_**, **_REDIS_STORAGE_SERVER_HOST_** and **_REDIS_STORAGE_SERVER_DB_**, like this:

```python
REDIS_STORAGE_SERVER_HOST = 'localhost'
REDIS_STORAGE_SERVER_PORT = 6379
REDIS_STORAGE_SERVER_DB = 0
```

There's a _**STORAGE_EXPIRATION_SECONDS**_ option that will determine the time in seconds that a file is considered to be expired. When a file is expired, thumbor will try to retrieve the file using the specified [[Image Loader]].

### MongoDB Storage

MongoDB ([[http://www.mongodb.org/]]) eliminates the risks of locks as well. In order to use the mongo storage set the configuration option of **_STORAGE_** to _**'thumbor.storages.mongo_storage'**_.

You also need to configure the mongo connection information using the **_MONGO_STORAGE_SERVER_PORT_**, **_MONGO_STORAGE_SERVER_HOST_**, **_MONGO_STORAGE_SERVER_DB_** and **_MONGO_STORAGE_SERVER_COLLECTION_**,  like this:

```python
MONGO_STORAGE_SERVER_HOST = 'localhost'
MONGO_STORAGE_SERVER_PORT = 27017
MONGO_STORAGE_SERVER_DB = 0
MONGO_STORAGE_SERVER_COLLECTION = 'images'
```

There's a _**STORAGE_EXPIRATION_SECONDS**_ option that will determine the time in seconds that a file is considered to be expired. When a file is expired, thumbor will try to retrieve the file using the specified [[Image Loader]].

### MySQL Storage

MySQL ([[http://www.mysql.com/]]) also handles locks. In order to use the mysql storage set the configuration option of **_STORAGE_** to _**'thumbor.storages.mysql_storage'**_.

The connection information to MySQL is done via the **_MYSQL_STORAGE_SERVER_PORT_**, **_MYSQL_STORAGE_SERVER_HOST_**, **_MYSQL_STORAGE_SERVER_DB_** and **_MYSQL_STORAGE_SERVER_TABLE_** options. The user and password to connect with are specified in the options **_MYSQL_STORAGE_SERVER_USER_** and **_MYSQL_STORAGE_SERVER_PASSWORD_**. Here's a sample configuration:

```python
MYSQL_STORAGE_SERVER_HOST = 'localhost'
MYSQL_STORAGE_SERVER_PORT = 3306
MYSQL_STORAGE_SERVER_USER = 'user'
MYSQL_STORAGE_SERVER_PASSWORD = 'pass'
MYSQL_STORAGE_SERVER_DB = 'my_db'
MYSQL_STORAGE_SERVER_COLLECTION = 'images'
```

There's a _**STORAGE_EXPIRATION_SECONDS**_ option that will determine the time in seconds that a file is considered to be expired. When a file is expired, thumbor will try to retrieve the file using the specified [[Image Loader]].

### NoStorage Storage

This is a storage intended for debugging or benchmarking purposes. It does not store any images and always returns None when thumbor asks for an image.

In order to use this storage set the configuration option of **_STORAGE_** to _**'thumbor.storages.no_storage'**_.

### MixedStorage Storage

This is a storage intended for scenarios where you want to store the original images files one way and the security key another.

A good example would be storing files in the filesystem, while storing security keys in a database.

In order to use this storage set the configuration option of **_STORAGE_** to _**'thumbor.storages.mixed_storage'**_.

You must specify the `MIXED_STORAGE_FILE_STORAGE` and `MIXED_STORAGE_CRYPTO_STORAGE` options to define the original images storage and the security key storage, respectively. Here's a sample configuration:

```python
MIXED_STORAGE_FILE_STORAGE = 'thumbor.storages.file_storage'
MIXED_STORAGES_CRYPTO_STORAGE = 'thumbor.storages.mysql_storage'

FILE_STORAGE_ROOT_PATH = '/tmp/mypath'

MYSQL_STORAGE_SERVER_HOST = 'localhost'
MYSQL_STORAGE_SERVER_PORT = 3306
MYSQL_STORAGE_SERVER_USER = 'user'
MYSQL_STORAGE_SERVER_PASSWORD = 'pass'
MYSQL_STORAGE_SERVER_DB = 'my_db'
MYSQL_STORAGE_SERVER_COLLECTION = 'images'
```

As you can see, you still have to tell thumbor the specific configurations for each storage you choose.

## Custom Storages

If the built-in storages do not suit your needs, you can always implement your own storage and use it in the **_STORAGE_** configuration.

All you have to do is create a class called Storage that inherits from BaseStorage in your module, as can be seen in [[https://github.com/globocom/thumbor/blob/master/thumbor/storages/file_storage.py]].

This class should implement the get, put, get_crypto and put_crypto methods.

`get(path)` retrieves an image from the storage and `put(path, bytes)` saves the image to the storage.

`get_crypto(path)` retrieves the security key from the storage for the given path and `put(path)` saves the security key currently loaded in thumbor to the storage.