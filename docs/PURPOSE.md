# Propósito — un lenguaje condensado y el bucle que lo enseña

Marco del proyecto, en palabras del dueño ordenadas el 19-dic-2026. Los nombres que lo sostienen
están en [`docs/GLOSSARY.md`](GLOSSARY.md).

## Lo que está haciendo Jorge

No está etiquetando videos: está **escribiendo un lenguaje condensado** sobre títulos.

- El título de YouTube es la **frase larga**; los tags son la misma frase **comprimida**.
- La compresión **es el vector de importancia**: qué manda y qué es accesorio en ese título.
- El resultado no describe el objeto: dice qué es importante en él y qué se quiere hacer con él.

## Para quién trabaja el lenguaje

| Para el humano (jorge) | Para el modelo (Lisa, cualquier LLM) |
|---|---|
| busca y **encuentra con unos clics** lo que recuerda haber visto | es un LLM: **predice** a partir de lo que tiene delante; los tags le dicen **qué es importante** en ese título de sesión o de bookmark |
| quien nos lee: la **bodega de vinos** — un GUI para filtrar y encontrar | el título condensado es la consigna: el tag no describe, **gobierna la predicción** |

## El bucle (por qué ahora sí converge)

```
     Lisa propone tags + carpeta
          ↓
     Jorge corrige (o el reporte de tags lo marca)
          ↓
     la regla queda escrita: ontology/README.md · vocabulario.md · historial.md · aprendizaje/
          ↓
     Lisa re-aplica la regla en la próxima nota
```

Las tres piezas que cierran el bucle y que antes no existían:

| Pieza | Qué aporta al entrenamiento |
|---|---|
| **Black Box** (captura) | el material entra solo: 1 221 notas de YouTube en el vault (`YouTube/`) sobre 1 372 `.md` del vault total; 70 esperando en `por-ordenar` (medido 19-dic-2026) |
| **Obsidian + Web Clipper** | el lugar donde el tag **vive y se mira**: frontmatter, panel de ADN (`dna0…dna9`), Bases; ahí se corrige y ahí queda la evidencia |
| **La ontología escrita** | la regla deja de estar en la cabeza: `ontology/` (README, vocabulario, historial, canales, aprendizaje) es el archivo que manda |

**Una honestidad que es parte del marco:** con reglas y ejemplos no cambian los pesos del
modelo. Lo que lo entrena es lo que está delante (la ontología, los 1 221 ejemplos, las
correcciones del historial) más lo que queda escrito en sus notas de trabajo. El **depósito
real** del entrenamiento es **el vault y la ontología**, no el modelo: es del dueño, auditable
y releíble.

## Por qué antes no

Sin un corpus donde la regla se jugara y sin un archivo donde una regla le ganara a otra, las
reglas que Jorge dictaba durante el *hermes hackaton* se contradecían. Con el vault, el
vocabulario, el historial y la captura, la regla se escribe una vez y se puede contrastar con
mil notas.

## La bodega de vinos (el GUI)

Un sistema así necesita un lugar para filtrar y encontrar: eso es **FVC** (ver `GLOSSARY.md`).

- **Make It Smart** — ventanas de *bookmarks* y *sesiones* (pendiente de construir).
- **Obsidian** — panel de ADN sobre `dna0…dna9`.
- **Logseq** — el Navigator de la referencia (medido: 573 → 244 → 60).

## Lo que Logseq agrega

En Logseq 2 (DB) un tag **no es texto: es una clase**, con propiedades tipadas, herencia
(`extends`) y consultas Datalog. Eso permite que **LSI** pase de gramática implícita a
**gramática con tipos**: cada tag declara su eje (`iq0…iq9`), su definición y su acción, y un
título etiquetado deja de ser texto anotado para volverse una fila interpretable, consultable y
navegable.

## Dónde vive este marco

1. Este archivo — `docs/PURPOSE.md` (repo `hermes-make-it-smart`).
2. `ontology/README.md` §0 — vault de Obsidian (`Main_Info`).
3. Página `Glosario FVC-LSI` §4 — grafo `Logseq`.
