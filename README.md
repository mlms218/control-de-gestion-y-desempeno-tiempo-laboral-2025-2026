# Control de Gestión y Desempeño 2025-2026

### ¿En qué se invirtió el tiempo laboral durante 21 meses? Dashboard en Power BI con datos simulados

> **TL;DR (EN):** Power BI dashboard that compares worked time against available working time (7-hour day) over 21 months, broken down by competency, process, product and month. Built on simulated data inspired by a Colombian public-sector case. Includes the data model, DAX measures, Power Query steps, executive findings and recommendations.

![Dashboard completo](images/01_dashboard_completo.png)

**Explora el proyecto:** [Demo interactiva](https://mlms218.github.io/control-de-gestion-y-desempeno-tiempo-laboral-2025-2026/demo/) · [Dashboard en PDF](dashboard/Portafolio_Gestion.pdf) · [Archivo .pbix](dashboard/Portafolio_Gestion.pbix) · [Medidas DAX](dax/medidas.md) · [Consultas Power Query](power-query/consultas.md)

> **Aviso sobre los datos:** todos los datos de este proyecto son **simulados**. Parten de un caso real de una entidad pública colombiana, pero los nombres de procesos, actividades y productos son genéricos, y los tiempos fueron alterados conservando la lógica de la jornada laboral de 7 horas. Ninguna cifra corresponde a una persona o entidad reales.

---

## Tabla de contenidos

1. [Resumen y problema de negocio](#1-resumen-y-problema-de-negocio)
2. [Dataset](#2-dataset)
3. [Metodología y flujo de trabajo](#3-metodología-y-flujo-de-trabajo)
4. [Resumen ejecutivo](#4-resumen-ejecutivo)
5. [Recomendaciones](#5-recomendaciones)
6. [Limitaciones y próximos pasos](#6-limitaciones-y-próximos-pasos)
7. [Tecnologías utilizadas](#7-tecnologías-utilizadas)
8. [Estructura del repositorio](#8-estructura-del-repositorio)
9. [Cómo explorar el dashboard](#9-cómo-explorar-el-dashboard)

---

## 1. Resumen y problema de negocio

Imagina que trabajas como analista en una entidad pública. La dirección pide un **informe de gestión de 21 meses** (enero de 2025 a septiembre de 2026) con las actividades realizadas, consolidadas por actividad y por mes, y necesita responder preguntas como estas:

- ¿Cuántos días y horas hábiles estuvieron realmente disponibles, una vez descontadas vacaciones, permisos y beneficios?
- ¿Cuánto tiempo se trabajó, y cuánto de ese tiempo superó la jornada de 7 horas (420 minutos)?
- ¿En qué competencias, procesos y productos se concentró el tiempo?
- ¿Cómo evolucionó la carga mes a mes y entre 2025 y 2026?
- ¿Cómo presentar todo en días, horas y minutos para lectores distintos?

Los registros de actividades estaban en una hoja de Excel, sin forma de ver de un vistazo el tiempo disponible frente al tiempo invertido. Este proyecto construye un **dashboard interactivo** que lo resuelve, con un modelo de datos propio, medidas DAX y un diseño pensado para una lectura ejecutiva.

---

## 2. Dataset

Los datos están en la carpeta [`datos/`](datos/) y son simulados (ver el aviso al inicio).

| Archivo | Contenido | Filas |
|---|---|---|
| `registros_simulados.xlsx` | Una fila por actividad registrada | 1.201 |
| `no_laborados_simulados.xlsx` | Días con vacaciones, permisos o beneficios | 49 |
| `Dias_Habiles_Colombia_2025.xlsx` y `..._2026.xlsx` | Calendario con festivos y días hábiles | 365 y 365 (se recorta al 30/09/2026) |

**Periodo:** 01/01/2025 a 30/09/2026 · **Días con registros:** 362 · **Días hábiles del periodo:** 427

### Diccionario de datos

**`Registros`**

| Columna | Descripción |
|---|---|
| `TIPO OBJETIVO` | Tipo de competencia: `MISIONAL` o `CONDUCTUAL` |
| `OBJETIVO` | Competencia (7 valores: M1 a M3 misionales, C1 a C4 conductuales) |
| `PROCESO` | Proceso al que pertenece la actividad |
| `ACTIVIDAD` | Actividad realizada (21 registros sin actividad) |
| `FECHA DE EJECUCION` | Fecha del registro (en el modelo: `FECHA`) |
| `TIEMPO REAL (MIN)` | Minutos dedicados (en el modelo: `MINUTOS`) |
| `PRODUCTO` | Producto o resultado generado |
| `DETALLE` | Texto libre; en esta versión simulada es siempre `NO APLICA` |

**`NoLaborados`**

| Columna | Descripción |
|---|---|
| `FECHA` | Día no laborado |
| `MINUTOS HÁBILES` | Minutos no laborados ese día (en el modelo: `MINNOLABORADOS`) |
| `MOTIVO` | `VACACIONES`, `PERMISO` o `COMPENSATORIO` (este último agrupa días cívicos y beneficios institucionales) |

**`Calendario`**

| Columna | Descripción |
|---|---|
| `Fecha` | Día calendario |
| `Día de la Semana`, `Mes`, `Tipo de Día` | Atributos del día |
| `Festivo / Observación` | Nombre del festivo, si aplica |
| `Es Día Hábil?` | `Sí` o `No` (lunes a viernes sin festivos) |

### Modelo de datos

`Calendario` es la tabla central: se relaciona con `Registros` y con `NoLaborados` por la fecha (uno a varios). La tabla `Unidad` alimenta el selector de unidad y no tiene relaciones, y la tabla `Medidas` contiene las medidas DAX.

![Modelo de datos](images/02_modelo_relaciones.png)

---

## 3. Metodología y flujo de trabajo

```
Definir requerimientos y reglas de negocio
        ↓
Preparar los datos en Power Query
        ↓
Validar la calidad de los datos
        ↓
Modelar (Calendario como tabla central)
        ↓
Crear las medidas en DAX
        ↓
Diseñar y hacer interactivo el dashboard
        ↓
Validar las cifras y documentar
```

### 3.1 Reglas de negocio

- Una jornada laboral tiene **7 horas = 420 minutos**.
- **Tiempo trabajable** = días hábiles × 420 − minutos no laborados.
- **Cumplimiento** = tiempo trabajado ÷ tiempo trabajable. Un valor sobre 100 % significa tiempo adicional.
- **Tiempo adicional** = tiempo trabajado − tiempo trabajable.

### 3.2 Preparación de los datos (Power Query)

Se promovieron encabezados, se definieron los tipos de dato, se recortaron espacios en los textos, se renombraron columnas y se agregó una columna `Fila Excel` para poder rastrear cada registro hasta el archivo de origen. El calendario se une de 2025 y 2026 y se recorta al 30/09/2026. El código completo está en [`power-query/consultas.md`](power-query/consultas.md).

![Power Query: consulta Registros](images/03_power_query_registros.png)

### 3.3 Calidad de los datos

Se revisó la calidad de cada columna con la herramienta **Calidad de columna** de Power Query. Todas las columnas están completas, salvo `ACTIVIDAD`, con 21 registros vacíos (cerca de 2 %), que se muestran como una categoría aparte en el análisis.

![Calidad de columnas](images/04_calidad_columnas.png)

### 3.4 Medidas en DAX

Todas las medidas están documentadas en [`dax/medidas.md`](dax/medidas.md). Estas son las más importantes.

Tiempo trabajable:

```dax
Min Trabajables = [Dias Habiles] * [Min por Dia] - [Min No Laborados]
```

Tiempo trabajado total, que ignora los filtros de competencia, proceso, actividad, producto y detalle, pero respeta los de año y mes:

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

Indicador que cambia de significado según el filtro (cumplimiento sin filtros, participación si se filtra por competencia):

```dax
% Dinámico =
IF(
    ISFILTERED(Registros[TIPO OBJETIVO]) || ISFILTERED(Registros[OBJETIVO]),
    [% Participacion],
    [% Cumplimiento]
)
```

Selector de unidad (días, horas o minutos) para los gráficos:

```dax
Divisor Unidad =
SWITCH(
    SELECTEDVALUE(Unidad[Unidad], "Horas"),
    "Dias", [Min por Dia],
    "Minutos", 1,
    60
)
```

### 3.5 Diseño e interactividad

- **Paleta "Ejecutivo Editorial":** Gris Grafito, Ocre, Terracota, Verde Oliva y Azul Pizarra sobre fondo Gris Perlado, aplicada con un [tema personalizado](dashboard/tema_ejecutivo_editorial.json).
- **Filtros:** año, mes (selección múltiple), tipo de competencia, competencia y unidad (días, horas o minutos), más un botón para limpiar todos los filtros.
- **Interacciones:** el comparativo 2025 vs. 2026 ignora los filtros de año y mes a propósito, para mostrar siempre ambos años.
- **Tarjetas inteligentes:** el título y el subtítulo del indicador de cumplimiento cambian cuando se filtra por competencia.

![Dashboard filtrado por 2026 y competencias misionales](images/05_filtro_2026_misional.png)

> **Nota para leer esta captura:** con el filtro *Misional* activo, la tarjeta de tiempo trabajado muestra solo el tiempo misional (1.197 h), pero **el tiempo adicional (321 h) siempre se calcula sobre el tiempo trabajado total** (misional + conductual) frente al tiempo trabajable. Por eso 1.197 h − 1.135 h no da 321 h: el tiempo adicional ignora el filtro de tipo de competencia a propósito, ya que la jornada se cumple con todas las actividades y no solo con las misionales. Es la misma lógica de la medida `Min Trabajados Total` (ver `dax/medidas.md`).

### 3.6 Validación

Las cifras del modelo (427 días hábiles, 161.190 min trabajables y 192.945 min trabajados) se contrastaron con un cálculo independiente fuera de Power BI, y las medidas se comprobaron con y sin filtros.

---

## 4. Resumen ejecutivo

- Entre enero de 2025 y septiembre de 2026 hubo **427 días hábiles**. Tras descontar **303 horas** de vacaciones, permisos y beneficios, el tiempo trabajable fue de **2.687 horas** (161.190 min).
- Se registraron **1.201 actividades**, con **3.216 horas** trabajadas (192.945 min): un **120 % de cumplimiento**, equivalente a **529 horas adicionales** (+19,7 %, unos 76 días de 7 horas).
- La carga subió entre años: **113,5 % en 2025 y 128,2 % en 2026**.
- El **77 %** del tiempo se invirtió en competencias misionales y el **23 %** en conductuales. La competencia **M1 TRAMITES** concentra por sí sola el **52 %** (1.674 horas).
- Tres procesos concentran el **34 %** del tiempo: **CONSULTAS** (413 h), **REEVALUACION DE PERMISO** (375 h) y **MODIFICACION LICENCIA** (318 h). REEVALUACION DE PERMISO tiene el pico más alto del mapa de calor, con 122 horas en abril de 2026.
- Los productos más frecuentes son **REUNION** (220 registros), **PROYECCION COMUNICACION** (214) y **ACTO DE DECISION** (179).
- **266 de los 362 días** con registros (73,5 %) superaron la jornada de 420 minutos.
- Los meses con mayor cumplimiento son **septiembre de 2026 (147,9 %)**, **abril de 2026 (144,6 %)** y **junio de 2025 (136,9 %)**. El único mes bajo 100 % es **abril de 2025 (90,1 %)**.
- Estos picos y valles se leen mejor en contexto: los meses con semanas de descanso (por ejemplo, Semana Santa o fin de año) muestran un cumplimiento bajo, y los meses previos suben porque ahí se reponen las horas. Ver [Limitaciones](#6-limitaciones-y-próximos-pasos).

![Árbol de competencias y mapa de calor](images/06_arbol_y_mapa_calor.png)

![Comparativo anual y top 10 de procesos](images/07_comparativo_y_top10.png)

---

## 5. Recomendaciones

Son ilustrativas, a partir de los datos simulados.

1. **Registrar los ciclos de compensación** (semanas de descanso y periodo previo de reposición de horas) y medir un **saldo acumulado de horas**, en lugar de leer el cumplimiento mes a mes.
2. **Definir una alerta de carga sostenida** sobre el cumplimiento neto (por ejemplo, por encima del 115 %), dado que 2026 va unos 15 puntos sobre 2025.
3. **Estandarizar plantillas y flujos** en los tres procesos que concentran el 34 % del tiempo (consultas, reevaluación de permisos y modificación de licencias).
4. **Contrastar el tiempo invertido con los objetivos concertados** al cierre de cada trimestre, para ajustar la distribución antes de que termine el año.
5. **Revisar si el 23 % de tiempo en competencias conductuales** (formación incluida, con 4,5 %) es el adecuado.

---

## 6. Limitaciones y próximos pasos

### Limitaciones

- Los datos son **simulados**: sirven para demostrar el método, no para sacar conclusiones sobre una entidad real.
- El tiempo es **autorreportado**: no hay una fuente independiente que lo confirme.
- No hay métricas de **calidad, volumen de resultados ni satisfacción**: el análisis mide tiempo invertido, no resultados.
- **21 registros no tienen actividad** (cerca de 2 %) y algunas filas agrupan varios días en un solo registro.
- **Las semanas de descanso y los periodos previos de reposición de horas no están identificados en el modelo.** Por eso el cumplimiento mensual mezcla dos efectos: sube en los meses de reposición y baja en el mes del descanso. Además, el corte del periodo (30/09/2026) puede dejar un ciclo de reposición abierto, lo que sobrestimaría el último mes.
- El análisis cubre a **una sola persona**.

### Próximos pasos

1. **Tabla de ciclos de compensación:** inicio y fin del descanso, inicio y fin de la reposición, y horas repuestas. Con ella se calcularía un **saldo acumulado de horas** y un **cumplimiento neto de compensaciones**.
2. **Cruce con los objetivos concertados:** cada año se concerta con la jefatura el reparto del 100 % entre las tres competencias misionales (las conductuales no tienen porcentaje; solo se reporta el tiempo). Una tabla de concertación permitiría comparar el porcentaje del tiempo misional invertido con el porcentaje concertado, y mostrar la desviación en puntos porcentuales.
   Con los datos simulados, el reparto dentro del tiempo misional pasa de 62,7 % / 25,0 % / 12,3 % en 2025 (M1 / M2 / M3) a 73,0 % / 13,8 % / 13,3 % en 2026: un cambio que valdría la pena contrastar con lo concertado.
3. **Separar los beneficios** (días cívicos, cumpleaños, día de la familia) **de los permisos**, para no mezclarlos con las compensaciones de horas.
4. **Publicar el informe en el servicio de Power BI**, con actualización automática de datos.

---

## 7. Tecnologías utilizadas

- **Power BI Desktop:** modelado, medidas DAX y visualización
- **Power Query (lenguaje M):** extracción y limpieza de datos
- **Excel:** fuente de datos
- **HTML, JavaScript y Chart.js:** demo interactiva publicada con **GitHub Pages**
- **Python:** generación de los datos simulados

---

## 8. Estructura del repositorio

```
control-de-gestion-y-desempeno-tiempo-laboral-2025-2026/
│
├── README.md
│
├── dashboard/
│   ├── Portafolio_Gestion.pbix
│   ├── Portafolio_Gestion.pdf
│   └── tema_ejecutivo_editorial.json
│
├── datos/
│   ├── registros_simulados.xlsx
│   ├── no_laborados_simulados.xlsx
│   ├── Dias_Habiles_Colombia_2025.xlsx
│   └── Dias_Habiles_Colombia_2026.xlsx
│
├── dax/
│   └── medidas.md
│
├── power-query/
│   └── consultas.md
│
├── demo/
│   └── index.html
│
└── images/
```

---

## 9. Cómo explorar el dashboard

- **Sin instalar nada:** abre la [demo interactiva](https://mlms218.github.io/control-de-gestion-y-desempeno-tiempo-laboral-2025-2026/demo/) y filtra desde el navegador.
- **Versión completa:** descarga el archivo [`.pbix`](dashboard/Portafolio_Gestion.pbix) y ábrelo con **Power BI Desktop** (gratuito, solo Windows). Si Power BI te pide la ruta de los archivos, apúntala a la carpeta [`datos/`](datos/): en **Transformar datos**, entra al paso **Origen** de cada consulta.
- **Para limpiar los filtros** en Power BI Desktop, usa **Ctrl + clic** sobre el botón "Limpiar filtros".

---

*Proyecto de portafolio de [@mlms218](https://github.com/mlms218). Los datos son simulados.*
