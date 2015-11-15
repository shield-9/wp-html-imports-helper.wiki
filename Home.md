This plugin is developed to encourage using _HTML Imports_, the latest web technology, with WordPress.

# Usage
```php
function enqueue_test() {
	wp_register_document(
		'polymer',
		get_stylesheet_directory_uri() . 'polymer/polymer.html'
	);
	wp_register_document(
		'iron-icons',
		get_stylesheet_directory_uri() . 'iron-icons/iron-icons.html',
		array( 'polymer' )
	);
	wp_register_document(
		'paper-header-panel',
		get_stylesheet_directory_uri() . 'paper-header-panel/paper-header-panel.html',
		array( 'polymer', 'iron-icons' )
	);
	wp_register_document(
		'paper-tabs',
		get_stylesheet_directory_uri() . 'paper-tabs/paper-tabs.html',
		array( 'polymer' )
	);

	wp_enqueue_document( 'paper-header-panel' );
	wp_enqueue_document( 'paper-tabs' );
}

add_action( 'wp_enqueue_scripts', 'enqueue_test' );
```

## Output
```html
<link rel='import' id='polymer-document'  href='https://wp.example.com/wp-content/themes/my-theme/polymer/polymer.html' />
<link rel='import' id='iron-icons-document'  href='https://wp.example.com/wp-content/themes/my-theme/iron-icons/iron-icons.html' />
<link rel='import' id='paper-header-panel-document'  href='https://wp.example.com/wp-content/themes/my-theme/paper-header-panel/paper-header-panel.html' />
<link rel='import' id='paper-tabs-document'  href='https://wp.example.com/wp-content/themes/my-theme/paper-tabs/paper-tabs.html' />
```