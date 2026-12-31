# Registro de cambios — Banana Plugs

Todos los cambios notables de **Banana Plugs** se documentan en este archivo.

## [4.0] — 31 de diciembre de 2026

- Nuevo transistor **NPN (ref. BC547)** sin círculo exterior, con terminales C/E verticales y transición suave en la simulación para evitar oscilaciones.
- Etiquetas **B, C y E** siempre derechas en cualquier rotación y estado (*Corte / Activa / Saturación / Roto*) alineado con el alias.
- Nuevos componentes: **LDR**, **NTC** y **Condensador** con simulación básica de carga/descarga.
- **LDR mejorada:** dos orientaciones efectivas (horizontal y vertical), barra amarilla de luz con arrastre global hasta 0%-100%, valor por defecto de 10 MΩ en oscuridad y configuración desde el panel inferior.
- **NTC mejorada:** dos orientaciones efectivas (horizontal y vertical), termómetro rojo de -10 °C a 120 °C con arrastre global, resistencia nominal configurable a 25 °C (10 kΩ por defecto) y control desde el panel inferior.
- Ajuste de brillo del **LED:** comienza a iluminarse a partir de 5 mA y alcanza su brillo máximo en 10 mA.
- Corrección del **sentido del flujo de corriente** en cables conectados a baterías (`+` sale, `-` entra) y al transistor NPN (`C`/`B` entran, `E` sale).
- Icono de eliminar cable colocado siempre en el tramo recto más largo para no crear nodos por error.
- Etiquetas de Resistencia, Bombilla, LED, Condensador, Voltímetro y Amperímetro alineadas a la derecha en vertical.
- Botón de **Feedback** por correo electrónico y actualización de la **Evaluación VCER v4.0 (90 %)**.

## [3.4] — 29 de diciembre de 2026

- Añadido diodo rectificador (1N4007), fusible y detección de cortocircuitos en fuentes CC.

## [3.2] — 2026

- Mejoras de accesibilidad, atajos de teclado (0-8 colores de cable) y exportación PNG limpia.

## [3.1] — 2026

- Animación de flujo de corriente, llave de cruce y doble conmutador.
