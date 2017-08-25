V73
add_filter('woocommerce_get_price_html', 'mi_function', 10, 2)

function mi_function($precio, $producto){

if($product->sale_price){
  $ahorro = wc_price(  $producto->regular_price -   $producto->sale_price);
return $precio.sprintf(__(<span clas="ahorro">ahorro %s </span>', 'woocommerce' ),$ahorro )
}

  return $price

/*
  $producto->regular_price;
  $producto->sale_price;
span.ahorro para el css
*/
}