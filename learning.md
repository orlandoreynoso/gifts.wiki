# **Modificar el botón de Carrito de Compra: V50**

Instal Better fontawesome

>> Plugins >> woocommerce >> template >> single-product >> add-to-cart >> simple.php 
Read the header about this file

copy to file in own theme:

yourtheme >> woocommerce >> template >> single-product >> add-to-cart >> simple.php 

.fa.fa-shopping-cart::before

# **Hooks: V51**

yourtheme >> woocommerce >> template >> single-product.php

Ver los hook en los comentarios, donde agregan un numero de prioridad.
5 más alto
60 más bajo

Ejemplos.
@hooked woocommerce_template_single_title - 5
que está asociada al hook 
do_action('woocommerce_single_product_summary');

si deseo eliminar el titulo, lo hacemos de esta manera

En nuestro archivo functions.php realizamos.

remove_action('woocommerce_single_product_summary','woocommerce_template_single_title',5);

Los parámetros que están dentro del do_action siempre es el primer valor que necesita el remove_action o en la reescritura de un action.

Otro ejemplo sería agregar el precio arriba del titulo
1ero removemos el precio:
  remove_action('woocommerce_single_product_summary','woocommerce_template_single_price',10);

2do agregar nuevamente el precio a prioridad 1 ya que el titulo tiene prioridad 5
  remove_action('woocommerce_single_product_summary','woocommerce_template_single_price',1);














