# Functions defined for use in the theme
Below is a list of all functions that we have created to make it easier to develop with our starter theme.

## Function Categories
1. [Attributes](#Attributes)


## Attributes
### `obj_attr()`
Outputs an HTML element's attributes

    // Twig Usage
    {{function('obj_attr', 'site-inner')}}

    // PHP Usage
    obj_attr( 'site-inner' );

    // Function
    function obj_attr( $slug, $context = '', $attr = array() ) {
	echo obj_get_attr( $slug, $context, $attr );
    }

### `obj_get_attr()`
Get an HTML element's attributes

    // Twig Usage
    {{function('obj_get_attr', 'site-inner')}}

    // PHP Usage
    obj_get_attr( 'site-inner' );

    // Function
    function obj_get_attr( $slug, $context = '', $attr = array() ) {
	$out   = '';
	$class = sanitize_html_class( $slug );

	if ( ! empty( $context ) ) {
		$class = "{$class} {$class}-" . sanitize_html_class( $context );
	}

	$attr = array_merge(
		array(
			'class' => $class,
		),
		(array) $attr
	);

	$attr = array_merge(
		$attr,
		(array) apply_filters( "obj_attr_{$slug}", $attr, $context )
	);

	foreach ( $attr as $name => $value ) {
		$out .= ! empty( $value ) ? sprintf( ' %s="%s"', esc_html( $name ), esc_attr( $value ) ) : esc_html( " {$name}" );
	}

	return trim( $out );
    }