= Arquitectura y Base de Datos (Firestore)
:toc:
:icons: font
:source-highlighter: highlight.js

== Arquitectura de capas

ARRAX sigue una arquitectura *Clean / Layered*, separando responsabilidades entre presentación, lógica de negocio y acceso a datos.

[source]
----
Presentation (UI / Screens / ViewModel)
        ↓
Domain (Models / Business Logic / Use Cases)
        ↓
Data (Repository / Firebase — Firestore / Authentication)
----

Esta separación permite:

* Probar la lógica de negocio sin depender de Firebase ni de la UI.
* Cambiar la fuente de datos (por ejemplo, agregar una caché local) sin tocar la capa de dominio.
* Mantener las pantallas simples, delegando las reglas de negocio al dominio.

== Modelo de datos en Firestore

[source]
----
/lotes/{loteId}
    ├── productos/{productoId}
    └── gastos/{gastoId}

/clientes/{clienteId}

/pedidos/{pedidoId}
    └── lineas/{lineaId}
----

[cols="1,3", options="header"]
|===
| Colección | Propósito

| `lotes`
| Un documento por cerdo/lote de producción. Contiene peso, fechas, estado.

| `lotes/{id}/productos`
| Catálogo configurable de cortes para ese lote, con precio y kg disponibles/vendidos.

| `lotes/{id}/gastos`
| Gastos asociados a ese lote (carnicero, insumos, otros costos de procesamiento).

| `clientes`
| Datos del cliente.

| `pedidos`
| Un documento por pedido, referenciando cliente y lote.

| `pedidos/{id}/lineas`
| Cada línea de producto dentro de un pedido, con su propio estado `sacado`.
|===

== Decisiones de diseño clave

* *Desnormalización controlada:* cada línea de pedido guarda una copia del nombre y precio del producto al momento de crearse, para evitar lecturas adicionales al mostrar un pedido.
* *Estado a nivel de línea (`sacado: boolean`):* en lugar de marcar el pedido completo como pesado, cada línea se marca individualmente. El pedido pasa a "Sacado/Pesado" solo cuando todas sus líneas están en `true`. Esto representa pedidos parcialmente procesados sin perder trazabilidad.
* *Consulta `collectionGroup` sobre `lineas`:* la cola de pesado agrupada por corte no recorre pedido por pedido. En su lugar, se hace una consulta de grupo de colección sobre todas las subcolecciones `lineas`, filtrando por tipo de corte y `sacado == false`.
* *Transacciones de Firestore:* toda actualización de inventario (kg disponibles/vendidos) ocurre dentro de una transacción, evitando condiciones de carrera cuando dos pedidos se pesan casi al mismo tiempo.

== Pendiente de definir

* [ ] ¿El historial de cliente es permanente entre lotes, o solo por lote?
* [ ] ¿Se necesitan pagos parciales (abonos)?
* [ ] ¿El catálogo de productos es global o por lote?
* [ ] ¿Cómo se modela el factor de merma del "Punto de Sangre" — como campo del lote, del producto, o como ajuste calculado al cierre?

TIP: Estas decisiones afectan directamente el esquema de `clientes` y `productos`; conviene resolverlas antes de escribir las reglas de seguridad de Firestore.