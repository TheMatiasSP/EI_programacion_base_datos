# Actividad 1. Diagnóstico integral y riesgos organizacionales

## Integrantes del equipo

| N° | Nombre completo                      | Correo institucional  | Aporte |
|----|--------------------------------------|-----------------------|--------|
| 1  | Imanol Ponce de León                 | 76221830@mail.isil.pe |  100%  |
| 2  | Jose Manuel Aponte Tanta             | 75619512@mail.isil.pe |  100%  |
| 3  | Andrés Francisco Pimentel Saldaña    | 73213777@mail.isil.pe |  100%    |
| 4  | Jhonn Paul Ccasani Enciso            | 44061898@mail.isil.pe |  0%    |
| 5  | Matias Manuel Solano Pinto           | 74363124@mail.isil.com |  100%    |

## 1. Diagnóstico del caso organizacional
La organización **NovaMarket S.A.C.** administra sus operaciones comerciales —registro de clientes, gestión de catálogo de productos, emisión de pedidos y control de inventario— mediante una base de datos transaccional en **Microsoft SQL Server** denominada `BD_NovaMarket`. 

Debido a que las ventas diarias, la actualización de precios y el descuento de stock dependen directamente de esta base de datos, cualquier interrupción del servicio, alteración no autorizada o pérdida de registros compromete la continuidad operativa, la trazabilidad contable y la atención al cliente.

---

## 2. Identificación y evaluación de riesgos organizacionales
De acuerdo con los escenarios previstos en el sílabo, se identificaron los siguientes riesgos sobre los activos de información de `BD_NovaMarket`:

| Riesgo identificado | Causa / Escenario operativo | Activos afectados | Impacto en el negocio | Mecanismo de mitigación en SQL Server |
| :--- | :--- | :--- | :--- | :--- |
| **Modificaciones incorrectas (`DELETE` / `UPDATE`)** | Ejecución accidental de sentencias de actualización o borrado sin cláusula `WHERE` o con filtros erróneos por parte de un operador o administrador. | Tablas `Productos`, `Clientes`, `Pedidos` y `AuditoriaProductos`. | Pérdida masiva de registros o alteración crítica de precios y saldos de inventario. | Modo de recuperación `FULL`, respaldos periódicos de log (`BACKUP LOG`) y restauración puntual (*Point-in-Time* con `STOPAT`). |
| **Fallo de hardware / almacenamiento** | Daño físico en el disco duro, controladora o servidor donde se alojan los archivos `.mdf` y `.ldf`. | Toda la instancia y archivos físicos de `BD_NovaMarket`. | Indisponibilidad total del sistema de ventas y pérdida de transacciones recientes si no existe respaldo externo. | Estrategia combinada de copias `FULL` y `DIFFERENTIAL` almacenadas fuera de la unidad principal. |
| **Error de software o corrupción lógica** | Caída abrupta del servidor, corte de energía o fallo interno del motor que deje páginas de datos inconsistentes. | Páginas de datos e índices de `BD_NovaMarket`. | Imposibilidad de montar la base de datos o errores de lectura en consultas críticas. | Generación de respaldos con `WITH CHECKSUM`, validación con `RESTORE VERIFYONLY` y diagnóstico con `DBCC CHECKDB`. |
| **Virus o malware (Ransomware)** | Ejecución de software malicioso o intrusión que cifre o elimine archivos locales del servidor. | Archivos de base de datos (`.mdf`, `.ldf`) y respaldos locales sin aislamiento. | Secuestro o destrucción irreversible de la información operativa. | Restricción de permisos mediante roles de base de datos (mínimo privilegio) y resguardo de copias en rutas protegidas/externas. |
| **Desastres físicos** | Siniestros en la infraestructura (incendio, inundación o falla eléctrica grave en el centro de datos). | Infraestructura completa del servidor local. | Paralización prolongada de las operaciones comerciales. | Respaldos completos semanales con copia externa fuera de la ubicación física principal. |

---

## 3. Información crítica que requiere protección
* **Datos maestros (`Clientes` y `Productos`):** Contienen la identidad fiscal (`Documento`), datos de contacto, precios unitarios vigentes y existencias físicas (`Stock`). Su alteración afecta directamente la facturación.
* **Datos transaccionales (`Pedidos` y `DetallePedido`):** Representan el historial financiero y compromiso comercial de cada venta realizada. No toleran pérdida de registros ni inconsistencias entre cabecera y detalle.
* **Trazabilidad y control (`AuditoriaProductos`):** Registra el historial de variaciones de precio, el usuario ejecutor (`SUSER_SNAME()`) y la fecha exacta del cambio para auditoría interna.

---

## 4. Contribución de los componentes previos y mapa de arquitectura SQL Server
La solución integra los componentes desarrollados hasta el corte para proteger la integridad, disponibilidad y confidencialidad de los datos antes, durante y después de un incidente:

```text
+-----------------------------------------------------------------------------------+
|                        ARQUITECTURA INTEGRAL - BD_NovaMarket                      |
+-----------------------------------------------------------------------------------+
|                                                                                   |
|  [1. MODELO FÍSICO E INTEGRIDAD (Sesiones 1-4)]                                   |
|   ├── Tablas normalizadas: Clientes, Productos, Pedidos, DetallePedido            |
|   └── Restricciones: PK, FK, UNIQUE (Documento, SKU), CHECK (Precio > 0, Stock>=0)|
|                                         │                                         |
|                                         ▼                                         |
|  [2. CONSULTAS, VISTAS E ÍNDICES (Sesiones 5-7)]                                  |
|   ├── Índices No Agrupados: IX_Pedidos_Fecha, IX_Clientes_Documento               |
|   ├── Vista Operativa: vw_ResumenVentas (consulta consolidada sin exponer tablas) |
|   └── Consultas de validación: conteo de filas y verificación de saldos           |
|                                         │                                         |
|                                         ▼                                         |
|  [3. AUTOMATIZACIÓN Y CONTROL DE ACCESO (Sesiones 9-13)]                          |
|   ├── Transacciones explícitas: sp_RegistrarPedidoSimple (BEGIN TRAN / ROLLBACK)  |
|   ├── Función escalar: fn_CalcularSubtotal (estandarización de cálculo)           |
|   ├── Trigger de auditoría: trg_AuditoriaCambioPrecio -> AuditoriaProductos       |
|   └── Seguridad de acceso: rol_OperadorVentas (principio de mínimo privilegio)    |
|                                         │                                         |
|                                         ▼                                         |
|  [4. CONTINUIDAD Y RECUPERACIÓN (Sesiones 14-15)]                                 |
|   ├── Modo de recuperación: FULL (trazabilidad completa en log de transacciones)  |
|   ├── Estrategia de respaldos: FULL (semanal) + DIFF (diario) + LOG (cada 2h)     |
|   └── Protocolo de restauración: Tail-Log + secuencia de restauración + STOPAT    |
|                                                                                   |
+-----------------------------------------------------------------------------------+

```
## Actividad 2. Diseño de la estrategia de copias de seguridad

### 1. Estrategia de copias de seguridad para `BD_NovaMarket`

Para proteger `BD_NovaMarket` y mantener coherencia con los activos críticos y riesgos identificados en la Actividad 1 (**NovaMarket S.A.C.**), la estrategia combina tres tipos de respaldo bajo el modo de recuperación `FULL`:

* **Copia completa (`FULL`):** respalda la base de datos íntegra (`Clientes`, `Productos`, `Pedidos`, `DetallePedido`, `AuditoriaProductos` y sus objetos asociados) de forma semanal (por ejemplo, cada domingo) y antes de cambios relevantes. Responde principalmente a fallos de hardware/almacenamiento y desastres físicos al establecer una base íntegra de partida.
* **Copia diferencial (`DIFFERENTIAL`):** respalda únicamente los datos modificados desde la última copia completa, ejecutándose diariamente al cierre de operaciones. Acorta los tiempos de recuperación ante fallos de almacenamiento o corrupción lógica sin tener que reaplicar todos los registros de log de la semana.
* **Copia de registro de transacciones (`LOG`):** respalda el log de transacciones cada 2 horas en horario comercial (y permite restaurar hasta un punto específico). Responde directamente a modificaciones incorrectas (`UPDATE`/`DELETE` mal filtrados) o errores operativos recientes, minimizando la pérdida de datos en tablas críticas de ventas, stock y auditoría.
* **Resguardo externo y control de integridad:** las copias se almacenan fuera de la ruta principal del servidor y se validan mediante comprobación de integridad para mitigar riesgos de ransomware y corrupción lógica.

### 2. Procedimiento reproducible en SSMS

Siguiendo la dinámica de trabajo en SQL Server Management Studio (SSMS) vista en clase —conectarse a la instancia, ubicar la base de datos en el *Explorador de objetos* y usar el menú contextual en **Tareas** (*Tasks*) o un editor de consultas— el procedimiento se ejecuta de la siguiente manera:

1. Conectarse a la instancia de SQL Server en SSMS y localizar `BD_NovaMarket` dentro de *Bases de datos* (*Databases*).
2. Verificar en las propiedades de `BD_NovaMarket` que el modo de recuperación esté configurado en `FULL`.
3. Hacer clic derecho sobre `BD_NovaMarket`, entrar en **Tareas** (*Tasks*) y seleccionar la opción de copia de seguridad para generar el archivo de respaldo (`.bak` o `.trn`) en la ruta definida, activando la verificación al finalizar.
4. En caso de respaldar o replicar datos de tablas específicas para pruebas o cortes puntuales, aplicar las buenas prácticas revisadas en el curso: evitar `SELECT ... INTO` en producción por el bloqueo que genera en las tablas del sistema y optar por crear la tabla destino y cargarla con `INSERT INTO ... SELECT ...`, o emplear los asistentes de importación/exportación de SSMS según corresponda.

### 3. Evidencias de la copia de seguridad

* **Evidencia de ejecución:** captura de SSMS mostrando el proceso completado sin errores (en el asistente o en la pestaña *Messages* al ejecutar la copia).
* **Evidencia del archivo generado:** captura de la carpeta de destino donde se visualice el archivo de respaldo creado con su fecha, hora y tamaño.
* **Evidencia de validación:** captura comprobando que el respaldo es válido y que las tablas principales de `BD_NovaMarket` mantienen su integridad y conteo de registros tras la operación.





### Actividad 4: 
**Responsable:** Matias Manuel Solano Pino

Para demostrar que la estrategia de respaldo funciona de manera real y reproducible, se ejecutó un ciclo completo de contingencia controlada sobre la base de datos **`EmpresaComercialDB`** (configurada en modo de recuperación `FULL`):

#### 1. Preparación y estado inicial
* Se creó la base de datos `EmpresaComercialDB` con las tablas `dbo.Clientes`, `dbo.Productos` y `dbo.Operaciones`, cargando **5 registros de prueba** en cada tabla.
* Se generó un respaldo completo inicial en `C:\Backups\EmpresaComercialDB_FULL.bak`:
  ```sql
  BACKUP DATABASE EmpresaComercialDB
  TO DISK = 'C:\Backups\EmpresaComercialDB_FULL.bak'
  WITH INIT, NAME = 'Respaldo FULL Inicial';
  ```
* Se ejecutaron consultas de validación para documentar los conteos antes del incidente (`5` registros por tabla) y registrar la fecha/hora exacta previa al error:
  ```sql
  SELECT 'Clientes' AS Tabla, COUNT(*) AS TotalRegistros FROM dbo.Clientes
  UNION ALL
  SELECT 'Productos', COUNT(*) FROM dbo.Productos
  UNION ALL
  SELECT 'Operaciones', COUNT(*) FROM dbo.Operaciones;

  SELECT GETDATE() AS HoraAntesDelIncidente;
  ```

#### 2. Simulación del incidente controlado
* Se simuló un error operativo frecuente ejecutando un borrado accidental sin cláusula `WHERE` y se verificó la pérdida de datos (`0` filas en `dbo.Operaciones`):
  ```sql
  DELETE FROM dbo.Operaciones;

  SELECT 'Operaciones' AS Tabla, COUNT(*) AS TotalRegistros FROM dbo.Operaciones;
  ```

#### 3. Procedimiento de restauración
Desde la base `master`, se ejecutaron los siguientes pasos para cerrar conexiones activas, restaurar los datos desde el respaldo `FULL` y devolver la base a modo multiusuario:
```sql
USE master;
GO

ALTER DATABASE EmpresaComercialDB SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
GO

RESTORE DATABASE EmpresaComercialDB
FROM DISK = 'C:\Backups\EmpresaComercialDB_FULL.bak'
WITH RECOVERY, REPLACE;
GO

ALTER DATABASE EmpresaComercialDB SET MULTI_USER;
GO
```

#### 4. Verificación final
* Se validó la integridad física y lógica de la base de datos con `DBCC CHECKDB` y se repitieron las consultas de conteo, comprobando que `dbo.Operaciones` recuperó sus **5 registros** exactamente como estaban antes del incidente:
  ```sql
  USE EmpresaComercialDB;
  GO

  DBCC CHECKDB ('EmpresaComercialDB') WITH NO_INFOMSGS;

  SELECT 'Clientes' AS Tabla, COUNT(*) AS TotalRegistros FROM dbo.Clientes
  UNION ALL
  SELECT 'Productos', COUNT(*) FROM dbo.Productos
  UNION ALL
  SELECT 'Operaciones', COUNT(*) FROM dbo.Operaciones;
  ```

#### Evidencias de la Actividad 4
* `<img width="1483" height="908" alt="image" src="https://github.com/user-attachments/assets/d11fddac-d38a-4f0f-b33a-25822da50af3" />` — Conteos iniciales y fecha/hora antes del error.
* `<img width="1490" height="906" alt="image" src="https://github.com/user-attachments/assets/1aa34555-d328-4567-9720-ff6d03d4451f" />` — Ejecución de `DELETE` sin `WHERE` y pérdida de datos.
* `<img width="1487" height="907" alt="image" src="https://github.com/user-attachments/assets/4007d94b-0c4c-4569-81a6-75f495c6a730" />` — Mensajes de `RESTORE DATABASE` exitoso en SSMS.
* `<img width="1486" height="907" alt="image" src="https://github.com/user-attachments/assets/17dcfea1-847f-4b99-86c2-91154a616ffc" />` — Resultado de `DBCC CHECKDB` y conteos recuperados.

