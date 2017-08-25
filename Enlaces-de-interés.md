Para agregar estilos en temas hijo aparentemente:

https://digwp.com/2016/01/include-styles-child-theme/

https://wordpress.stackexchange.com/questions/218610/give-priority-to-child-theme-stylesheet

https://codex.wordpress.org/Child_Themes

http://www.wpthemedetector.com/child-themes-enqueuing-the-parent-theme-stylesheet-instead-of-using-import/

Es este enlace da la solución:
https://teamtreehouse.com/community/wordpress-how-to-enqueue-script-to-child-theme

`function theme_js() {`
    `wp_enqueue_script( 'theme_js', get_stylesheet_directory_uri() . '/js/custom.js', array( 'jquery' ), '1.0', true );`
`}`

`add_action('wp_enqueue_scripts', 'theme_js');`


