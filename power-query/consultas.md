# Consultas de Power Query

El modelo se alimenta de cuatro archivos de Excel (carpeta `datos/`) y dos tablas auxiliares. En todas las consultas, la ruta se muestra como `RUTA\`. Para ejecutarlo en tu equipo, abre **Transformar datos**, entra al paso **Origen** de cada consulta y apúntalo a la carpeta donde guardaste los archivos.

> **Nombres de hoja que espera cada consulta**
> - `registros_simulados.xlsx`: hoja `DATASET`
> - `no_laborados_simulados.xlsx`: hoja `Hoja1`
> - `Dias_Habiles_Colombia_2025.xlsx`: hoja `Detalle Diario 2025`
> - `Dias_Habiles_Colombia_2026.xlsx`: hoja `Detalle Diario 2026`
>
> Si renombras los archivos, actualiza también el nombre dentro de `File.Contents(...)`.

## `Registros`

Tabla de hechos con una fila por actividad registrada (1.201 filas).

Pasos principales: promover encabezados, definir tipos de dato, recortar espacios en los textos, renombrar `FECHA DE EJECUCION` a `FECHA` y `TIEMPO REAL (MIN)` a `MINUTOS`, y agregar `Fila Excel` (índice desde 2, para coincidir con la fila del archivo original, ya que la fila 1 son los encabezados).

```m
let
  Origen = Excel.Workbook(File.Contents("RUTA\registros_simulados.xlsx"), null, true),
  #"Navegación 1" = Origen{[Item = "DATASET", Kind = "Sheet"]}[Data],
  #"Encabezados promovidos" = Table.PromoteHeaders(#"Navegación 1", [PromoteAllScalars = true]),
  #"Tipo de columna cambiado" = Table.TransformColumnTypes(#"Encabezados promovidos", {{"TIPO OBJETIVO", type text}, {"OBJETIVO", type text}, {"PROCESO", type text}, {"ACTIVIDAD", type text}, {"FECHA DE EJECUCION", type date}, {"TIEMPO REAL (MIN)", Int64.Type}, {"PRODUCTO", type text}, {"DETALLE", type text}}, "es"),
  #"Texto recortado" = Table.TransformColumns(#"Tipo de columna cambiado", {{"TIPO OBJETIVO", each Text.Trim(_), type nullable text}, {"OBJETIVO", each Text.Trim(_), type nullable text}, {"PROCESO", each Text.Trim(_), type nullable text}, {"PRODUCTO", each Text.Trim(_), type nullable text}, {"DETALLE", each Text.Trim(_), type nullable text}}),
  #"Columnas con nombre cambiado" = Table.RenameColumns(#"Texto recortado", {{"FECHA DE EJECUCION", "FECHA"}, {"TIEMPO REAL (MIN)", "MINUTOS"}}),
  #"Texto recortado 1" = Table.TransformColumns(#"Columnas con nombre cambiado", {{"ACTIVIDAD", each Text.Trim(_), type nullable text}}),
  #"Índice agregado" = Table.AddIndexColumn(#"Texto recortado 1", "Índice", 2, 1, Int64.Type),
  #"Columnas con nombre cambiado 1" = Table.RenameColumns(#"Índice agregado", {{"Índice", "Fila Excel"}}),
  #"Columnas reordenadas" = Table.ReorderColumns(#"Columnas con nombre cambiado 1", {"Fila Excel", "TIPO OBJETIVO", "OBJETIVO", "PROCESO", "ACTIVIDAD", "FECHA", "MINUTOS", "PRODUCTO", "DETALLE"})
in
  #"Columnas reordenadas"
```

## `NoLaborados`

Días con vacaciones, permisos o beneficios (49 filas). Cada fecha aparece una sola vez.

```m
let
  Origen = Excel.Workbook(File.Contents("RUTA\no_laborados_simulados.xlsx"), null, true),
  #"Navegación 1" = Origen{[Item = "Hoja1", Kind = "Sheet"]}[Data],
  #"Encabezados promovidos" = Table.PromoteHeaders(#"Navegación 1", [PromoteAllScalars = true]),
  #"Tipo de columna cambiado" = Table.TransformColumnTypes(#"Encabezados promovidos", {{"FECHA", type date}, {"MINUTOS HÁBILES", Int64.Type}, {"MOTIVO", type text}}, "es"),
  #"Columnas con nombre cambiado" = Table.RenameColumns(#"Tipo de columna cambiado", {{"MINUTOS HÁBILES", "MINNOLABORADOS"}}),
  #"Texto recortado" = Table.TransformColumns(#"Columnas con nombre cambiado", {{"MOTIVO", each Text.Trim(_), type nullable text}})
in
  #"Texto recortado"
```

## `Cal2025` y `Cal2026`

Calendarios de días hábiles de Colombia, con los festivos marcados. En el modelo estas dos consultas **no se cargan** (se desmarca *Habilitar carga*) y solo alimentan a `Calendario`.

```m
let
  Origen = Excel.Workbook(File.Contents("RUTA\Dias_Habiles_Colombia_2025.xlsx"), null, true),
  #"Navegación 1" = Origen{[Item = "Detalle Diario 2025", Kind = "Sheet"]}[Data],
  #"Encabezados promovidos" = Table.PromoteHeaders(#"Navegación 1", [PromoteAllScalars = true]),
  #"Tipo de columna cambiado" = Table.TransformColumnTypes(#"Encabezados promovidos", {{"Fecha", type date}, {"Día de la Semana", type text}, {"Mes", type text}, {"Tipo de Día", type text}, {"Festivo / Observación", type text}, {"Es Día Hábil?", type text}}, "es")
in
  #"Tipo de columna cambiado"
```

```m
let
  Origen = Excel.Workbook(File.Contents("RUTA\Dias_Habiles_Colombia_2026.xlsx"), null, true),
  #"Navegación 1" = Origen{[Item = "Detalle Diario 2026", Kind = "Sheet"]}[Data],
  #"Encabezados promovidos" = Table.PromoteHeaders(#"Navegación 1", [PromoteAllScalars = true]),
  #"Tipo de columna cambiado" = Table.TransformColumnTypes(#"Encabezados promovidos", {{"Fecha", type date}, {"Día de la Semana", type text}, {"Mes", type text}, {"Tipo de Día", type text}, {"Festivo / Observación", type text}, {"Es Día Hábil?", type text}}, "es")
in
  #"Tipo de columna cambiado"
```

## `Calendario`

Une los dos años, lo recorta hasta el 30/09/2026 (último día de datos, 638 filas) y agrega las columnas de apoyo `Inicio de mes`, `Mes Num` y `Año`.

```m
let
  Origen = Table.Combine({Cal2025, Cal2026}),
  #"Filas filtradas" = Table.SelectRows(Origen, each [Fecha] <= #date(2026, 9, 30)),
  #"Columnas con nombre cambiado" = Table.RenameColumns(#"Filas filtradas", {{"Es Día Hábil?", "Es habil"}, {"Festivo / Observación", "Festivo / Observacion"}, {"Tipo de Día", "Tipo de Dia"}, {"Día de la Semana", "Dia de la Semana"}}),
  #"Inicio del mes insertado" = Table.AddColumn(#"Columnas con nombre cambiado", "Inicio del mes", each Date.StartOfMonth([Fecha]), type nullable date),
  #"Mes insertado" = Table.AddColumn(#"Inicio del mes insertado", "Mes (2)", each Date.Month([Fecha]), type nullable number),
  #"Año insertado" = Table.AddColumn(#"Mes insertado", "Año", each Date.Year([Fecha]), type nullable number),
  #"Columnas con nombre cambiado 1" = Table.RenameColumns(#"Año insertado", {{"Inicio del mes", "Inicio de mes"}, {"Mes (2)", "Mes Num"}})
in
  #"Columnas con nombre cambiado 1"
```

## Tablas sin origen en archivos

- **`Unidad`:** tabla creada con *Introducir datos*, con una columna `Unidad` y tres filas: `Dias`, `Horas` y `Minutos`. No tiene relaciones con otras tablas; solo alimenta el selector de unidad.
- **`Medidas`:** tabla vacía que contiene todas las medidas DAX (ver `dax/medidas.md`).

## Relaciones del modelo

| Desde | Hacia | Cardinalidad | Filtro cruzado |
|---|---|---|---|
| `Calendario[Fecha]` | `Registros[FECHA]` | uno a varios | único |
| `Calendario[Fecha]` | `NoLaborados[FECHA]` | uno a varios | único |

`Calendario` está marcado como tabla de fechas, y la columna `Mes` se ordena por `Mes Num`.
