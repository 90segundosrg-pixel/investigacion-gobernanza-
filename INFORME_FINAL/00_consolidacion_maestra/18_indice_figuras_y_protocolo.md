# Índice maestro de figuras analíticas — 2026-12-05

Por instrucción del usuario, se excluyen del índice analítico las cinco capturas F1–F5 del Anexo F de Fase 4. Se preservan los soportes originales. No se publican capturas ni datos personales.

Inventario recuperado de conversaciones accesibles. Numeración provisional; no equivale a figuras finales validadas. Los datos heredados de chats requieren cotejo con matrices originales antes de publicación académica.

| ID | Figura | Base / datos | Estado |
|---|---|---|---|
| FA01 | Modelo analítico de incidencia ciudadana | Estándares jurídicos, funcionamiento, trazabilidad, resultados, triangulación | Propuesta conceptual |
| FA02 | Cadena de trazabilidad documental | Propuesta → tratamiento → decisión → ejecución → seguimiento | Propuesta metodológica |
| FA03 | Escala de autoridad de Fung | CTP 3, cabildo 3 reforzado, veedurías 2 provisional; Fase 4 §4.7 | Clasificación del diseño jurídico, no práctica |
| FA04 | Distribución de registros PDM según relación con decisión final | Fase 4 tabla 5: no aplica 9, sin cotejar 7, vínculo declarado 8, coincidencia temática 10, trazabilidad 0 | Datos reportados en Fase 4 |
| FA05 | Flujo de análisis documental OE2 | Avance y verificación en paralelo → cotejo → matriz consolidada | Diagrama recuperado conceptualmente |
| FA06 | Distribución temporal de actas CTP Los Patios | 2020:3, 2021:5, 2022:2, 2023:0, 2024:2; 8 principales, 4 contextuales | Cotejo pendiente |
| FA07 | Composición temporal de matriz principal CTP Los Patios | 19,17,10 registros en 2020,2021,2022; total 46 | Cotejo pendiente |
| FA08 | Secuencia longitudinal CTP Los Patios 2020–2024 | Actas y actuaciones; integrar FA06 cuando sea pertinente | Propuesta |
| FA09 | Evolución de composición sectorial Decreto 038 | Versiones 1.1:12, 1.2:16, oficial:16 | Cotejo pendiente |
| FA10 | Secuencia administrativa ampliación sectorial | 038→039→043→044→A11→A12; verificar identificadores | Cotejo pendiente |
| FA11 | Cobertura documental PAT-03, PAT-14, PAT-15 | 0/3 con trazabilidad demostrada; Fase 4 y PAT-CTP-012 | Cotejo pendiente; cero no implica inexistencia |
| FA12 | Ruta de contraste sector salud | Demanda→diagnóstico→programa→meta→indicador→ejecución→control | Propuesta metodológica |
| FA13 | Caracterización sectorial y temporal de veedurías | Matriz B03.09: 76 registros; salud 43,42%; desglose temporal pendiente de recuperar | Cotejo pendiente; no acredita funcionamiento |
| FA14 | Comparación Cúcuta–Los Patios | Matrices municipales homologadas | Pendiente |
| FA15 | Triangulación normativa, documental y testimonial | OE1–OE4; no presumir testimonios aplicados | Propuesta metodológica |

## Especificaciones gráficas
FA02:
```mermaid
flowchart LR
 A[Propuesta] --> B[Tratamiento institucional] --> C[Decisión pública] --> D[Ejecución] --> E[Seguimiento y resultados]
```
Cada eslabón exige evidencia propia.

FA05:
```mermaid
flowchart TD
 A[Corpus documental] --> B[Avance analítico]
 A --> C[Verificación de fuentes]
 B --> D[Cotejo y actualización]
 C --> D
 D --> E[Matriz consolidada OE2]
```

## Continuidad
Consultar README, índices y archivos existentes antes de redactar. Conservar fuentes originales y versiones anteriores. Registrar borradores como tales; publicar redacciones aprobadas mediante el conector con ruta, fuente, fecha, estado y commit verificado. Actualizar figuras sin duplicar; incluir título, fuente, fecha, localizador, unidad de análisis y nota interpretativa. Distinguir coincidencia temática, vínculo declarado y trazabilidad demostrada. No publicar datos personales ni material reservado en repositorio público. No afirmar acceso integral a chats ni guardado automático. Mantener resultados antes de limitaciones y conclusiones. No modificar delimitación temporal sin validación; mantener separados registros PDM y unidades CTP. No declarar entrevistas ejecutadas sin evidencia.

## Directriz vigente — informe final
Por instrucción del usuario, la etapa de recolección ya ocurrió y el foco actual es procesamiento, sistematización, análisis y consolidación. Esta directriz prevalece sobre el inventario preliminar anterior. Excluir del cuerpo principal F1–F5 y FA05, FA06, FA08 y FA10 cuando solo describan gestiones, inventarios o cronologías de recopilación; conservar como soporte interno. FA07 y FA09 solo si sustentan un hallazgo sustantivo, no por volumen documental. FA01, FA02, FA03 y FA12 solo si explican el método analítico necesario, sin narrar el flujo operativo de trabajo. Priorizar FA04, FA11, FA13, FA14 y FA15 cuando sus datos y alcance estén verificados; no presentar triangulación testimonial como ejecutada sin evidencia. Incorporar nuevas figuras de resultados consolidados: distribución de categorías de incidencia, comparación municipal y por mecanismo, patrones sectoriales, brechas de trazabilidad y factores explicativos acreditados. No inventar cifras ni homologar denominadores incompatibles. Las figuras son candidatas, no obligatorias. Renumerar al cierre. Mantener una descripción metodológica concisa del corpus y sus limitaciones cuando sea necesaria para reproducibilidad. No alterar informes históricos ni eliminar evidencias originales.
