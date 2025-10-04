# Laboratorio 4 — Agentes Inteligentes con CrewAI
**Caso:** Rutas **La Paz (Bolivia) → Santa Cruz de la Sierra (Bolivia)**

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://github.com/mc-ivan/data-mining-final-lab/blob/main/notebook/DataMiningFinal.ipynb)

**Equipo (GRUPO 3)**
- Karen Torrico
- Karen Huacota
- Yesika Luna
- Elvis Miranda
- Iván Mamani


## Descripción breve
Sistema **multiagente** con **CrewAI** para la **planificación y evaluación de rutas**.  
Orquesta **3 agentes** (Investigador → Analista → Optimizador) en **tareas secuenciales**, genera salida en **idioma configurable** (p. ej. **portugués**) y **persiste resultados** en **JSON** y **TXT**.


## Stack principal
- **LLM:** `meta-llama/Llama-3.2-1B-Instruct` (Hugging Face Inference)
- **Orquestación:** CrewAI (3 agentes, proceso secuencial)
- **Integración:** `langchain-huggingface`, `transformers`, `torch`
- **Persistencia:** Guardado automático de resultados (`.json` + `.txt` con timestamp)


## Flujo de trabajo
1. **Investigador**: propone ≥3 rutas con modo, distancia, tiempo y consideraciones.
2. **Analista**: compara costo/tiempo/riesgos/sostenibilidad y justifica.
3. **Optimizador**: elige la **ruta óptima** y explica por qué.
4. **Idioma**: configurable con `{idioma}` (ES/PT/EN…).
5. **Persistencia**: artefactos listos para informe/auditoría.


## Salidas
- **Reporte final** (texto): alternativas, comparativa y **recomendación**.
- **Archivos**:
  - `crew_rutas_YYYY-mm-dd_HH-MM-SS.json` (metadatos + resultado completo)
  - `crew_rutas_YYYY-mm-dd_HH-MM-SS.txt` (versión legible)


## Limitación actual
Esta versión **no integra APIs de ruteo**; las cifras (distancia/tiempo/peajes) son **estimaciones narrativas** del LLM.  
**Próximo paso**: conectar APIs de ruteo y añadir **validadores de plausibilidad** (unidades, rangos, moneda) y **citas de fuente**.


## Ejecución mínima (Colab)

