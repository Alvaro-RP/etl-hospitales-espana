
# Proyecto ETL: Hospitales de España (2020-2024)

**Participantes:**
- Álvaro Rodríguez Prada
- Isaac Parro Capdevilla

**Asignatura:** Extracción, Transformación y Carga (ETL)

**Universidad:** CUNEF Universidad

**Curso académico:** 2026-2027

---

## 1. Descripción del proyecto

Proyecto de ingesta, transformación y calidad de datos orientado al análisis de la capacidad hospitalaria y la demanda asistencial en España durante el periodo 2020-2024.

El proyecto se desarrolla en Databricks Free Edition mediante Python, PySpark, SQL y Delta Lake, siguiendo una arquitectura medallón.

## 2. Preguntas de análisis

- ¿Cómo ha evolucionado la capacidad hospitalaria en España entre 2020 y 2024?
- ¿Qué diferencias existen en la disponibilidad de camas hospitalarias entre comunidades autónomas?
- ¿Cuántas camas hospitalarias existen por cada 1.000 habitantes en cada comunidad autónoma?
- ¿Cómo ha evolucionado la demanda asistencial hospitalaria durante el periodo estudiado?
- ¿Qué relación existe entre la capacidad hospitalaria y la demanda asistencial de cada comunidad autónoma?

Las fuentes comparten una dimensión temporal y territorial que permitirá relacionar los datos por año y comunidad autónoma, previa normalización de las claves.

## 3. Fuentes de datos

| Fuente | Organismo | Formato |
|---|---|---|
| Catálogo Nacional de Hospitales | Ministerio de Sanidad | Excel (.xlsx) |
| Encuesta de Morbilidad Hospitalaria | Instituto Nacional de Estadística (INE) | JSON mediante API REST |
| Datos de población | Instituto Nacional de Estadística (INE) | CSV |

### Catálogo Nacional de Hospitales

Información sobre los centros hospitalarios españoles, su localización, capacidad y características.

Se utilizan las ediciones de 2021 a 2025, correspondientes al periodo de referencia 2020-2024.

- Ministerio de Sanidad: https://www.sanidad.gob.es/
- Catálogo Nacional de Hospitales: https://www.sanidad.gob.es/estadEstudios/estadisticas/sisInfSanSNS/ofertaRecursos/hospitales/home.htm

### Encuesta de Morbilidad Hospitalaria

Información estadística sobre la actividad hospitalaria, obtenida mediante la API REST del INE.

- INE: https://www.ine.es/
- API REST: https://servicios.ine.es/wstempus/js/es/DATOS_TABLA/

Identificadores de las tablas utilizadas:

| Año | Identificador INE |
|---|---:|
| 2020 | 56138 |
| 2021 | 61986 |
| 2022 | 73232 |
| 2023 | 74901 |
| 2024 | 79516 |

### Datos de población

Información demográfica utilizada para relacionar la capacidad hospitalaria con la población de cada territorio.

- INE: https://www.ine.es/

### Licencias y condiciones de reutilización

Los datos proceden de organismos públicos oficiales españoles. Se mantiene la identificación de los organismos y las fuentes originales.

Fuentes: 
- **Catálogo Nacional de Hospitales — Ministerio de Sanidad:**
  - [Catálogos históricos](https://www.sanidad.gob.es/estadEstudios/estadisticas/sisInfSanSNS/ofertaRecursos/hospitales/aniosAnteriores.htm)
  - Ediciones 2021–2025, correspondientes al periodo 2020–2024.
  - Reutilización con reconocimiento de la fuente primaria.

- **Encuesta de Morbilidad Hospitalaria — INE:**
  - [API REST 2020](https://servicios.ine.es/wstempus/js/es/DATOS_TABLA/56138?tip=AM)
  - [API REST 2021](https://servicios.ine.es/wstempus/js/es/DATOS_TABLA/61986?tip=AM)
  - [API REST 2022](https://servicios.ine.es/wstempus/js/es/DATOS_TABLA/73232?tip=AM)
  - [API REST 2023](https://servicios.ine.es/wstempus/js/es/DATOS_TABLA/74901?tip=AM)
  - [API REST 2024](https://servicios.ine.es/wstempus/js/es/DATOS_TABLA/79516?tip=AM)
  - Licencia: CC BY 4.0.

- **Estadística Continua de Población — INE:**
  - [Tabla 59238: Población residente por fecha, sexo y edad](https://www.ine.es/jaxiT3/Tabla.htm?t=59238)
  - Archivo utilizado: `poblacion_2020_2024.csv`.
  - Licencia: CC BY 4.0.

- [Condiciones de reutilización del INE](https://www.ine.es/aviso_legal/)
- [Licencia Creative Commons CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es)

## 4. Tecnologías utilizadas

- Databricks Free Edition.
- Python.
- Pandas y OpenPyXL.
- PySpark.
- SQL.
- Delta Lake.
- Unity Catalog.
- Git y GitHub.
- Requests.

## 5. Arquitectura del proyecto

El pipeline sigue una arquitectura medallón:

- **Raw:** almacenamiento de los ficheros originales.
- **Bronze:** extracción e ingesta de los datos con metadatos de trazabilidad.
- **Silver:** limpieza, transformación, tipado y validación de los datos.
- **Gold:** modelo dimensional y explotación analítica, correspondientes al Trabajo 2.

## 6. Estructura del repositorio

```text
etl-hospitales-espana/
├── .databricks/
├── notebooks/
│   ├── 00_config.ipynb
│   └── 01_extraccion_bronze.ipynb
├── .gitignore
└── README.md
```

> 🟨 **Continuar**
>
> Incorporar a la estructura los notebooks de perfilado, transformación Silver y métricas de calidad.

## 7. Almacenamiento en Databricks

```text
workspace/
└── etl_hospitales/
    ├── raw/
    │   ├── hospitales/
    │   ├── morbilidad/
    │   └── poblacion/
    ├── bronze_hospitales
    ├── bronze_morbilidad
    └── bronze_poblacion
```

Los ficheros originales se almacenan en el volumen:

`/Volumes/workspace/etl_hospitales/raw/`

Las tablas Bronze se almacenan en formato Delta.

> 🟨 **Continuar**
>
> Incorporar las tablas Silver, las tablas de cuarentena y la tabla de métricas de calidad una vez creadas.

## 8. Parámetros y orden de ejecución

### Parámetros de configuración

| Parámetro | Valor |
|---|---|
| Catálogo | workspace |
| Esquema | etl_hospitales |
| Volumen | raw |
| Periodo de estudio | 2020-2024 |
| Timeout de la API | 60 segundos |
| Parámetro de la API | tip=AM |
| MAX_RETRIES | 3 |
| Formato de almacenamiento de las tablas | Delta |
| Modo de escritura Bronze | overwrite |

### Orden de ejecución

1. Clonar el repositorio en Databricks.
2. Ejecutar el notebook `00_config.ipynb`.
3. Cargar los ficheros originales y los JSON de respaldo en sus correspondientes directorios del volumen raw.
4. Ejecutar el notebook `01_extraccion_bronze.ipynb` de principio a fin.
5. Comprobar la creación de las tres tablas Bronze.

La extracción de los ficheros Excel se realiza mediante Pandas y OpenPyXL.

La extracción de morbilidad hospitalaria incorpora peticiones a la API REST del INE, gestión de reintentos, timeout y un mecanismo de respaldo mediante ficheros JSON locales.

> 🟨 **Continuar**
>
> Completar el orden de ejecución con los notebooks de perfilado, transformación Silver y métricas de calidad, así como sus parámetros adicionales, si procede.

## 9. Extracción e ingesta Bronze

### Resultados de la ingesta

| Tabla | Número de registros |
|---|---:|
| bronze_hospitales | 4.196 |
| bronze_morbilidad | 141.750 |
| bronze_poblacion | 100 |
| **Total** | **146.046** |

Las tablas incorporan los siguientes metadatos de trazabilidad:

- `_source_file`: fichero de procedencia.
- `_ingest_ts`: fecha y hora de ingesta.

### Idempotencia

La escritura mediante el modo overwrite evita la acumulación de registros en sucesivas ejecuciones.

Se ha comprobado que los recuentos se mantienen al ejecutar nuevamente el proceso con los mismos datos de entrada.

### Validación de las tablas Bronze

Se ha comprobado la creación de las tres tablas en Unity Catalog mediante `SHOW TABLES` y su almacenamiento en formato Delta mediante `DESCRIBE DETAIL`.

## 10. Perfilado de los datos

> 🟨 **Continuar**
>
> Incorporar el resumen del perfilado inicial y los principales problemas de calidad detectados en las tablas Bronze.

## 11. Reglas de limpieza y cuarentena

> 🟨 **Continuar**
>
> Incorporar las reglas de limpieza aplicadas y el tratamiento de los registros que no puedan corregirse de forma fiable.

## 12. Transformación a la capa Silver

> 🟨 **Continuar**
>
> Documentar las tablas Silver, la transformación de los datos, la normalización de las claves y las restricciones Delta aplicadas.

## 13. Métricas de calidad

> 🟨 **Continuar**
>
> Incorporar los resultados de las métricas de calidad antes y después de la limpieza, así como las comprobaciones realizadas.
