= Lógica del Asistente de Voz y Regex
:toc:
:icons: font

== Alcance

La interacción manos libres aplica específicamente a la *pantalla de pesado*, donde el operador suele tener las manos ocupadas o sucias, y las condiciones de luz (exteriores) dificultan leer la pantalla.

== Mecanismos de activación

[cols="1,3", options="header"]
|===
| Mecanismo | Rol

| Botón físico Bluetooth (codo/pie)
| Activación primaria — más confiable en entornos ruidosos y evita problemas de higiene.

| Wake-word (Porcupine)
| Alternativa opcional para activar sin tocar nada, cuando el botón no está disponible.

| Android `SpeechRecognizer`
| Captura y transcribe el comando de voz una vez activado.

| Android `TextToSpeech`
| Confirma cada acción en voz alta, cerrando el ciclo sin necesidad de mirar la pantalla.
|===

== Flujo conceptual

[source]
----
[Botón / Wake-word] → Escuchar comando → Interpretar (regex / intents) → Confirmar en voz → Ejecutar acción
----

== Ejemplo de interacción

[source]
----
Operador: "Costilla para Juan Pérez, dos kilos."
Sistema:  "¿Confirmas dos kilos de costilla para Juan Pérez?"
Operador: "Confirmar."
Sistema:  "Pedido confirmado. Siguiente: María López, kilo y medio."
----

== Interpretación de comandos (regex / intents)

_Sección a desarrollar esta semana._ Ideas iniciales a validar:

* Extraer *corte*, *cliente* y *cantidad* de una frase libre mediante expresiones regulares o un parser simple de intents.
* Normalizar cantidades habladas ("kilo y medio" → `1.5`).
* Manejar comandos de control: repetir, cancelar, corregir, cambiar de corte.
* Definir un vocabulario cerrado de cortes (carne, costilla, codillo, espinazo, chicharrón, manteca, morcilla, higadilla) para reducir ambigüedad en el reconocimiento.

== Preguntas abiertas

* [ ] ¿Se valida el comando por voz antes de ejecutar, o se ejecuta y se permite deshacer?
* [ ] ¿Qué pasa si el reconocimiento de voz falla repetidamente? ¿Hay un fallback automático al botón físico?
* [ ] ¿Los comandos deben soportar variantes regionales de vocabulario (sinónimos de cortes o nombres de clientes)?
* [ ] ¿El asistente necesita reconocer nombres de clientes por voz, o basta con seleccionarlos antes de iniciar el pesado?