# wp_enqueue_document()
> ```php
> void wp_enqueue_document( string $handle [, string|bool $src = false [, array $deps = array() [, string|bool $ver = false ]]] )
> ```

## パラメータ
### handle
ドキュメントの名前。

### src
WordPressのルートディレクトリからのドキュメントへのパス。例: '/my.html'.

### deps
このドキュメントが依存する登録済みのドキュメントのハンドルの配列。

### ver
ドキュメントのバージョン番号を指定する文字列。

このパラメータはキャッシュに関係なく正しいバージョンがクライアントに送信されるようにするために利用されます。バージョン番号が利用可能かつこのドキュメントに対して意味をなす場合には含められるべきです。

# wp_register_document()
> ```php
> void wp_register_document( string $handle [, string|bool $src = false [, array $deps = array() [, string|bool $ver = false ]]] )
> ```

## Params
### handle
ドキュメントの名前。

### src
WordPressのルートディレクトリからのドキュメントへのパス。例: '/my.html'.

### deps
このドキュメントが依存する登録済みのドキュメントのハンドルの配列。

### ver
ドキュメントのバージョン番号を指定する文字列。

このパラメータはキャッシュに関係なく正しいバージョンがクライアントに送信されるようにするために利用されます。バージョン番号が利用可能かつこのドキュメントに対して意味をなす場合には含められるべきです。
