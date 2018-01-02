SAP proporciona varios módulos de funciones en la libreria "Reuse library" para mostrar reportes de salida.
Los módulos de funciones en ésta librería requieren pasar ciertos componentes para preparar la salida, básicamente una tabla interna y un catálogo el cual definirá la estructura de salida del alv.

Con "reuse library" es posible crear "Simple reports", "Block reports" y "Hierarchical reports".

Simple Reports. 
List display--> Usando el módulo de funciones REUSE_ALV_LIST_DISPLAY
Grid display--> Usando el módulo de funciones REUSE_ALV_GRID_DISPLAY

Block reports
Permite mostrar datos de múltiples tablas internas en la salida del reporte, es decir mostrar múltiples salidas del reporte en una sola pantalla. Los módulos de funciones utilizados son REUSE_ALV_BLOCK_LIST_INIT, REUSE_ALV_BLOCK_LIST_APPEND, y 
REUSE_ALV_BLOCK_LIST_DISPLAY. 

Hierarchical reports
Reportes utilizados para mostrar una cabecera y items, por ejemplo una orden de venta y sus correspondientes items. El módulo de funciones utilizado es REUSE_ALV_HIERSEQ_LIST_DISPLAY. La cabecera y los items deben tener una llave común.