El filtro para esa modificación es la siguiente:
loop_shop_per_page, y se le pasa un parametro llamado $columnas

add_filter('loop_shop_per_page', 'mi_funcion',20);

function mi_funcion($columas){

$columnas = 5;
return $columnas;

}