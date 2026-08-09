# Análisis de la red del Metro CDMX con redes multicapa

Proyecto de análisis de redes complejas aplicado al Sistema de Transporte Colectivo Metro de la Ciudad de México, usando un enfoque de **red multicapa** (una capa por cada línea del metro).

## Descripción

El transporte público mueve a más de 1,057 millones de usuarios al año en México. Cuando una línea entra en mantenimiento o sufre retrasos, los usuarios enfrentan tiempos de espera y traslado mayores a los habituales. Este proyecto modela el metro de la CDMX como una red multicapa (inspirado en *A Multilayer Perspective for the Analysis of Urban Transportation Systems*, Aleta et al. 2017) para:

1. Modelar la red del metro con un enfoque multicapa, donde cada línea es una capa y los transbordos conectan capas.
2. Comparar los hallazgos con el análisis de *Applying complex network theory to the analysis of Mexico City metro network (1969–2018)*.
3. Identificar las estaciones más importantes de la red según distintas medidas de centralidad.
4. Simular el cierre o retraso de líneas clave (como la Línea 3 y la Línea B) y analizar su impacto en la conectividad y los tiempos de traslado del resto de la red.

## Metodología

- Se construyó una red base con [OSMnx](https://github.com/gboeing/osmnx) a partir de datos de OpenStreetMap.
- Cada línea del metro se modeló como una capa (grafo) independiente con `NetworkX`, conectando estaciones consecutivas.
- Las estaciones compartidas entre líneas (transbordos) se usaron para conectar las capas entre sí.
- Se calcularon tres medidas de centralidad para evaluar la importancia de cada estación:
  - **Centralidad de grado**: cuántas líneas pasan por una estación.
  - **Centralidad de intermediación**: qué tanto una estación conecta rutas más cortas entre otras estaciones.
  - **Centralidad de cercanía**: qué tan rápido se puede llegar desde una estación a todas las demás.
- Se simularon retrasos en tramos específicos (Centro Médico–Etiopía en la Línea 3, Centro Médico–Lázaro Cárdenas en la Línea 9) y se visualizó el impacto con mapas de calor.

## Resultados principales

- Las líneas 9 y 12 destacan como elementos clave de la red, tanto en centralidad como en eficiencia de transbordos.
- Centro Médico se mantiene como uno de los nodos más importantes en centralidad de intermediación, por conectar las líneas 3 y 9.
- Un retraso en la Línea 3 (Centro Médico–Etiopía) tiene impacto notable en esa línea, pero no afecta significativamente a la Línea 12 gracias a rutas alternativas.

## Limitaciones

- No se contó con datos precisos de tiempos de traslado reales entre estaciones (se simularon).
- No se incluyeron otros medios de transporte (Metrobús, trolebuses, autobuses).

## Posibles extensiones

- Agregar capas de otros medios de transporte (Metrobús, caminata entre estaciones cercanas).
- Incorporar datos en tiempo real (frecuencias de trenes, horas pico).

## Tecnologías utilizadas

- Python
- NetworkX (modelado de grafos y cálculo de centralidades)
- OSMnx (descarga de datos geoespaciales de OpenStreetMap)
- Pandas / NumPy (manejo de datos)
- Matplotlib / Seaborn (visualización, incluyendo red multicapa en 3D y mapas de calor)

## Cómo correrlo

1. Abre `Proyecto_comentado.ipynb` en Google Colab (recomendado, por la dependencia de `osmnx`).
2. Ejecuta las celdas en orden. La primera celda instala `osmnx`.
3. Nota: el proyecto hace llamadas de geocodificación por cada estación, por lo que la construcción inicial de la red puede tardar varios minutos y requiere conexión a internet.

## Reporte completo

El reporte con el marco teórico, metodología y resultados completos está en [`Seminario_de_Redes.pdf`](./Seminario_de_Redes.pdf).

## Autor

Martín Eduardo Vázquez García — Facultad de Ciencias, UNAM
