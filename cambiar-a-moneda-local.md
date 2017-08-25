 Como ya existe y solo deseamos cambiar su presentación usamos un filtro de esta manera

add_filter('woocommcerce_currency_simbol','mi_funciones',prioridad, numero_argumentos);

add_filter('woocommcerce_currency_simbol','mi_funciones',10, 2);

// JPY: Jen Japones

function mi_funcion($simbolo, $moneda){
   $simbolo = 'JPY $'; 
   return = $simbolo;
}

