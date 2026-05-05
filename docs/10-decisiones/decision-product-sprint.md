# Decisión: Sprint inicial de productos candidatos

## Fecha

2026-05-05

## Estado

Propuesta

## Autor/agente

CEO Orchestrator

## Objetivo

Documentar la decisión ejecutiva del sprint inicial de producto: seleccionar un top 3 para validación profunda y dejar explícito que no se avanza a proveedores en esta etapa.

## Supuestos

- La matriz de productos se construyó con análisis preliminar, sin cotizaciones reales ni contacto con proveedores.
- Los rangos de precio/costo requieren validación con fuentes externas actualizadas.
- Todo análisis legal, fiscal, aduanero, regulatorio o de NCM requiere validación profesional.
- La decisión habilita investigación adicional, no compra, importación ni compromiso comercial.

## Fuentes consultadas

- `AGENTS.md`
- `opencode.jsonc`
- `.opencode/agents/*.md`
- `.opencode/skills/*/SKILL.md`
- Entregables de Product Scout, Market Analyst, Import Compliance, Financial Analyst y Risk Auditor del 2026-05-05.

## Contexto

Se solicitó revisar la configuración del repo, crear el roadmap inicial y ejecutar un plan de trabajo para identificar oportunidades de productos importables desde China hacia Argentina. La restricción principal fue **no avanzar a proveedores todavía** y producir una matriz inicial de 10 productos con un top 3 justificado.

## Opciones consideradas

1. Avanzar rápido a proveedores con productos de mayor score Product Scout.
2. Elegir productos con menor riesgo regulatorio/logístico aunque tengan menor demanda.
3. Consolidar un top 3 balanceando mercado, compliance, finanzas y riesgo, sin proveedores.

## Decisión

Se decide **no avanzar a proveedores** y priorizar para validación profunda los siguientes 3 productos:

1. Bolsas de compresión manual para ropa.
2. Funda impermeable para mochila/valija.
3. Arnés reflectivo ajustable para mascotas.

## Motivo

- Combinan costo unitario preliminar bajo o medio, logística simple y posibilidad de contenido demostrativo.
- Evitan inicialmente categorías críticas: alimentos, cosméticos, médicos, baterías, electrónicos complejos y químicos.
- Tienen oportunidades de diferenciación por calidad, talle, bundle, packaging, nicho y comunicación.
- Presentan riesgos abordables antes de proveedor mediante validación de mercado, claims, rotulado y estándares de calidad.

## Hallazgos

- El ranking puramente cuantitativo no alcanza: algunos productos con buen score fueron pausados por saturación, calidad o claims.
- Bolsas de compresión y fundas impermeables destacan por bajo capital, logística simple y demostrabilidad.
- Arnés reflectivo pet destaca por mercado emocional y diferenciación, aunque exige controlar talles y seguridad percibida.
- Organizadores autoadhesivos y kits de bicicleta tienen atractivo comercial, pero riesgo de calidad/reputación superior para una primera etapa.

## Consecuencias

- `supplier-scout` queda explícitamente fuera de la próxima fase.
- La próxima etapa será investigación secundaria y validación de demanda/competencia para el top 3.
- Productos no seleccionados quedan en backlog, no descartados definitivamente.

## Riesgos

- La evidencia usada en este sprint es preliminar y no incluye fuentes externas verificadas.
- Los rangos de costo/precio pueden quedar desactualizados o no reflejar landed cost real.
- Los productos top 3 pueden fallar por calidad, claims o saturación al validar con datos reales.
- Toda conclusión legal/aduanera/NCM requiere validación profesional.

## Decisiones pendientes

- Presupuesto máximo para validación y eventual primer lote.
- Canal de validación inicial: Mercado Libre, landing, redes, tiendas especializadas o preventa.
- Umbral mínimo de demanda para pasar a fase proveedor.
- Margen bruto/neto mínimo aceptable para seguir investigando.
- Nivel de riesgo regulatorio tolerable.
- Política de claims: especialmente “impermeable”, “reflectivo”, “ergonómico” y cualquier promesa de performance.
- Estándares mínimos de calidad por producto:
  - Bolsas: espesor, cierre, prueba de sellado.
  - Fundas: material, resistencia al agua, talles.
  - Arnés: resistencia de costuras, hebillas, reflectividad y talles.

## Recomendación

Validar el top 3 con evidencia externa y criterios objetivos antes de habilitar cualquier búsqueda de proveedores. Mantener el resto de productos en backlog priorizado.

## Próximas acciones

1. Recolectar evidencia externa del top 3.
2. Construir mapa de competidores y precios por producto.
3. Validar NCM preliminar y posibles obligaciones de rotulado con mayor detalle.
4. Modelar escenarios financieros preliminares por producto.
5. Definir criterios objetivos para habilitar o no la fase de proveedores.

## Nivel de confianza

Medio-bajo. Decisión válida para ordenar la investigación, no para importar ni comprar.
