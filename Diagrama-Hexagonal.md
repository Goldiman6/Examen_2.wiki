```text
+-------------------------------------------------------------------------------------------------------------+
|                                                  HEXÁGONO                                                   |
|                                                                                                             |
|  +---------------------+      +-----------------------------------------+      +-------------------------+  |
|  |     ADAPTADOR       |      |               APLICACIÓN                |      |        ADAPTADOR        |  
|  |    DE ENTRADA       | ---> |              (Casos de Uso)             | ---> |        DE SALIDA        |  |
|  |                     |      |                                         |      |                         |  |
|  |  SeguroController   |      |  CrearSeguroServicio                    |      |  PostgresSeguro         |  |
|  |  .java              |      |  ConsultarSeguroServicio                |      |  Repository             |  |
|  |  (JavaFX UI)        |      |  ListarSegurosServicio                  |      |                         |  |
|  |                     |      |  ActualizarSeguroServicio               |      |  PostgresAsegurado      |  |
|  |                     |      |  EliminarSeguroServicio                 |      |  Repository             |  |
|  +---------------------+      +-----------------------------------------+      +-------------------------+  |
|                                                                                                             |
|                                                  DOMINIO                                                    |
|                          Seguro  ·  SeguroVida  ·  SeguroVehiculo  ·  Asegurado                             |
|                                                                                                             |
+-------------------------------------------------------------------------------------------------------------+
```
<img width="912" height="992" alt="HexagonalExamen drawio" src="https://github.com/user-attachments/assets/a4eccfbc-24f7-4f93-8fe5-6b971264ff92" />