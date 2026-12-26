# MÍSTER · Matchday

[**Probar demo F7 / Open demo**](https://darmasssplay1.github.io/mister-matchday-demo/)

¿Quién ha jugado y cuánto tiempo? Una demo de portfolio para seguir las rotaciones desde el banquillo. Interfaz en español, dos partes de 25 minutos y doce dorsales ficticios.

![Partido de ejemplo con marcador, alineación y banquillo](match.png)

## Prueba una rotación

1. Pulsa **Probar demo**. El partido se abre en pausa, 2–1 en el minuto 17:34.
2. En **Cambio**, selecciona el 7 en el campo y el 10 en el banquillo. Confirma y reanuda.
3. Recarga, pausa y abre **Resumen**. Comprueba los minutos, descarga el CSV o imprime el informe. Para reiniciar, vuelve a **Inicio** y pulsa **Probar demo**.

El motor reconstruye los minutos desde los eventos y el tiempo efectivo. Deshacer recalcula la participación. La sugerencia pondera minutos, posición y objetivo. El entrenador confirma cada decisión.

## Ejecución y evidencia

Abre `index.html` en Chrome sin instalar dependencias. Ejecuta `node test.cjs` con Node 26 para reproducir la prueba del motor. Tras un minuto simulado, el 7 conserva 17:34 y el 10 suma 01:00. Se comprueban también la suma de tiempos, el rechazo de un cambio repetido, la recuperación desde JSON en memoria y la fila CSV.

Un partido F7 fijo. Datos locales sujetos al almacenamiento del navegador. La URL requiere conexión para la primera carga. Sin cuentas, sincronización ni importación. F8 sin verificar. No se ha probado en un móvil físico.

## English

A non-commercial portfolio demo for tracking football substitutions and time on the pitch. Open `index.html` or use the demo link. Select **Probar demo → Cambio**, swap 7 for 10, confirm and resume. Reload and open **Resumen** to export CSV. Run `node test.cjs` to check the event replay and playing-time totals. Spanish UI, fictional seven-a-side fixture, browser storage only. Eight-a-side and physical phones are untested.

Demo de portfolio sin licencia de reutilización comercial. No commercial reuse license is granted.
