# Partitura métrica

Cada verso como un pentagrama vocálico sobre su propio texto. Muestra el cómputo silábico, la jerarquía de acentos, las rimas, la aliteración, el timbre consonántico, la melodía de las tónicas y los ecos de sonidos repetidos.

Lenguas: español, italiano, francés, alemán e inglés.

## Usar

Abrí la página publicada y elegí "Instalar" (o "Agregar a la pantalla de inicio") en el navegador. Funciona sin conexión después de la primera carga.

## Cómo funciona

- Español: motor de reglas propio (silabeo, sinalefa, h aspirada opcional, acentuación, rima).
- Italiano, francés, alemán e inglés: [eSpeak NG](https://github.com/espeak-ng/espeak-ng) compilado a WebAssembly da la pronunciación y el acento; reglas propias resuelven el silabeo métrico, la e muda francesa, la sinalefa italiana y el reparto de la letra.
- `espeak-1.wasm` y `espeak-2.wasm` son las dos mitades del módulo de eSpeak NG (paquete npm `espeak-ng` 1.0.2), partido para facilitar la subida.

## Licencia

GPL-3.0, por incluir eSpeak NG. Ver `LICENSE`.
