woocommcerce_get_price_html, funcion, 10, 2

function($precio, $producto){
  if($producto->sale_price){
    $porcentaje = round((($product->regular_price-$product->sale_price)/$product->regular_price)*100);
return $precio.printf(__(<div>%s &#37</div>, 'woocommcerce'), $porcentaje);
  }
  return $precio
}