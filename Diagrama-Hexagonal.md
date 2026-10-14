`+-------------------------------------------------------------------------------------------------------------+`
`|                                                  HEXÁGONO                                                   |`
`|                                                                                                             |`
`|  +---------------------+      +-----------------------------------------+      +-------------------------+  |`
`|  |     ADAPTADOR       |      |               APLICACIÓN                |      |        ADAPTADOR        |  |`
`|  |    DE ENTRADA       | ---> |             (Casos de Uso)              | ---> |        DE SALIDA        |  |`
`|  |                     |      |                                         |      |                         |  |`
`|  |  SeguroController   |      |  CrearSeguroServicio                    |      |  PostgresSeguro         |  |`
`|  |  .java              |      |  ConsultarSeguroServicio                |      |  Repository             |  |`
`|  |  (JavaFX UI)        |      |  ListarSegurosServicio                  |      |                         |  |`
`|  |                     |      |  ActualizarSeguroServicio               |      |  PostgresAsegurado      |  |`
`|  |                     |      |  EliminarSeguroServicio                 |      |  Repository             |  |`
`|  +---------------------+      +-----------------------------------------+      +-------------------------+  |`
`|                                                                                                             |`
`|                                                   DOMINIO                                                   |`
`|                          Seguro  ·  SeguroVida  ·  SeguroVehiculo  ·  Asegurado                             |`
`|                                                                                                             |`
`+-------------------------------------------------------------------------------------------------------------+`