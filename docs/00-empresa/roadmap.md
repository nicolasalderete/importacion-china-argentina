# Roadmap inicial del proyecto

## Fecha

2026-05-05

## Autor/agente

CEO Orchestrator

## Objetivo

Construir un sistema operativo para identificar, validar y priorizar oportunidades de importación desde China hacia Argentina, evitando avanzar a proveedores hasta contar con una matriz inicial de 10 productos candidatos y un top 3 justificado.

## Supuestos

- Etapa actual: descubrimiento y priorización preliminar de producto.
- No se realizarán contactos comerciales, compras, pagos ni solicitudes formales a proveedores sin aprobación humana.
- Las conclusiones regulatorias, fiscales, aduaneras y de clasificación NCM son preliminares y requieren validación profesional antes de operar.
- La priorización inicial usará evidencia cualitativa y señales públicas; no reemplaza investigación paga, datos internos de marketplaces ni validación con ventas reales.

## Fuentes consultadas

- `AGENTS.md`
- `opencode.jsonc`
- `.opencode/agents/*.md`
- `.opencode/skills/*/SKILL.md`
- `.opencode/commands/*.md`

## Estado de configuración revisado

- `AGENTS.md` define correctamente principios, estructura, criterios de scoring, restricciones iniciales y flujo esperado.
- `opencode.jsonc` habilita al CEO Orchestrator como agente primario y permite invocar subagentes clave.
- Agentes disponibles para el sprint: `product-scout`, `market-analyst`, `import-compliance`, `financial-analyst`, `risk-auditor`, `documentation-manager`.
- Skills relevantes disponibles: `product-research`, `import-compliance-argentina`, `financial-modeling`.
- Comando alineado con el objetivo: `/product-sprint`.

## Hallazgos

- El repo tiene la estructura documental necesaria para operar el sprint inicial.
- El flujo esperado prioriza producto, mercado, compliance, finanzas y riesgos antes de proveedores.
- La configuración permite invocar los subagentes necesarios para esta etapa.
- La restricción de no avanzar a proveedores queda alineada con el estado actual del proyecto.

## Fases

| Fase | Objetivo | Agentes | Entregables | Criterio de aceptación | Estado |
|---|---|---|---|---|---|
| 0. Setup operativo | Revisar reglas, configuración y alcance | CEO Orchestrator | Roadmap inicial | Configuración revisada y restricciones explícitas | En curso |
| 1. Scouting inicial | Generar 10 productos candidatos importables | Product Scout | Matriz inicial en `docs/01-producto/product-sprint.md` | 10 candidatos con scoring 1-5 y descartes razonados | Completado |
| 2. Validación de mercado | Revisar señales de demanda, competencia y canales | Market Analyst | Validación preliminar consolidada | Cada candidato tiene hipótesis de cliente, competencia y señal de demanda | Completado preliminar |
| 3. Filtro legal preliminar | Detectar riesgos regulatorios/NCM preliminares | Import Compliance | Riesgo regulatorio preliminar por candidato | Productos de alto riesgo quedan penalizados o descartados | Completado preliminar |
| 4. Viabilidad financiera preliminar | Estimar margen, ticket y capital requerido | Financial Analyst | Supuestos financieros por candidato | Cada candidato tiene rangos de costo/precio y score financiero | Completado preliminar |
| 5. Auditoría de riesgos | Identificar riesgos críticos antes de decidir | Risk Auditor | Matriz de riesgos preliminar | Riesgos con probabilidad, impacto y mitigación inicial | Completado preliminar |
| 6. Decisión ejecutiva | Consolidar top 3 y decisiones pendientes | CEO Orchestrator | `docs/10-decisiones/decision-product-sprint.md` | Top 3 justificado y no avance a proveedores documentado | Completado |

## Dependencias críticas

1. No avanzar a proveedores hasta cerrar top 3 preliminar.
2. No modelar rentabilidad fina hasta contar con rangos mínimos de costo China y precio Argentina.
3. No hacer go-to-market hasta confirmar demanda preliminar y riesgo regulatorio tolerable.
4. No tomar decisiones reales de importación sin despachante/contador y fuente oficial actualizada.

## Decisiones pendientes

- Definir presupuesto máximo de capital inicial para el primer lote.
- Definir canal prioritario de venta inicial: marketplace, ecommerce propio, mayorista, B2B o redes sociales.
- Definir tolerancia al riesgo regulatorio: baja, media o alta.
- Definir si se priorizan productos de recompra/cross-sell o ticket alto de compra única.
- Definir rango de tamaño/peso máximo aceptable para logística inicial.

## Riesgos principales

- Elegir productos con demanda aparente pero baja rotación real.
- Subestimar costos de importación, flete, impuestos, comisiones y devoluciones.
- Clasificar incorrectamente NCM o pasar por alto intervenciones/certificaciones.
- Entrar en categorías con alta competencia por precio y baja diferenciación.
- Avanzar prematuramente a proveedores sin evidencia suficiente.

## Próximas acciones

1. Relevar evidencia externa verificable para el top 3: bolsas de compresión manual, funda impermeable mochila/valija y arnés reflectivo mascotas.
2. Construir mapa de competidores, precios, reseñas y objeciones por producto top 3.
3. Profundizar NCM, rotulado y riesgos regulatorios del top 3 con Import Compliance.
4. Modelar escenarios financieros preliminares por producto con supuestos explícitos.
5. Definir criterios objetivos para habilitar o no la fase de proveedores.

## Recomendación

Continuar con validación comercial, regulatoria y financiera del top 3 sin contactar proveedores ni solicitar RFQs hasta contar con evidencia externa verificable y criterios objetivos de pase a fase proveedor.

## Nivel de confianza

Medio. El roadmap está alineado con la configuración del repo, pero la calidad del ranking dependerá de evidencia externa y validación posterior.
