Agregando campos a nuestro formulario de pago en wc:

con el hook: woocommerce_checkout_field  (v86)
$variable['billing']['camponuevo'] = array(
 'type' => 'text/email/etc',
  'css' => array('miclaseparacss'),
  'label'=> 'nombre_antes_del_campo'
);

return $variable;


