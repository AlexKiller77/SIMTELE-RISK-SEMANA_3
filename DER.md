# Modelo relacional — Semana 3

```mermaid
erDiagram
 caso_estudio ||--o{ escenario : define
 escenario ||--o{ simulacion : configura
 simulacion ||--o{ ejecucion_metodo : contiene
 ejecucion_metodo ||--o{ iteracion_resultado : registra
 ejecucion_metodo ||--o| resultado_resumen : resume
```

Las claves primarias y foráneas se encuentran en schema.sql. Los gráficos y las iteraciones originales se conservan en metrica_error_json, además de las filas normalizadas de iteraciones. Los registros anteriores pueden no contener gráficos originales; en ese caso se regeneran y la verificación puede detectar diferencias por cambio de versión.
