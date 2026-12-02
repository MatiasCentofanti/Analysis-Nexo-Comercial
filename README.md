# Dashboard de KPIs comerciales — Nexo Comercial S.A.

Análisis comercial de una distribuidora B2B ficticia con dos años de ventas (2023–2024), de punta a punta: datos generados con Python, modelo estrella en MySQL, consultas analíticas en SQL y dashboard en Power BI con seguridad por zona, publicado en Power BI Service.

![Dashboard Nexo Comercial](powerbi/dashboard.png)

## Qué responde

| Pregunta de negocio | Cómo |
|---|---|
| ¿Cómo evolucionan las ventas mes a mes y contra el año anterior? | Variación MoM y YoY con CTE y `LAG` |
| ¿Qué agentes cumplen su target, en total y por zona? | Ranking con `RANK` y `PARTITION BY` |
| ¿Qué productos lideran cada categoría? | Top 3 por categoría y participación en el total |
| ¿Qué clientes valen más y cuáles se están enfriando? | Segmentación RFM con `NTILE` |
| ¿Cómo va 2024 contra 2023 a la misma fecha? | Acumulado YTD con `SUM OVER` |
| ¿Cuántos clientes siguen comprando después de su primera compra? | Cohortes de retención a 12 meses |

## Qué construí

- **Datos:** 15.000 ventas, 500 clientes, 30 productos y 15 agentes, generados con Python y cargados en MySQL 8.0.
- **Modelo:** esquema estrella con una tabla de hechos (FactVentas) y cuatro dimensiones (calendario, cliente, producto y agente).
- **Dashboard:** 23 medidas DAX organizadas por tema y 5 páginas: Resumen Ejecutivo, Performance de Agentes, Productos, Clientes y Tendencias.
- **Seguridad y publicación:** Row Level Security por zona, para que cada responsable vea solo sus datos, y publicación en Power BI Service.

## Esquema estrella

```
                    ┌──────────────────┐
                    │  DimCalendario   │
                    └────────┬─────────┘
 ┌──────────────┐   ┌────────┴────────┐   ┌──────────────┐
 │  DimCliente  ├───┤   FactVentas    ├───┤ DimProducto  │
 └──────────────┘   └────────┬────────┘   └──────────────┘
                    ┌────────┴────────┐
                    │    DimAgente    │
                    └─────────────────┘
```

## Stack y contenido

`Python` · `Pandas` · `MySQL` · `SQL` · `Power BI` · `DAX` · `Power BI Service`

- `generar_datos.py`: genera los datos y los carga en MySQL
- `sql/`: modelo estrella y las 6 consultas analíticas
- `powerbi/`: dashboard (.pbix)
- `guia_powerbi.md`: las 23 medidas DAX, el diseño de cada página, RLS y publicación

Los datos son ficticios y fueron generados con fines de práctica.
