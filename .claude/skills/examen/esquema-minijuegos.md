# Esquema de `minijuegos-datos.json`

`construir-minijuegos.mjs` lo valida y genera `<carpeta>/minijuegos/{carrera,plataformas,cronologia,clasifica}.html` (la carrera solo existe en 3D).
El tema visual, `meta` y algunos textos (`puntos`, `moneda`, `selloAcierto`, `selloFallo`, `silenciar`, `activarSonido`) se toman de `juego-datos.json`.
Todo el contenido sale de `apuntes.md` y va **en el idioma del material**. Ejemplo completo: `examen/revolucio-francesa/minijuegos-datos.json`.

## Estructura
```jsonc
{
  "textos": {                 // interfaz común (todas obligatorias)
    "jugar", "pausa", "continuar", "reiniciar", "record", "tambienTactil", "victoria", "finPartida", "guanyes",
    "nuevoRecord", "repetir", "volver", "vidas", "porta", "ai", "encerts", "errors", "objetos", "ronda", "temps",
    "pistaCronoTactil", "pistaCronoTeclado", "deixaAqui", "ratxa",
    "restants", "tempsEsgotat",
    "triaTactil", "triaTeclat", "rapidesa",  // carrera: indicación al pararse ante las puertas y nombre del bonus
    "musica", "silenciarMusica", "activarMusica",  // opcionales: crédito y botón de música
    "volverExamenes",  // opcional: botón para volver a la portada con todos los temas (barra superior y ventana final); sin él se usa "volver"
    "audio", "ambiente", "efectos", "detalleAmbiente", "detalleEfectos", "activat", "desactivat"  // opcionales: interruptores del menú de pausa
  },

  // Campos comunes a los 4 juegos:
  //   titulo, subtitulo, textoVictoria, (textoDerrota),
  //   instrucciones: { "tactil": [["icono o tecla", "texto"], ...], "teclado": [[...], ...] }
  //   premio: { "objetivo": puntos que dan el premio completo, "tope": lliures máximas (300 recomendado) }

  "carrera": {                // datos de la carrera 3D (carrera.html). Correr por 3 carriles hacia un objetivo; en cada puerta el corredor SE DETIENE
                              // y no sigue hasta que se elige (1/2/3, tocar la puerta o el botón del panel).
                              // La pregunta solo aparece al pararse. Sin límite de tiempo; bonus de rapidez
                              // (+100 si responde en <= 2 s, baja hasta 0 a los 10 s). Fallo = -1 vida.
    "sonido": {                           // opcional (ver "Sonido" más abajo)
      "preset": "revolucion",             // revolucion | antiguedad | medieval | naturaleza | tecnologia
      "volumenMusica": 0.55,
      "musica": { "archivo": "audio/marsellesa.mp3", "titulo": "La Marseillaise", "interprete": "United States Navy Band",
                  "anio": "c. 1987", "licencia": "Domini públic", "fuente": "https://commons.wikimedia.org/wiki/File:La_Marseillaise.ogg" }
    },
    "escena": "paris-1789",               // opcional: paris-1789 (por defecto) | placa-base (bus de datos hasta la CPU) | industrial (tren hasta Liverpool) | front-1918 (corresponsal hasta la oficina de telégrafs)
    "objetivo": "la Bastilla",            // meta del recorrido (nombre del lugar)
    "sufijo3d": " 3D",                   // opcional: se añade al título (por defecto " 3D"; "" para no añadir nada)
    "textoLlegada": "…",                  // opcional, placa-base, industrial y front-1918: rótulo que aparece al llegar ("Instrucció executada!" / "Benvinguts a Liverpool!" / "Crònica enviada: armistici!")
    "objeto": { "plural": "Escarapel·les" },
    "vidas": 3,
    "numPuertas": 8,                      // se eligen al azar de "puertas" en cada partida
    "puertas": [                          // >= numPuertas; mejor 10-12 para que varíe
      { "pregunta": "…", "opciones": ["…", "…", "…"], "correcta": 0 }  // 3 opciones (una por carril), <= 14 caracteres
    ]
  },

  "plataformas": {            // salto 2D: recorrido con huecos, plataformas y enemigos; en cada parada, tres bloques con las respuestas
                              // que se golpean saltando desde abajo (o con 1/2/3, tocando el bloque o el botón del panel).
                              // Una barrera impide seguir hasta responder. Fallo = -1 vida; caer a un hueco o tocar un enemigo = -1 vida.
    "escena": "paris-1789",               // opcional: paris-1789 (por defecto) | placa-base | industrial | front-1918 (las mismas que la carrera)
    "objetivo": "la Bastilla",            // meta del recorrido
    "objeto": { "plural": "Escarapel·les" },
    "textoLlegada": "La Bastilla és nostra!",   // opcional: rótulo que aparece en la meta
    "vidas": 3,
    "numPreguntas": 6,                    // se eligen al azar de "preguntas"
    "hudPregunta": "Pregunta", "textoSalta": "Salta",          // opcionales: etiqueta del marcador y texto del botón táctil
    "notaTeclat": "…", "notaTactil": "…",                      // opcionales: indicación bajo la pregunta (si faltan, triaTeclat/triaTactil)
    "preguntas": [                        // >= numPreguntas; mejor 8-10, distintas de las de la carrera
      { "pregunta": "…", "opciones": ["…", "…", "…"], "correcta": 0 }  // 3 opciones, <= 16 caracteres
    ],
    "sonido": { … }                       // opcional, como en "carrera" (se puede reutilizar la misma música)
  },

  "cronologia": {             // arrastrar hechos a su fecha
    "tiempoRonda": 45,
    "rondas": [               // 3-4 rondas, en orden cronológico
      { "titulo": "…", "eventos": [ { "texto": "…", "fecha": "14/7/1789", "orden": 1789.53 } ] }  // 4-6 eventos; fecha y orden únicos por ronda
    ]
  },

  "clasifica": {              // lanzar tarjetas a izquierda o derecha
    "tiempoRonda": 30,
    "rondas": [               // 3 rondas de 8 tarjetas, equilibradas entre los dos lados
      { "izquierda": "Privilegiats", "derecha": "Tercer Estat", "tarjetas": [ { "texto": "Noblesa", "lado": "izquierda" } ] }
    ]
  }
}
```

## Cómo adaptar a otros temas
- **carrera**: el "objetivo" es el lugar o meta del tema (p. ej. "Troia", "el cim"). Las preguntas de las puertas deben tener respuestas muy cortas (años, nombres, una palabra).
- **cronologia**: si el tema no es histórico, usa secuencias de un proceso (fases de la mitosis, pasos de un método) con `orden` 1, 2, 3… y `fecha` como etiqueta del paso.
- **clasifica**: dos categorías excluyentes por ronda (vertebrado/invertebrado, metal/no metal…).

## Carrera 3D (`carrera.html`)
Única versión de la carrera, con Three.js (plantilla `minijuegos/carrera3d.html`). Usa la sección `carrera` de los datos.
- Controles: ← → / A D o deslizar/tocar para cambiar de carril; en las puertas, 1/2/3, tocar la puerta 3D o los botones del panel.
- Escena generada por código (sin imágenes externas): calle de adoquines con casas del París de 1789, faroles colgados, luna y estrellas, corredor low-poly animado, barricadas con soldados del rey, escarapelas, puertas con carteles y, al final, la plaza con la Bastilla (bandera, multitud y fuegos artificiales).
- Three.js r159 incrustado desde `minijuegos/vendor/three.min.js` (licencia MIT en `vendor/THREE-LICENSE.txt`): funciona sin internet. Peso ≈ 1,4 MB con música.
- Rendimiento: resolución limitada y **calidad automática** (si baja de ~40 fps quita sombras y luego resolución). Sin WebGL muestra un aviso.
- Escenarios (`carrera.escena`): `paris-1789` (por defecto), `placa-base` (bus de datos de una placa base hasta la CPU) e `industrial` (la locomotora de Stephenson recorre las vías entre fábricas con chimeneas, esquiva vagonetas de carbón, recoge xílings y llega a la estación de Liverpool, cuyo nombre sale de `carrera.objetivo`) y `front-1918` (un corresponsal con gorra y banderola de PREMSA corre por pasarelas de madera sobre el barro entre casas en ruinas, árboles muertos y postes de telégrafo; esquiva sacos terreros, caballos de frisa con alambre y cajas, recoge telegramas y llega a la oficina de telégrafos, cuyo rótulo sale de `carrera.objetivo`; en la llegada la gente celebra y hay bengalas. Sin violencia explícita. En `plataformas` los enemigos son ratas de trinchera y las barreras, alambradas). Otro tema necesita una escena nueva en `carrera3d.html` (y añadirla a `ESCENAS` en `construir-minijuegos.mjs`) u omitir `carrera`.
- Textos opcionales: `sinWebgl`, `sinWebglAyuda`.

## Sonido
Tres canales independientes: **música**, **ambiente** y **efectos** (este último comparte preferencia con el examen). En la cabecera hay botón de música y de efectos; en el **menú de pausa** hay un interruptor por cada canal que tenga el juego (los minijuegos sin `sonido` solo muestran Efectes). Cada preferencia se guarda en `localStorage` (`…:musica`, `…:ambiente`, `…:sonido`).
- **Música**: una grabación real de dominio público o CC0, incrustada. Suena en bucle; en `carrera` su tempo sigue la velocidad (0,9×–1,15×, sin cambiar el tono) y baja de volumen cuando el corredor se para ante las puertas.
  - Buscar en Wikimedia Commons (espacio de nombres File, `filetype:audio`). Buenas fuentes: bandas militares o de gobiernos (p. ej. U.S. Navy Band, U.S. Air Force Band: obras del Gobierno de EE. UU., dominio público) y grabaciones antiguas marcadas como dominio público.
  - Descargar y comprimir: `node "<ruta del skill>/audio.mjs" "File:Nombre.ogg" "<carpeta>/audio/nombre.mp3" 48` → MP3 mono 48 kbps (~6 KB por segundo). Rechaza licencias no libres. Necesita ffmpeg (`pip install --user imageio-ffmpeg`).
  - Completar a mano `interprete` y `anio`; `licencia` y `fuente` salen del `.credito.json` generado. El crédito se muestra en la intro y en el resultado.
- **Ambiente y efectos**: sintetizados por código según el `preset`:

| preset | Ambiente | Ocasional | Percusión / redoble | Fanfarria y trompeta |
|---|---|---|---|---|
| `revolucion` | multitud | campanas de alarma | caja militar | metal (dientes de sierra) |
| `antiguedad` | viento | — | tambor de marco | lira (triangular) |
| `medieval` | multitud | campanas | tabor | chirimía (cuadrada) |
| `naturaleza` | agua/hojas | pájaros | madera | campanillas (seno) |
| `tecnologia` | pulsos graves | — | electrónica | cuadrada |

- Momentos en `carrera`: pasos sobre adoquines, golpe de madera (barricada), tintineo (objeto), redoble mientras se elige, cañonazo + fanfarria (acierto), trompeta grave (fallo), aclamación + campanas (victoria), tambor lento (derrota).
- Los demás minijuegos pueden usar `MJ.sonido` y los mismos efectos (`MJ.sfx.*`) si se les añade `sonido` en sus datos.

## Resultado para la integración con el examen
Al terminar, cada minijuego:
- Guarda récord en `localStorage` (`juego-estudio:<meta.id>:minijuegos` → `{ <id>: { record, mejorLliures, partidas } }`).
- Calcula `lliures = round(tope × min(1, puntos / objetivo))` y 0-3 estrellas (30 %, 60 %, 90 % del objetivo).
- Envía `window.parent.postMessage({ tipo: 'minijuego', id, puntos, lliures, estrellas, victoria }, '*')` y lanza `CustomEvent('minijuego-fin')`.
- Si está dentro de un iframe muestra "Torna a l'examen", que envía `{ tipo: 'minijuego-cerrar', id }`.
- **Todavía no modifica el progreso del examen**: eso se hará al integrarlos.
