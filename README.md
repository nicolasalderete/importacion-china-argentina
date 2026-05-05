# Importacion China Argentina

Sistema de trabajo para identificar, validar y lanzar oportunidades de importacion de productos desde China para vender en Argentina.

## Objetivo

El repositorio organiza el proceso completo: scouting de productos, validacion de mercado, revision preliminar legal/aduanera, busqueda de proveedores, analisis financiero, marketing, operaciones, riesgos y decisiones ejecutivas.

## Estructura

- `docs/00-empresa/`: vision, tesis de negocio, estrategia y roadmap.
- `docs/01-producto/`: criterios, scoring y fichas de productos.
- `docs/02-mercado/`: demanda, competencia, clientes y canales.
- `docs/03-proveedores/`: proveedores, RFQs, auditorias y comparativas.
- `docs/04-importacion-legal/`: requisitos aduaneros, NCM, intervenciones y documentacion.
- `docs/05-finanzas/`: costos, precios, margenes, escenarios y cashflow.
- `docs/06-marketing/`: posicionamiento, branding, contenidos y campanas.
- `docs/07-operaciones/`: logistica, calidad, almacenamiento y fulfillment.
- `docs/08-ventas/`: canales, scripts, funnels y propuestas comerciales.
- `docs/09-riesgos/`: matriz de riesgos, mitigaciones y alertas.
- `docs/10-decisiones/`: decisiones ejecutivas, ADRs y trade-offs.
- `research/`: evidencia cruda o semiprocesada.
- `finance/`: modelos, CSVs, planillas o supuestos financieros.
- `templates/`: plantillas reutilizables.
- `outputs/`: entregables finales.

## Flujo De Trabajo

1. Product Scout propone oportunidades.
2. Market Analyst valida demanda y competencia.
3. Import Compliance revisa NCM probable, restricciones e intervenciones.
4. Supplier Scout busca y evalua proveedores.
5. Financial Analyst modela rentabilidad.
6. Risk Auditor identifica riesgos.
7. CEO Orchestrator decide si avanza, itera o descarta.
8. Documentation Manager consolida los entregables.

## Comandos OpenCode

- `/product-sprint`: ejecuta un sprint de seleccion y scoring de productos.
- `/import-check`: revisa requisitos preliminares de importacion argentina para un producto.
- `/supplier-shortlist`: genera una shortlist de proveedores.
- `/financial-scenario`: arma escenarios financieros preliminares.
- `/go-to-market`: disena una estrategia comercial para un producto.
- `/weekly-review`: consolida avances, bloqueos, riesgos y proximas acciones.

## Reglas Operativas

- No inventar datos; diferenciar hechos, supuestos, inferencias y recomendaciones.
- Registrar fuentes cuando se use informacion externa.
- Documentar decisiones relevantes en `docs/10-decisiones/`.
- Explicitar supuestos en todo analisis financiero.
- Marcar toda conclusion legal, fiscal, aduanera o regulatoria como preliminar si impacta una decision real.
- Validar productos por demanda, margen, competencia, regulacion, logistica, diferenciacion y riesgo.
- Incluir matriz de evaluacion en toda recomendacion de proveedor.

## Seguridad

- No guardar claves, contrasenas, tokens, datos bancarios ni credenciales en el repo.
- No confirmar compras, pagos, ordenes de fabricacion ni compromisos comerciales reales sin intervencion humana.
- Validar decisiones legales, fiscales, aduaneras o regulatorias con profesionales habilitados antes de operar.
