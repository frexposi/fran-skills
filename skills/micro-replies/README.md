# micro-replies

Modo micro-blogging para Claude Code. Cada respuesta cabe en un presupuesto de
caracteres de prosa.

- **«modo micro»** — 280 caracteres. Por defecto.
- **«modo pico»** — 140 caracteres.
- **«desarrolla»** — levanta el límite en esa respuesta.
- **«modo normal»** — apaga la skill.

El código, las rutas, los diffs y la salida de un comando no cuentan para el
presupuesto. Solo la prosa.

## La idea

El recorte va contra el relleno, no contra la información. La skill nombra seis
patrones de relleno concretos —el trío de ejemplos, el resumen de cierre, el
preámbulo, el menú de alternativas, la narración del proceso y la cautela
falsa— y deja fuera del recorte lo que de verdad importa.

De ahí la regla que la sostiene: **el presupuesto recorta el detalle, nunca el
inventario**. Si hay tres hallazgos, se nombran los tres, aunque sea con dos
palabras cada uno. Lo que se comprime es cuánto se explica de cada cosa, no si
se cuenta. Cuando algo necesita más espacio del que hay, se nombra y se pide
permiso, en vez de decidir en silencio que no merecía contarse.

## Por qué esa regla

Se escribió porque la primera versión falló. Puesta a revisar un diff con tres
problemas, cabía en 164 caracteres reportando **uno** y cerrando con «el resto,
correcto» —que era falso—. El presupuesto no la hizo breve: la hizo callar.

Tres iteraciones sobre el mismo caso, midiendo la prosa y contando hallazgos:

| Iteración | Hallazgos | Prosa | Cierre |
|---|---|---|---|
| 1 | 1 de 3 | 164 car. | «El resto, correcto» — falso |
| 2 | 2 de 3 | 215 car. | «¿La subo ahí?» |
| 3 | **3 de 3** | 253 car. | «¿Cuál desarrollo?» |

Un detalle contraintuitivo del camino: en modo pico, con la mitad de
presupuesto, encontró los tres hallazgos antes que el modo micro. A 140
caracteres no puedes explicar nada, así que solo etiquetas, y etiquetar sale
barato. El presupuesto holgado tienta a explicar el primer hallazgo y quedarse
sin sitio para los demás. De ahí el orden que fija la skill: nombrar primero,
explicar después.

## Efecto medido

Cinco casos, cada uno con y sin skill, sobre un repositorio real.

| Métrica | Con skill | Sin skill |
|---|---|---|
| Prosa media | 193 car. | 1.100 car. |
| Aserciones | 100 % | 76 % |
| Tiempo | 42 s | 71 s |

Lo que no se perdió al recortar importa más que el recorte. En dos casos la
versión con presupuesto avisó de riesgos que nadie había preguntado y pidió
permiso para desarrollarlos, en menos de 250 caracteres. La versión sin
presupuesto, en otro caso, se inventó dos funciones que no existían para
rellenar un ejemplo que nadie pidió.
