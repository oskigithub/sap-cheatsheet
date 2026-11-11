# SAP CheatSheet

Mapa conceptual interactivo de SAP para consulta rápida en auditorías de IT: tablas, transacciones y procesos de negocio con sus controles, en S/4HANA y ECC.

**Ver online:** https://oskigithub.github.io/sap-cheatsheet/

## Qué tiene

- **Tablas:** tablas clave por módulo, con campos clave, uniones entre tablas y notas.
- **Transacciones:** tcodes por módulo, agrupados por proceso, con las tablas que usan.
- **Procesos:** flujos de punta a punta con sus pasos en orden, transacción, tablas y los controles 🔒 entre pasos (dónde se configuran, tablas de configuración y cómo analizarlos).
  - IT: ROL (gestión de roles), ACC (gestión de accesos), CHG (gestión de cambios).
  - Negocio: P2P (compra a pago), O2C (pedido a cobro), R2R (registro a reporte), A2R (alta a baja).
- **S/4HANA / ECC:** cambia las tablas según el sistema (por ejemplo BSEG → ACDOCA, MKPF/MSEG → MATDOC).
- **Búsqueda:** por código, campo o pregunta en lenguaje natural ("quién cambió un proveedor"), con sinónimos y tarjetas de síntoma con el paso a paso.

## Uso

- Click en un nodo: abre el detalle. Desde ahí se puede copiar el código, los campos o el link directo al nodo.
- Links directos: la URL refleja la vista y el nodo seleccionado, por ejemplo `#procesos/P2P·CT·REL` (con ECC: `#ecc/procesos/...`).
- Imprimir un proceso: seleccionar la raíz del proceso (por ejemplo P2P) → **Imprimir / guardar PDF**.
- Zoom: Ctrl + rueda, pellizco o los botones − / + de abajo a la izquierda. Arrastrar el fondo para moverse.
- Atajos: `/` va a la búsqueda · `Esc` cierra el detalle y, si no hay, borra la búsqueda.
