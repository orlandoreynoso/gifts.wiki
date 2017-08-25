
prioridad 11, pero con el 1 le damos mas prioridad

add_filter('woocommerce_product_tabs', 'my_funcion',11,1);

function my_funcion($tabs){
  
  unset($tabs['description']);
  return $tabs;

}