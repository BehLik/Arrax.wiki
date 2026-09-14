= ARRAX
:toc:
:icons: font
:source-highlighter: highlight.js
:sectnums:

[NOTE]
====
*Estado:* En desarrollo — fase inicial (arranque esta semana) +
*Plataforma:* Android +
*Lenguaje:* Kotlin (100%) +
*Backend:* Firebase (Cloud Firestore | Authentication) +
*UI:* Jetpack Compose +
*Arquitectura:* Clean / Layered (Presentation · Domain · Data)
====

== Sobre el proyecto

*ARRAX* (Asistente de Registro y Respuesta Automatizada eXtensible) es una plataforma móvil Android orientada a la asistencia, automatización y trazabilidad de procesos operativos.

El proyecto nace de un escenario real: la gestión de pedidos y procesamiento de productos por encargo en un punto de venta de carne de cerdo. Sin embargo, el objetivo de ARRAX **no** es convertirse en un ERP especializado en carnicerías. Ese escenario es el *laboratorio* que permite diseñar una arquitectura de software capaz de modelar, asistir y automatizar procesos físicos que ocurren fuera de una computadora.

[quote]
ARRAX no busca reemplazar el proceso de trabajo. Busca acompañarlo.

== Concepto

La mayoría de las aplicaciones administrativas se diseñan alrededor de formularios, tablas y registros. ARRAX parte de una perspectiva distinta:

[source]
----
Trabajo físico  →  ARRAX (Detecta · Registra · Asiste · Automatiza)  →  Información útil
----

La interfaz no debe convertirse en una interrupción del trabajo. Por eso el sistema prioriza:

* Interacciones rápidas.
* Información contextual (mostrar solo lo relevante al paso actual del proceso).
* Acciones de un solo toque.
* Operación con una sola mano y modo manos libres.
* Actualización de información en tiempo real.

== Problema tecnológico

Los procesos físicos de pequeños negocios suelen depender de herramientas pensadas para oficinas —hojas de cálculo, libretas, sistemas POS tradicionales— que no entienden cómo ocurre físicamente el trabajo.

En el escenario de validación (venta de cerdo por encargo) aparecen problemas concretos:

* Información distribuida entre registros manuales, sin una fuente única de verdad.
* Dificultad para conocer el estado actual de una operación o el límite de stock disponible. +
  _Ejemplo: si el cerdo rinde 25 kg y se apartan 30 kg en pedidos, 5 kg quedan sin respaldo real._
* Errores al convertir entre unidades de dinero y peso ($ ↔ kg).
* Necesidad de consultar o registrar información mientras las manos están sucias u ocupadas.
* Pérdida de trazabilidad entre el momento del pedido y el momento de la entrega/pago.

== Capacidades principales

[cols="1,3", options="header"]
|===
| Capacidad | Descripción

| *Sistema de pedidos*
| Conversión bidireccional automática $ ↔ kg. +
  _Ej: precio $180/kg, solicitud de $360 → 2 kg._

| *Motor de procesamiento por corte*
| Reorganiza dinámicamente el trabajo agrupando por producto en lugar de por cliente. +
  _Ej: Costilla → Juan 2.0 kg + María 1.5 kg = Total 6.5 kg._

| *Estado granular por línea*
| Control a nivel de línea de pedido para rastrear estados parciales: un mismo pedido puede tener cortes ya pesados y otros pendientes.

| *Interacción manos libres*
| Asistente de voz para consultar o registrar pedidos sin mirar la pantalla, con botón físico Bluetooth como activación primaria.

| *Gestión del "Punto de Sangre"*
| Registro de factores de merma por escurrimiento de líquidos y tiempo, para ajustar el peso vendible real frente al peso en canal.
|===

== Stack tecnológico

[cols="1,3", options="header"]
|===
| Componente | Detalle

| Lenguaje | Kotlin
| Plataforma | Android
| UI | Jetpack Compose
| Base de datos / Nube | Cloud Firestore & Firebase Authentication (offline-first)
| Arquitectura | Clean / Layered Architecture (Presentation, Domain, Data)
|===

== Roadmap resumido

Detalle completo en xref:Roadmap.adoc[Roadmap y Fases de Desarrollo].

* *Fase 1:* Modelo de datos y CRUD base (lotes, productos, clientes, pedidos).
* *Fase 2:* Lógica de negocio (conversión $ ↔ kg, estados, inventario, transacciones).
* *Fase 3:* Finanzas (gastos, utilidad, cierre de lote, punto de sangre).
* *Fase 4:* Operación manos libres (voz, botón Bluetooth).
* *Fase 5:* Pulido y accesibilidad.

== Navegación de la documentación

* xref:Architecture-and-Database.adoc[Arquitectura y Base de Datos (Firestore)]
* xref:Voice-Assistant-Logic.adoc[Lógica del Asistente de Voz y Regex]
* xref:Roadmap.adoc[Roadmap y Fases de Desarrollo]

== Contacto

* GitHub: https://github.com/BehLik[BehLik]
* LinkedIn: https://www.linkedin.com/in/likbeh-alejandro-caamal-sabido-6811b7370[Alejandro Caamal Sabido]