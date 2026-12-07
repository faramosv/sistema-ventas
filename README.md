# Sistema de Ventas e Inventario Multisucursal · Demo

Demostración web del **sistema VENTAS**, un sistema de ventas e inventario para una distribuidora farmacéutica con Casa Matriz, farmacias propias y venta por mayor en ruta (preventa).

Este repositorio contiene **solo la demo**: una página estática que reproduce los módulos principales del sistema con datos de ejemplo. Funciona en el navegador, **sin servidor ni base de datos**, y no incluye el código fuente del sistema real ni datos de la empresa.

- **Probar la demo:** https://faramosv.github.io/sistema-ventas-blog/demo/
- **Sitio del proyecto (blog, diagramas e informe):** https://faramosv.github.io/sistema-ventas-blog/
- **Informe en PDF:** https://faramosv.github.io/sistema-ventas-blog/docs/informe-sistema-ventas.pdf

---

## El sistema

Una distribuidora farmacéutica maneja varios flujos que se cruzan:
- compra a los laboratorios;
- guarda el stock en la Casa Matriz y lo reparte a sus sucursales;
- vende en mostrador con turnos de caja;
- toma pedidos en la calle mediante preventistas;
- controla el inventario con conteos físicos.

Todos esos flujos cambian el mismo dato: **el stock de cada producto en cada local**. Si se llevan en planillas, cuadernos o sistemas separados, se pierde la trazabilidad del dinero y de la mercadería.

VENTAS es un sistema web que centraliza esos procesos. Está en producción desde julio de 2026 en una Casa Matriz y tres farmacias.

### Problema

Durante la operación se documentaron incidencias que muestran qué pasa cuando el control no es transaccional ni centralizado:
- stock descontado dos veces por un doble clic o por dos aprobaciones simultáneas;
- ajustes de inventario aplicados dos veces;
- productos con costo promedio en cero;
- compras registradas fuera de la Matriz;
- diferencias de caja mal calculadas.

La consecuencia es un stock del sistema distinto del físico, pérdidas sin explicar y desconfianza en los reportes.

> **¿Cómo debe analizarse y diseñarse un sistema web de ventas e inventario multisucursal para que una distribuidora farmacéutica controle de forma confiable y trazable su stock, sus ventas y su caja?**

### Objetivo general

Analizar y diseñar, con los paradigmas **estructurado** y **orientado a objetos**, el sistema web VENTAS de gestión de ventas e inventario multisucursal, de modo que todo movimiento de mercadería y dinero quede registrado, controlado y trazable.

### Objetivos específicos

1. Diagnosticar los procesos de compra, venta, traspaso, inventario físico y caja.
2. Especificar los requisitos funcionales y no funcionales con criterios verificables.
3. Modelar el sistema con análisis estructurado: diagrama de contexto, DFD, diccionario de datos y modelo entidad-relación.
4. Modelar el sistema con UML: casos de uso, clases, secuencias, actividades, estados, componentes y despliegue.
5. Diseñar la base de datos y la arquitectura, coherentes con ambos modelos.
6. Proponer la estrategia de validación, los casos de prueba y los indicadores.

## Alcance

**Incluye:**
- catálogo de productos y laboratorios;
- stock y vencimiento por sucursal, y kardex;
- compras de la Matriz y cuentas por pagar;
- venta en mostrador con turnos de caja y arqueo, y devoluciones;
- preventa (proforma → cotización → pedido → nota de venta);
- pedidos de sucursal y traspasos;
- inventario físico con re-conteo;
- despacho y cobro en la entrega;
- reportes;
- usuarios, roles, permisos y bitácora.

**Queda fuera del modelado detallado:**
- el módulo de contabilidad;
- las subastas internas;
- la aplicación móvil de los preventistas (se representa solo como cliente de la API);
- la facturación electrónica;
- la integración bancaria.

**Limitaciones:**
- El trabajo de campo (entrevistas y encuestas) todavía no se realizó.
- Medir el impacto requiere datos de antes y después que aún hay que recolectar.
- El modelado se hace sobre un sistema ya construido (ingeniería inversa parcial), por lo que se separa lo que existe de lo que se propone.

### Tecnologías del sistema real

- **Servidor:** PHP 8.5 con arquitectura modelo-vista-controlador propia, MySQL 8.4 y nginx con PHP-FPM.
- **Interfaz:** Bulma, SweetAlert2 y Chart.js.
- **Documentos:** FPDF para PDF y PhpSpreadsheet para Excel.
- **App móvil:** API REST con token, usada por la aplicación Flutter de los preventistas.
- **Concurrencia:** transacciones, `SELECT … FOR UPDATE` y bloqueos con nombre de MySQL.

## La demo

| Módulo | Qué se puede hacer |
|---|---|
| **Punto de venta** | Buscar por nombre o código de barras, armar el carrito y cobrar en efectivo, QR o mixto. Muestra el ticket y tiene atajos de teclado (F1–F12). Exige un turno de caja abierto y no deja vender productos sin stock ni vencidos. |
| **Cotizaciones** | Proforma para una farmacia cliente, con validez en días. No descuenta stock, admite productos sin stock y marca los precios distintos del establecido. Una cotización vigente se puede pasar a venta. |
| **Ventas** | Listado con filtros, detalle y ticket. Permite anular con motivo, lo que repone el stock, y exportar a CSV. |
| **Turno y arqueo** | Apertura con fondo de caja. El cierre se hace con el billetaje en bolivianos y el QR declarado; el sistema indica si la caja cuadra, sobra o falta. |
| **Productos y stock** | Existencias con alertas de stock mínimo y vencimiento, e ingreso de mercadería. |
| **Inventario físico** | Conteo ciego por laboratorio, estante o toda la sucursal. Luego pasa a revisión, donde se aprueba o se pide re-conteo; al aprobar, el stock se ajusta. |
| **Kardex** | Entradas y salidas de cada producto con su documento de origen. El saldo coincide con el stock. |
| **Reporte general** | Indicadores del periodo, ventas por día en efectivo y QR, productos más vendidos, ventas por laboratorio, cuadre de caja y alertas de inventario. |

**Datos de ejemplo:**
- Al abrir la demo por primera vez se carga un historial ficticio de 7 días: ventas, turnos con sus arqueos, una venta anulada, un inventario aprobado y dos cotizaciones.
- Lo que se registra se guarda solo en el navegador de quien la usa (`localStorage`).
- El botón **Reiniciar demo** vuelve todo al inicio.

**Simplificaciones respecto al sistema real:**
- La revisión del inventario y la anulación de ventas las hace el mismo usuario, en lugar del administrador.
- Solo se pueden anular ventas del turno abierto.

### Ejecutarla localmente

No necesita instalación: basta con servir la carpeta con cualquier servidor estático, por ejemplo:

```bash
python -m http.server 8000
```

y abrir `http://localhost:8000/`.

### Estructura

```
index.html        página de la demo
demo.css          estilos
js/comun.js       utilidades, navegación, kardex, turno y documentos
js/datos.js       catálogo de ejemplo e historial inicial
js/pos.js         punto de venta y cotización
js/ventas.js      listados de ventas y cotizaciones
js/caja.js        turno y arqueo
js/inventario.js  productos, inventario físico y kardex
js/reportes.js    reporte general con gráficos
js/inicio.js      arranque
css/, webfonts/   Bulma, Font Awesome y SweetAlert2
```

---

## Proyecto académico

**Análisis y diseño del sistema de ventas e inventario multisucursal**
Universidad Mayor de San Andrés · Ciencias Puras y Naturales · Carrera de Informática
Asignatura: Análisis y Diseño de Sistemas · Docente: Miguel Cotaña Mier · La Paz – Bolivia, 2026

**Integrantes:**
- Fabricio Alejandro Ramos Valencia
- Kevin Adolfo Condori Mamani
- Luis Diego Herrera Guillen
- Jonathan Joshua Saavedra Negrón
- Anderson Manuel Apaza Huanca
