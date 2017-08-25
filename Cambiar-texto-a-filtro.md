ver (v69)

`add_filter('woocommerce_catalog_orderby','my_function',40);`

`my_function($filtro){`
   `echo '<pre>';`
    `var_dump();`
   `echo '</pre>';`
   `$filtro['date'] = _('Nuevos productos de primero', 'woocommerce');`
   `return $filtro;`
`}`