# Product sprint inicial: matriz de 10 productos candidatos

## Fecha

2026-05-05

## Autor/agente

CEO Orchestrator, con aportes de Product Scout, Market Analyst, Import Compliance, Financial Analyst y Risk Auditor.

## Objetivo

Identificar 10 oportunidades preliminares de productos importables desde China hacia Argentina y reducirlas a un top 3 justificado, sin avanzar a proveedores.

## Supuestos

- No se consultaron proveedores ni se solicitaron cotizaciones reales.
- Los rangos de costo China y precio Argentina son preliminares y deben validarse con fuentes actualizadas.
- Las conclusiones regulatorias, fiscales, aduaneras y de NCM son preliminares y **requieren validación profesional**.
- Los productos fueron filtrados para evitar inicialmente alimentos, cosméticos, suplementos, dispositivos médicos, químicos, juguetes para niños pequeños, eléctricos complejos, baterías, marcas registradas y productos frágiles/voluminosos.
- La matriz sirve para priorizar investigación, no para comprar ni importar.

## Fuentes consultadas

- `AGENTS.md`
- `.opencode/skills/product-research/SKILL.md`
- Entregable de Product Scout, 2026-05-05.
- Entregable de Market Analyst, 2026-05-05.
- Entregable de Import Compliance, 2026-05-05.
- Entregable de Financial Analyst, 2026-05-05.
- Entregable de Risk Auditor, 2026-05-05.

> Nota de evidencia: los subagentes no usaron fuentes externas verificadas en esta corrida. Por lo tanto, el nivel de confianza es medio-bajo hasta contrastar con Mercado Libre, Google Trends, redes sociales, tiendas locales, despachante y costos reales.

## Revisión de configuración previa al sprint

- `AGENTS.md` define principios obligatorios, criterios de scoring, restricciones iniciales y flujo esperado.
- `opencode.jsonc` reconoce al `ceo-orchestrator` como agente primario y habilita subagentes necesarios.
- Agentes invocados: `product-scout`, `market-analyst`, `import-compliance`, `financial-analyst`, `risk-auditor`.
- No se invocó `supplier-scout` por restricción explícita: **no avanzar a proveedores todavía**.

## Hallazgos principales

- Se identificaron 10 productos candidatos compatibles con las restricciones iniciales del proyecto.
- Ningún candidato exige avanzar inmediatamente a proveedores; todos requieren más evidencia externa antes de RFQs.
- El top 3 ejecutivo prioriza balance entre mercado, bajo capital inicial, simplicidad logística, riesgo regulatorio manejable y posibilidad de diferenciación.
- Productos con buena demanda aparente fueron pausados cuando el riesgo de calidad, saturación, claims o reputación superó el atractivo inicial.
- Las conclusiones de compliance y finanzas son preliminares y requieren validación profesional o datos reales antes de operar.

## Matriz inicial de scoring Product Scout

Escala 1 a 5. En “Capital inicial requerido”, 5 significa bajo capital requerido y 1 significa capital alto.

| # | Producto | Demanda | Competencia | Margen | Ticket | Logística | Regulatorio | Obsolescencia | Diferenciación | Contenido | Recompra/cross-sell | Proveedor | Capital | Total /60 | Recomendación scout |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | Organizadores de cables premium | 4 | 3 | 4 | 2 | 5 | 5 | 5 | 3 | 4 | 4 | 5 | 5 | 49 | Avanzar |
| 2 | Soporte plegable notebook/tablet | 5 | 3 | 4 | 4 | 4 | 5 | 5 | 3 | 4 | 3 | 5 | 4 | 49 | Avanzar |
| 3 | Cubos organizadores de valija | 4 | 3 | 4 | 4 | 5 | 4 | 5 | 4 | 4 | 3 | 5 | 4 | 49 | Avanzar |
| 4 | Bandas elásticas fitness sin claims médicos | 5 | 2 | 4 | 3 | 5 | 4 | 4 | 3 | 5 | 4 | 5 | 4 | 48 | Investigar más |
| 5 | Organizadores autoadhesivos baño/cocina | 4 | 2 | 4 | 3 | 4 | 5 | 5 | 3 | 4 | 4 | 5 | 4 | 47 | Investigar más |
| 6 | Arnés reflectivo ajustable para mascotas | 4 | 3 | 4 | 3 | 5 | 5 | 5 | 4 | 5 | 4 | 5 | 4 | 51 | Avanzar |
| 7 | Bolsas de compresión manual para ropa | 4 | 3 | 4 | 3 | 5 | 5 | 5 | 3 | 4 | 3 | 5 | 4 | 48 | Investigar más |
| 8 | Kit compacto herramientas bicicleta | 4 | 3 | 4 | 4 | 4 | 5 | 5 | 3 | 4 | 4 | 5 | 3 | 48 | Avanzar |
| 9 | Funda impermeable mochila/valija | 4 | 3 | 4 | 3 | 5 | 5 | 5 | 4 | 4 | 4 | 5 | 5 | 51 | Avanzar |
| 10 | Apoyamuñecas ergonómico teclado/mouse | 4 | 3 | 4 | 3 | 5 | 4 | 4 | 3 | 4 | 3 | 5 | 4 | 46 | Investigar más |

## Matriz ejecutiva consolidada

| # | Producto | Precio Argentina estimado | Costo China estimado | Mercado preliminar | Compliance preliminar | Finanzas preliminar | Riesgo relativo | Decisión CEO |
|---:|---|---:|---:|---|---|---|---|---|
| 1 | Organizadores de cables premium | ARS 5.000–20.000 | USD 0,30–1,50 | Pausar por saturación/commodity | Bajo; validar NCM por material | Alto margen, bajo capital | Bajo | Mantener como alternativa de test/bundle |
| 2 | Soporte plegable notebook/tablet | ARS 12.000–45.000 | USD 2–8 | Pausar/avanzar solo diferenciado | Bajo-medio; evitar electrónica | Medio/alto, sensible a calidad y descuentos | Medio | Pausar hasta validar diferenciación |
| 3 | Cubos organizadores de valija | ARS 15.000–50.000 | USD 2–7 | Pausar por estacionalidad/competencia | Medio por clasificación/rotulado textil | Medio/alto, riesgo de volumen | Bajo | Mantener como alternativa estacional |
| 4 | Bandas elásticas fitness | ARS 10.000–35.000 | USD 1,5–5 | Pausar por saturación muy alta | Medio; evitar claims médicos/látex | Medio/alto pero sensible a descuentos | Medio-alto | Pausar |
| 5 | Organizadores autoadhesivos baño/cocina | ARS 8.000–35.000 | USD 1–5 | Avanzar con selección fuerte | Bajo-medio; validar material/uso | Medio/alto, riesgo devolución por adhesivo | Medio | Investigar, no top 3 por calidad/reputación |
| 6 | Arnés reflectivo mascotas | ARS 10.000–40.000 | USD 1,5–6 | Avanzar | Medio; sintético y sin LED/batería | Medio/alto, riesgo talles/devoluciones | Medio | **Top 3** |
| 7 | Bolsas compresión manual ropa | ARS 8.000–30.000 | USD 0,80–3 | Avanzar con validación | Bajo | Alto margen, bajo capital | Medio | **Top 3** |
| 8 | Kit compacto herramientas bicicleta | ARS 15.000–55.000 | USD 3–10 | Avanzar | Medio por composición del kit | Medio, capital medio/alto | Alto | Pausar por riesgo de calidad |
| 9 | Funda impermeable mochila/valija | ARS 6.000–25.000 | USD 0,80–3 | Pausar/avanzar estacional | Bajo-medio por textil/plástico | Medio/alto, bajo capital | Bajo-medio | **Top 3** |
| 10 | Apoyamuñecas ergonómico teclado/mouse | ARS 8.000–30.000 | USD 1–4 | Pausar por saturación | Medio por claims/material | Medio/alto | Medio-alto | Pausar |

## Top 3 justificado

### 1. Bolsas de compresión manual para ropa

**Por qué entra al top 3**
- Mejor lectura financiera preliminar: costo China bajo, precio local relativamente atractivo y capital inicial bajo.
- Compliance preliminar bajo si se mantiene como bolsa plástica/manual sin componentes especiales.
- Demanda potencial asociada a viajes, organización del hogar, mudanzas y espacios chicos.
- Producto demostrable en contenido: antes/después, compresión, uso en valija o placard.

**Riesgos principales**
- Calidad de cierre, válvula o sellado.
- Reclamos si la compresión no se sostiene.
- Promesa comercial exagerada.

**Validación requerida antes de avanzar**
- Revisar reseñas y quejas de competidores.
- Validar rotación en marketplaces y tendencia estacional.
- Definir estándar mínimo de espesor, cierre y prueba de sellado de 72 horas.

### 2. Funda impermeable para mochila/valija

**Por qué entra al top 3**
- Score Product Scout alto: 51/60.
- Bajo costo unitario, bajo capital inicial y logística simple.
- Riesgo regulatorio bajo-medio si se valida composición textil/plástica.
- Nichos claros: estudiantes, ciclistas, motociclistas, repartidores, viajeros y outdoor urbano.

**Riesgos principales**
- Estacionalidad por lluvia/viajes.
- Talles incorrectos o ajuste flojo.
- Reclamos por uso de la palabra “impermeable” si el material no lo respalda.

**Validación requerida antes de avanzar**
- Decidir claim: “impermeable” vs “resistente al agua”.
- Validar talles iniciales y nicho prioritario.
- Relevar precios y reseñas por canal.

### 3. Arnés reflectivo ajustable para mascotas

**Por qué entra al top 3**
- Score Product Scout alto: 51/60.
- Market Analyst recomendó avanzar por mercado pet emocional, canales claros y diferenciación por reflectividad/talles.
- Buena generación de contenido y posibilidad de cross-sell con correa, chapita, bolsa sanitaria o accesorios pet.
- Producto liviano y no electrónico si se evita LED/batería.

**Riesgos principales**
- Cambios/devoluciones por talle.
- Riesgo reputacional si falla costura, hebilla o ajuste.
- Compliance medio: validar clasificación y composición; evitar cuero natural, LED o baterías.

**Validación requerida antes de avanzar**
- Definir talles iniciales y tabla de medidas local.
- Validar reflectividad real y resistencia de hebillas/costuras.
- Evitar claims absolutos de seguridad.

## Productos no seleccionados y motivo ejecutivo

| Producto | Motivo de no entrar al top 3 |
|---|---|
| Organizadores de cables premium | Muy bajo riesgo y buen margen, pero mercado percibido como commodity y ticket bajo. Mejor como bundle futuro. |
| Soporte plegable notebook/tablet | Demanda amplia, pero alta saturación y necesidad fuerte de diferenciación/material. |
| Cubos organizadores de valija | Buen candidato, pero más estacional y con dudas de clasificación/rotulado textil. |
| Bandas elásticas fitness | Demanda alta, pero saturación muy alta y riesgo por claims/calidad/rotura. |
| Organizadores autoadhesivos baño/cocina | Buen mercado, pero alto riesgo de reclamos por adhesivo y superficies no compatibles. |
| Kit compacto herramientas bicicleta | Mercado interesante, pero mayor riesgo de calidad funcional y reputación. |
| Apoyamuñecas ergonómico teclado/mouse | Competencia alta y riesgo de claims de salud/ergonomía. |

## Decisiones pendientes

- Definir presupuesto máximo para validación inicial y futuro primer lote.
- Definir canal prioritario para validar demanda: Mercado Libre, landing, redes, tiendas especializadas o preventa.
- Definir tolerancia al riesgo de calidad: mínima tasa de devolución aceptable y política de garantía.
- Definir si el top 3 se validará con investigación secundaria o con tests de demanda pagos.
- Definir umbrales para pasar a fase proveedor: evidencia mínima de demanda, margen mínimo estimado, riesgo regulatorio aceptable y estándar de calidad.
- Definir si “funda impermeable” podrá usar claim impermeable o deberá comunicarse como resistente al agua.
- Definir si arnés pet se enfocará en perros pequeños/medianos o mix amplio de talles.

## Recomendación

Avanzar a una fase de **validación comercial y regulatoria más profunda del top 3**, todavía sin proveedores:

1. Bolsas de compresión manual para ropa.
2. Funda impermeable para mochila/valija.
3. Arnés reflectivo ajustable para mascotas.

No avanzar aún a `supplier-scout` ni a RFQs. Primero validar demanda, competencia, claims, NCM tentativo y riesgos de calidad con mayor evidencia.

## Próximas acciones

1. Relevar 10–20 competidores por producto top 3 en Mercado Libre y tiendas locales.
2. Buscar señales cruzadas: búsquedas, reseñas, anuncios, comunidades, contenido orgánico y estacionalidad.
3. Pedir a Import Compliance una revisión más profunda de NCM probable para el top 3.
4. Pedir a Financial Analyst un escenario preliminar por producto con supuestos explícitos.
5. Definir criterios de pase a fase proveedor.

## Nivel de confianza

Medio-bajo. La matriz está bien estructurada para priorizar, pero requiere evidencia externa verificable antes de tomar decisiones comerciales reales.
