Existe una funcion dentro de: templatepadre >> inc >> templatepadre-template-functions.php

buscamos el filtro: ver (V65)

templatepadre_producto_categories_args y se le pasa un array 

/*  Para mostrar 4 categorias escribimos* /

`function my_funcion($args){
   $args['limit'] = 4;
   $args['columns'] = 4;
return $args;

}`

add_filter('store_front_categories_args','my_funcion',100);
Le damos prioridad 100, ya que el original tiene 20 para que sea sobreescrito.


