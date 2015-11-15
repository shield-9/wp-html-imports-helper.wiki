# wp_enqueue_document()
> ```php
> void wp_enqueue_document( string $handle [, string|bool $src = false [, array $deps = array() [, string|bool $ver = false ]]] )
> ```

## Params
### handle
Name of the document.

### src
Path to the document from the root directory of WordPress. Example: '/my.html'.

### deps
An array of registered document handles this document depends on.

### ver
String specifying the document version number.

This parameter is used to ensure that the correct version is sent to the client regardless of caching, and so should be included if a version number is available and makes sense for the document.

# wp_register_document()
> ```php
> void wp_register_document( string $handle [, string|bool $src = false [, array $deps = array() [, string|bool $ver = false ]]] )
> ```

## Params
### handle
Name of the document.

### src
Path to the document from the root directory of WordPress. Example: '/my.html'.

### deps
An array of registered document handles this document depends on.

### ver
String specifying the document version number.

This parameter is used to ensure that the correct version is sent to the client regardless of caching, and so should be included if a version number is available and makes sense for the document.
