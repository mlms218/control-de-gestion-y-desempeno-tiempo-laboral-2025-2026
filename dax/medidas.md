# Medidas DAX

Todas las medidas viven en la tabla `Medidas` del modelo. Las expresiones son las que usa el dashboard (exportadas con `EVALUATE INFO.MEASURES()`).

**Regla de negocio base:** un día laboral tiene 7 horas = 420 minutos.

```
Tiempo trabajable = días hábiles × 420 − minutos no laborados
Cumplimiento      = tiempo trabajado ÷ tiempo trabajable
Tiempo adicional  = tiempo trabajado total − tiempo trabajable
```

## 1. Parámetro y medidas base

| Medida | Formato | Qué calcula |
|---|---|---|
| `Min por Dia` | `#,0` | Minutos de una jornada (420). Se define una sola vez para no repetir el número. |
| `Min Trabajados` | `#,0` | Suma de los minutos registrados. |
| `Dias Habiles` | `#,0` | Días hábiles del calendario (lunes a viernes sin festivos). |
| `Min No Laborados` | `#,0` | Minutos de vacaciones, permisos y beneficios. |
| `Min Trabajables` | `#,0` | Capacidad real del periodo. |

```dax
Min por Dia = 420
```

```dax
Min Trabajados = SUM(Registros[MINUTOS])
```

```dax
Dias Habiles = CALCULATE(COUNTROWS(Calendario), Calendario[Es habil] = "Sí")
```

```dax
Min No Laborados = SUM(NoLaborados[MINNOLABORADOS])
```

```dax
Min Trabajables = [Dias Habiles] * [Min por Dia] - [Min No Laborados]
```

## 2. Cumplimiento, tiempo adicional y participación

```dax
% Cumplimiento = DIVIDE([Min Trabajados], [Min Trabajables])
```

`Min Trabajados Total` ignora los filtros de competencia, proceso, actividad, producto y detalle, pero **respeta los filtros de año y mes** (usa `REMOVEFILTERS` solo sobre esas columnas). Así, el tiempo adicional y la participación siguen siendo correctos cuando el usuario filtra por competencia.

```dax
Min Trabajados Total =
CALCULATE(
    [Min Trabajados],
    REMOVEFILTERS(Registros[TIPO OBJETIVO]),
    REMOVEFILTERS(Registros[OBJETIVO]),
    REMOVEFILTERS(Registros[PROCESO]),
    REMOVEFILTERS(Registros[ACTIVIDAD]),
    REMOVEFILTERS(Registros[PRODUCTO]),
    REMOVEFILTERS(Registros[DETALLE])
)
```

```dax
Min Adicionales = [Min Trabajados Total] - [Min Trabajables]
```

```dax
% Participacion = DIVIDE([Min Trabajados], [Min Trabajados Total])
```

`% Dinámico` cambia de significado según el contexto: sin filtros muestra el cumplimiento, y si el usuario filtra por competencia muestra la participación sobre el total trabajado.

```dax
% Dinámico =
IF(
    ISFILTERED(Registros[TIPO OBJETIVO]) || ISFILTERED(Registros[OBJETIVO]),
    [% Participacion],
    [% Cumplimiento]
)
```

Formato de `% Cumplimiento`, `% Participacion` y `% Dinámico`: `0.0 %`.

## 3. Conversión a días y horas

Cada medida base se presenta también en días (dividiendo entre `Min por Dia`) y en horas (dividiendo entre 60).

| Medida | Fórmula | Formato |
|---|---|---|
| `Dias Trabajados` | `DIVIDE([Min Trabajados], [Min por Dia])` | `0.0` |
| `Horas Trabajadas` | `DIVIDE([Min Trabajados], 60)` | `#,0` |
| `Dias Trabajables` | `DIVIDE([Min Trabajables], [Min por Dia])` | `0.0` |
| `Horas Trabajables` | `DIVIDE([Min Trabajables], 60)` | `#,0` |
| `Dias No Laborados` | `DIVIDE([Min No Laborados], [Min por Dia])` | `0.0` |
| `Horas No Laboradas` | `DIVIDE([Min No Laborados], 60)` | `#,0` |
| `Dias Adicionales` | `DIVIDE([Min Adicionales], [Min por Dia])` | `0.0` |
| `Horas Adicionales` | `DIVIDE([Min Adicionales], 60)` | `#,0` |

## 4. Selector de unidad (Días, Horas, Minutos)

La tabla `Unidad` (sin relaciones con el resto) alimenta un segmentador. Una medida elige el divisor según la opción activa, y los gráficos usan `Trabajado U` y `Trabajable U`.

```dax
Divisor Unidad =
SWITCH(
    SELECTEDVALUE(Unidad[Unidad], "Horas"),
    "Dias", [Min por Dia],
    "Minutos", 1,
    60
)
```

```dax
Trabajado U = DIVIDE([Min Trabajados], [Divisor Unidad])
```

```dax
Trabajable U = DIVIDE([Min Trabajables], [Divisor Unidad])
```

## 5. Conteos

```dax
Actividades Registradas = COUNTROWS(Registros)
```

```dax
Dias con Registros = DISTINCTCOUNT(Registros[FECHA])
```

## 6. Textos dinámicos (títulos y subtítulos de tarjetas)

Estas medidas se conectan al título y al subtítulo de las tarjetas mediante el formato condicional (valor de campo).

```dax
Texto Adicional =
VAR p = DIVIDE([Min Adicionales], [Min Trabajables])
RETURN
    IF(p >= 0, "+", "") & FORMAT(p, "0%") & " frente a lo trabajable · total del periodo"
```

```dax
Título % =
IF(
    ISFILTERED(Registros[TIPO OBJETIVO]) || ISFILTERED(Registros[OBJETIVO]),
    "Participación sobre lo trabajado",
    "% de cumplimiento"
)
```

```dax
Subtítulo % =
IF(
    ISFILTERED(Registros[TIPO OBJETIVO]) || ISFILTERED(Registros[OBJETIVO]),
    "Del total trabajado en el periodo",
    "Trabajado ÷ trabajable (>100 % = tiempo adicional)"
)
```

## Cifras de control (sin filtros)

Sirven para comprobar que el modelo está bien cargado.

| Medida | Valor esperado |
|---|---|
| `Dias Habiles` | 427 |
| `Min No Laborados` | 18.150 |
| `Min Trabajables` | 161.190 |
| `Min Trabajados` | 192.945 |
| `Min Adicionales` | 31.755 |
| `% Cumplimiento` | 119,7 % |
| `Actividades Registradas` | 1.201 |
