# Mensajes ABAP

## Genéricos
|Tipos|    Descripcion                                     |
|-----|    ----------------------------------------------- |
|  A  |    Terminación (Se muestra en una caja de diálogo) | 
|  E  |    Error                                           |
|  I  |    Informativo                                     |
|  S  |    Status Despliega el status de cualquier acción  |
|  W  |                                                    |
|  X  |    Exit                                            |

Ejemplos: 
`MESSAGE "Te input is valid" type 'E'`

`MESSAGE "Database Update Succesful type 'S'`

`MESSAGE "Key parameters are missing" type 'W'`

***

## Uso de text symbols
Ventajas : 
1. Reusable
1. Diferentes idiomas

Goto/text Elements/Text Symbols

`MESSAGE text-001 type 'E'`

***

## Clase de mensajes

SE91 --> de manera global

`MESSAGE e001 (ZMSG_CLASS)`
