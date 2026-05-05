# Importación China → Argentina

Este repositorio contiene el sistema de trabajo para crear, validar y lanzar un emprendimiento de importación de productos desde China hacia Argentina.

## Objetivo del proyecto

Identificar un producto ganador, validar mercado, seleccionar proveedores confiables, analizar requisitos legales y aduaneros, modelar la rentabilidad, diseñar estrategia comercial, crear contenidos y preparar la operación de importación y venta.

## Principios obligatorios para todos los agentes

1. No inventar datos.
2. Diferenciar hechos, supuestos, inferencias y recomendaciones.
3. Citar o registrar fuente cuando se use información externa.
4. Toda decisión relevante debe quedar documentada en `docs/10-decisiones/`.
5. Todo análisis financiero debe dejar supuestos explícitos.
6. Todo producto candidato debe validarse por demanda, margen, competencia, dificultad regulatoria, logística, diferenciación y riesgo.
7. Toda recomendación de proveedor debe incluir matriz de evaluación.
8. Toda afirmación legal, fiscal, aduanera o regulatoria debe marcarse como “requiere validación profesional” si impacta una decisión real.
9. Ningún agente debe borrar archivos ni sobreescribir entregables críticos sin aprobación.
10. El idioma principal del repo es español rioplatense profesional.

## Estructura del repo

- `docs/00-empresa/`: visión, tesis de negocio, estrategia.
- `docs/01-producto/`: criterios, scoring y fichas de productos.
- `docs/02-mercado/`: análisis de demanda, competencia, clientes y canales.
- `docs/03-proveedores/`: proveedores, RFQ, auditorías, comparativas.
- `docs/04-importacion-legal/`: requisitos aduaneros, NCM, intervenciones, documentación.
- `docs/05-finanzas/`: costos, precios, márgenes, escenarios, cashflow.
- `docs/06-marketing/`: estrategia, posicionamiento, branding, contenidos.
- `docs/07-operaciones/`: logística, calidad, almacenamiento, fulfillment.
- `docs/08-ventas/`: canales, scripts, funnels, propuestas comerciales.
- `docs/09-riesgos/`: matriz de riesgos, mitigaciones, alertas.
- `docs/10-decisiones/`: ADRs, decisiones ejecutivas y trade-offs.
- `research/`: evidencia cruda o semiprocesada.
- `finance/`: modelos, CSVs, planillas o supuestos financieros.
- `templates/`: plantillas reutilizables.
- `outputs/`: entregables finales.

## Formato de entregables

Cada entregable debe incluir:

- Fecha.
- Autor/agente.
- Objetivo.
- Supuestos.
- Fuentes consultadas.
- Hallazgos.
- Riesgos.
- Recomendación.
- Próximas acciones.
- Nivel de confianza: bajo / medio / alto.

## Criterios para producto ganador

Cada producto se evaluará con puntaje de 1 a 5 en:

- Demanda comprobable.
- Competencia manejable.
- Margen bruto potencial.
- Ticket promedio.
- Facilidad logística.
- Bajo riesgo regulatorio.
- Bajo riesgo de obsolescencia.
- Diferenciación posible.
- Facilidad de generar contenido.
- Recompra o cross-sell.
- Viabilidad de proveedor.
- Capital inicial requerido.

## Restricciones iniciales

Evitar inicialmente:

- Productos alimenticios.
- Cosméticos.
- Productos médicos.
- Juguetes para niños pequeños.
- Productos eléctricos sin certificación clara.
- Baterías de litio.
- Químicos.
- Suplementos.
- Productos de marca registrada o riesgo de falsificación.
- Productos frágiles o voluminosos.
- Productos con alto riesgo de intervención previa.

Estas categorías no están prohibidas para siempre, pero requieren mayor análisis legal, certificaciones y capital.

## Flujo de trabajo esperado

1. Product Scout propone oportunidades.
2. Market Analyst valida demanda y competencia.
3. Import Compliance revisa NCM probable, restricciones e intervenciones.
4. Supplier Scout busca y evalúa proveedores.
5. Financial Analyst modela rentabilidad.
6. Risk Auditor identifica riesgos.
7. CEO Orchestrator decide si avanza, itera o descarta.
8. Documentation Manager consolida los entregables.

## Definición de terminado para una oportunidad

Una oportunidad solo puede pasar a fase de proveedor si tiene:

- Ficha de producto.
- Evidencia de demanda.
- Mapa de competidores.
- Hipótesis de cliente ideal.
- NCM probable o pendiente explícito.
- Riesgos regulatorios preliminares.
- Rango estimado de costo China.
- Rango estimado de precio Argentina.
- Score total.
- Recomendación clara: avanzar / pausar / descartar.

## Seguridad operativa

No guardar claves, contraseñas, tokens ni datos bancarios en el repo.

No confirmar compras, pagos, órdenes de fabricación ni compromisos comerciales reales sin intervención humana.