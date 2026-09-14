= Roadmap y Fases de Desarrollo
:toc:
:icons: font

[NOTE]
Esta semana corresponde al arranque de la *Fase 1*.

== Fase 1 — Base de datos y CRUD
* [ ] Configuración de Firebase (proyecto, reglas de seguridad iniciales)
* [ ] Modelo de datos en Firestore
* [ ] Gestión de lotes
* [ ] Gestión de productos
* [ ] Gestión de clientes
* [ ] Gestión de pedidos

== Fase 2 — Lógica de negocio
* [ ] Conversión `$ ↔ kg`
* [ ] Estados de pedidos (Apartado → Sacado/Pesado → Entregado → Pagado)
* [ ] Inventario y transacciones de Firestore
* [ ] Cuenta acumulada por cliente
* [ ] Cola consolidada por corte (`collectionGroup`)

== Fase 3 — Finanzas
* [ ] Registro de gastos
* [ ] Cálculo de ventas y utilidad
* [ ] Cierre de lote y resumen económico
* [ ] Gestión del "Punto de Sangre" (factores de merma por escurrimiento y tiempo)

== Fase 4 — Operación manos libres
* [ ] Botón físico Bluetooth
* [ ] Reconocimiento de voz (Android `SpeechRecognizer`)
* [ ] Wake-word (Porcupine) — opcional
* [ ] Texto a voz (`TextToSpeech`)
* [ ] Interpretación de comandos — ver xref:Voice-Assistant-Logic.adoc[Lógica del Asistente de Voz]

== Fase 5 — Pulido
* [ ] Alertas de inventario bajo
* [ ] Manejo de peso estimado
* [ ] Accesibilidad y alto contraste
* [ ] Optimización para uso con una sola mano