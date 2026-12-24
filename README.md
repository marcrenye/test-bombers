# Test Bombers

Aplicació web per preparar l'examen tipus test de l'oposició de Bomber/a de la Generalitat de Catalunya.

- 34 temes i unes 2.800 preguntes (oficials d'altres convocatòries i generades a partir del temari).
- Tria temes, nombre de preguntes i tipus (totes, oficials o generades).
- Correcció amb explicació i referència al temari (tema i pàgina).
- Nota amb el criteri oficial: Q = (A − E/4) × 8 / N.
- Apartat d'errors amb repàs espaiat (l'endemà i al cap de 4 dies).

## Estructura
- `index.html`: l'aplicació.
- `data/index.json`: llista de temes i versió.
- `data/tema-XX.json`: preguntes de cada tema.

Per afegir preguntes només cal actualitzar el fitxer del tema i `data/index.json`.

## Instal·lació (PWA)
Es pot instal·lar al mòbil i funciona sense connexió. `manifest.webmanifest` té el nom i les icones; `sw.js` desa una còpia de tots els fitxers i `pwa.js` l'activa. S'instal·la des del menú del navegador. La còpia es renova sola quan canvia `versio` a `data/index.json`: s'ha de canviar sempre que es publica.
