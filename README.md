# FIFA Foundation

Extensión de bloques para micro:bit v2 usada en el kit de robótica educativa de FIFA Foundation.

## Organización de los bloques
Los bloques se agrupan según lo que hacen o devuelven, y cada grupo tiene su tono de naranja:

| Grupo | Color | Bloques |
|---|---|---|
| Eventos | naranja claro | al pulsar BOTÓN, al tocar TÁCTIL, si hay OBSTÁCULO, si DISTANCIA es menor a, al detectar COLOR |
| Entradas lógicas | naranja claro | BOTÓN, TÁCTIL, COLOR detectado, OBSTÁCULO |
| Entradas numéricas | naranja claro | DISTANCIA, TEMPERATURA / HUMEDAD (DHT11), LUZ, HUMEDAD DEL SUELO |
| Salidas | naranja medio | LED (prender/apagar y brillo), COLOR RGB (selector de color y apagar), MATRIZ 8x8 (dibujar, número y borrar), LCD (número y borrar) |
| Motores | naranja oscuro | MOTOR (sin velocidad y parar), SERVO, HÉLICE |

La subcategoría **••• más**, en el índice debajo de FIFA Foundation, tiene los bloques
menos usados, ordenados en los mismos grupos:

| Grupo | Bloques |
|---|---|
| Eventos | al mover JOYSTICK hacia +X/-X/+Y/-Y, al pulsar BOTÓN del JOYSTICK, al seguir LÍNEA |
| Entradas lógicas | JOYSTICK pulsado, LÍNEA |
| Entradas numéricas | POTENCIÓMETRO, JOYSTICK X/Y, nivel de COLOR |
| Salidas | mostrar COLOR RGB R G B, desplazar en MATRIZ (texto), escribir en LCD (texto), [deshabilitar ▾] PANTALLA del micro:bit |
| Motores | mover MOTOR a velocidad, mover SERVO gradualmente |

## Qué maneja
- Motores DC con control de dirección y velocidad.
- Sensores digitales: botón, táctil, obstáculo, seguidor de línea, ultrasonido y DHT11
  (temperatura y humedad en un solo bloque).
- Sensores analógicos: humedad de suelo, luz y potenciómetro.
- Joystick (ejes X/Y y pulsador) y sensor de color (canales RGB y detección).
- Eventos: los bloques "al …" ejecutan su contenido una vez cada vez que la condición
  empieza a cumplirse (por ejemplo, al pulsar el botón), sin necesidad de un "para siempre".
- LED simple: prender, apagar y ajustar el brillo (0 a 255) en cualquiera de los 4 puertos.
- Tira RGB: se marcan en una grilla los LEDs (0 a 5) que toman el color.
- Matriz 8x8 I2C (HT16K33, dirección 0x70): dibujo, texto o número en movimiento (velocidad
  fija de 200 ms por columna) y borrado.
- Pantalla LCD I2C: texto o número en una posición (x, y).
- Actuadores: servos y hélice.

## Puertos
Cada bloque solo ofrece los puertos compatibles con su componente:

| Puertos | Componentes |
|---|---|
| 0, 1, 2, 3 | botón, táctil, obstáculo, LED, DHT11, tira RGB, servo |
| 0, 1 | humedad de suelo, luz, potenciómetro |
| 1 | joystick, seguidor de línea, ultrasonido, hélice |
| IIC | matriz 8x8, sensor de color, LCD |

## Nota de pines
El ultrasonido, el seguidor de línea, la hélice y el joystick comparten P1/P2 (puerto 1),
así que usa solo uno a la vez. El seguidor de línea y el pulsador del joystick usan P10, que
comparte la pantalla de la micro:bit: usa "deshabilitar PANTALLA del micro:bit" (en "… más")
al iniciar.

## Idiomas
Los bloques están disponibles en inglés (idioma base) y español
(_locales/es). El editor de MakeCode elige automáticamente según su
configuración de idioma.

Nota: ni la pantalla LCD ni la matriz 8x8 pueden mostrar acentos ni
la letra ñ. Son limitaciones de la tabla de caracteres del hardware.

## Licencia
MIT
