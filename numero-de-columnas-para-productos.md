Para agregar 4 columnas de productos escribimos  lo siguiente:

add_filter('loop_shop_columns','mi_funcion',20);
  mi_funcion($columas){
    return 4;
}
