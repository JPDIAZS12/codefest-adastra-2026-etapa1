# CODEFEST AD ASTRA 2026 — Etapa 1: Base de Conocimiento

Sistema de recuperación multilingüe (ES/EN/PT) sobre el corpus de fuentes
abiertas de ADL, con base vectorial FAISS y grafo de conocimiento.

## Dónde está cada entregable

El directorio `entrega/` de este repositorio contiene los archivos livianos.
**La base vectorial y el grafo van en el Release**, porque superan el límite
de 100 MB por archivo de GitHub.

### Descarga completa

➡️ **[Releases](../../releases/latest) → `entrega.zip`** (358 MB)

Ese ZIP contiene el directorio `entrega/` completo con la estructura exacta
que pide la Sección 1.4 de la guía. Descomprimirlo es todo lo que hace falta.

```
entrega/
├── resultados.jsonl                        50 líneas, q001–q050
├── generador.py                            script de reproducción (§1.5)
├── informe_tecnico.pdf                     documento técnico (8 págs)
├── config.py                               parámetros del sistema
├── consultas.jsonl                         consultas de evaluación
├── src/                                    módulos importados por generador.py
├── base_vectorial/
│   └── encoder_e5-large/
│       ├── index.faiss                     310 MB   ← solo en el Release
│       └── metadata.jsonl                  154 MB   ← solo en el Release
└── grafo/
    └── grafo.graphml                       591 MB   ← solo en el Release
```

## Reproducir los resultados

Las dependencias están en `requirements.txt`, en la raíz de este repositorio.
Desde la raíz del directorio `entrega/` descomprimido:

```bash
pip install -r ../requirements.txt
python generador.py
```

Equivale a la invocación completa del contrato de la Sección 1.5:

```bash
python generador.py --consultas consultas.jsonl \
                    --base-vectorial ./base_vectorial \
                    --salida resultados.jsonl
```

### Tiempo de ejecución esperado

| Etapa | CPU | GPU |
|---|---|---|
| Carga del grafo (591 MB de GraphML) | varios minutos, sin salida por pantalla | igual |
| 50 consultas con re-ranking y grafo | ~2 min por consulta, **~1 h 40 en total** | unos minutos |

Los tiempos están medidos: la corrida completa tardó **99 minutos** de CPU.
`networkx` no lee GraphML en streaming, así que construye el árbol XML entero
antes de convertirlo — por eso la carga inicial no imprime progreso. El script
avisa de ambas cosas al arrancar para que la espera no se confunda con un
cuelgue.

Sin el grafo (`USE_GRAPH = False` en `config.py`) la corrida baja a unos
37 minutos y la recuperación queda puramente vectorial.

## Componentes

**Chunking** híbrido: segmentación por oraciones, empaquetado voraz hasta 450
tokens y solapamiento de una oración entre fragmentos consecutivos. Los cortes
caen siempre en límites oracionales, como exige la Sección 3.

**Encoder**: `intfloat/multilingual-e5-large` (1024 dimensiones, 512 tokens,
licencia MIT), con los prefijos `query: ` y `passage: ` que el modelo requiere.

**Índice**: `IndexFlatIP` sobre vectores normalizados, que da coseno exacto sin
pérdida por cuantización. La línea *i* de `metadata.jsonl` corresponde al
vector *i* del índice (invariante de la Sección 5.3).

**Grafo de conocimiento** (bonus, Sección 7): 157.587 entidades y 1.065.325
relaciones extraídas con NER multilingüe y heurística de patrones verbales. Se
fusiona con el ranking vectorial mediante Reciprocal Rank Fusion.

Las decisiones de diseño y sus justificaciones están en `informe_tecnico.pdf`.
