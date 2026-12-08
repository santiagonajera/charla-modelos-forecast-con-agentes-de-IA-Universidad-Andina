# Modelos de Forecasting con Agentes de IA

**Master Class · Especialización en Planificación de Operaciones y Gestión de Inventarios**
Universidad Andina Simón Bolívar, Sede Ecuador (UASB)
Expositor: Santiago Nájera Acuña, PhD

## De qué trata la charla

*Del pronóstico estático a la planificación autónoma de inventarios.*

La charla muestra cómo los agentes de IA cambian la forma de pronosticar la demanda y de gestionar inventarios:

1. **Por qué fallan los modelos tradicionales.** Se apoyan solo en series históricas, reaccionan tarde ante el clima o las disrupciones externas y exigen mucha limpieza manual en hojas de cálculo. El resultado: quiebres de stock y sobrestock inmovilizado.
2. **Más allá de un chatbot: agentes autónomos.** La IA generativa básica solo responde cuando se le pregunta; un agente de IA en operaciones cruza las ventas internas con variables externas en tiempo real y sigue un ciclo *observa → razona → ajusta el pronóstico → alerta*.
3. **Caso práctico.** SKU *Bebida isotónica 500 ml*: demanda promedio de 1.000 uds/semana, lead time de 2 semanas y stock de seguridad de 400 uds. En la semana 3 llega una señal externa (ola de calor de +28 °C y un torneo deportivo local) y se compara la respuesta del modelo tradicional con la del agente de IA.
4. **Conclusión.** El futuro no es "IA vs. humano" sino "humano + agente", sostenido en tres pilares: calidad del dato, criterio de negocio para auditar cada ajuste y una estrategia S&OP que traduzca el pronóstico en decisiones financieras.

## Contenido del repositorio

`Base_Ventas_850_SKUs_Diaria_Semanal_Mensual.xlsx`: base de datos de práctica (empresa ficticia de consumo masivo) con 850 SKUs.

| Hoja | Contenido | Registros |
|---|---|---|
| `Resumen_Ejecutivo` | Panel de KPIs y resumen por categoría (con fórmulas) | — |
| `Maestro_SKUs` | Categoría, subcategoría, ABC, CEDIS, proveedor, lead time, costo, precio, stock actual y de seguridad | 850 |
| `Venta_Diaria` | Venta diaria con día de la semana y marca de promoción (02-oct-2026 a 30-nov-2026, 60 días) | 51.000 |
| `Venta_Semanal` | Venta vs. pronóstico y desviación (semanas 2026-W33 a 2026-W48) | 13.600 |
| `Venta_Mensual` | Venta vs. presupuesto, cumplimiento, ingresos y margen (dic-2025 a nov-2026) | 10.200 |

Categorías: Bebidas, Lácteos, Snacks, Abarrotes, Cuidado Personal, Limpieza, Congelados y Panadería.

## Usos sugeridos en clase

- Comparar el pronóstico estático con el ajustado por señales externas (promociones, clima, eventos).
- Medir el error de pronóstico (MAPE, sesgo) por categoría y clasificación ABC.
- Recalcular el stock de seguridad y el punto de reorden con el lead time de cada SKU.
- Usar la base como insumo para un agente de IA que detecte desviaciones y genere alertas.

> Datos sintéticos con fines exclusivamente académicos.
