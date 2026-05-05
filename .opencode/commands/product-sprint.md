---
description: Ejecuta un sprint completo de búsqueda y scoring de productos.
agent: ceo-orchestrator
---

Ejecutá un sprint de selección de productos para importación China → Argentina.

Objetivo: encontrar 10 productos candidatos y reducirlos a un top 3.

Instrucciones:

1. Invocá a product-scout para generar candidatos.
2. Invocá a market-analyst para validar demanda preliminar.
3. Invocá a import-compliance para detectar riesgos regulatorios.
4. Invocá a financial-analyst para estimar unit economics preliminares.
5. Invocá a risk-auditor para revisar riesgos.
6. Consolidá un ranking final.

Crear entregables en:

- `docs/01-producto/product-sprint.md`
- `docs/10-decisiones/decision-product-sprint.md`