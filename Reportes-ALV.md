# ALV REPORTS

SAP proporciona varios módulos de funciones en la libreria "Reuse library" para mostrar reportes de salida.
Los módulos de funciones en ésta librería requieren pasar ciertos componentes para preparar la salida, básicamente una tabla interna y un catálogo el cual definirá la estructura de salida del alv.

La tabla interna del catálogo se debe crear del tipo SLIS_T_FIELDCAT_ALV el cual pertenece al type group SLIS. Como mínimo los elementos del catalogo que deben ser utilizados son: fieldname, tabname, col_pos y seltext_s,seltext_l, seltext_m.

Con "reuse library" es posible crear "Simple reports", "Block reports" y "Hierarchical reports".

##  Simple Reports. 
** List display--> Usando el módulo de funciones REUSE_ALV_LIST_DISPLAY
** Grid display--> Usando el módulo de funciones REUSE_ALV_GRID_DISPLAY

##  Block reports
Permite mostrar datos de múltiples tablas internas en la salida del reporte, es decir mostrar múltiples salidas del reporte en una sola pantalla. Los módulos de funciones utilizados son 
 REUSE_ALV_BLOCK_LIST_INIT --> Módulo de funciones utilizado para inicializar el bloque y establecer el SAP GUI Status.
 REUSE_ALV_BLOCK_LIST_APPEND --> Módulo de funciones usado para agregar una lista a un bloque, es llamado cada que una tabla interna necesita ser agregada a la salida.
 REUSE_ALV_BLOCK_LIST_DISPLAY.--> Usado para mostrar el bloque.


## Hierarchical reports
Reportes utilizados para mostrar una cabecera y items, por ejemplo una orden de venta y sus correspondientes items. El módulo de funciones utilizado es REUSE_ALV_HIERSEQ_LIST_DISPLAY. La cabecera y los items deben tener una llave común, esto para identificar la relación de registros entre la cabecera y los items; ésta llave debe ser del tipo SLIS_KEYINFO_ALV, usando los campos header01 e item01.
 Ejemplo: 
 `DATA key_info TYPE SLIS_KEYINFO_ALV .`
 `key_info-headerOl = 'VBELN'.`
 `key_info-itemOl = 'VBELN'.`

# Interactive Reports

A continuación se detallan algunos elementos interactivos que pueden ser agregados al reporte ALV.

Status.

Es posible pasar una rutina hecha por nosotros mismos, en el parametro I_CALLBACK_USER_COMMAND.

# Reportes ALV usando Control Framework

# ALV Object Model

SAP Netweaver 2004 lanza ALV Object Model, el cual proporciona una implementación puramente orientada a objetos, y proporciona 3 tipos de alv, los cuales cuentan con sus respectivas clases.



Tabular -> Muestra la salida en 2 dimensiones con el formato de grid. hierarchiel y tree model.


