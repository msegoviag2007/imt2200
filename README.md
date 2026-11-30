### IMT2200 - Introducción a la Ciencia de Datos
## Proyecto semestral: ¿Mide el NEM lo mismo para todos?

## Acerca del repositorio

### ¿Para qué es este repositorio?

En este repositorio recopilaremos de manera grupal los archivos que elaboremos durante el curso de Introducción a Ciencia de Datos en su edición 2026-2, principalmente el Proyecto Semestral. Subiremos lo que consideremos necesario dentro de este repositorio. Somos parte de la única sección del curso :)

### Acerca de nosotros

| Nombre                    | Github                                             | Email asociado                   |
|---------------------------|----------------------------------------------------| ---------------------------------|
| Matías Segovia            | [@msegoviag2007](https://github.com/msegoviag2007) | msegoviag@estudiante.uc.cl       |
| Martín Visciglio          | [@MartinVL8](https://github.com/MartinVL8)         | martinviscigliolabarca@gmail.com |
| Benjamín Sáez             | [@benja3617](https://github.com/benja3617)         | benjamn.sez@estudiante.uc.cl     |
| Matías Heresmann          | [@darthvython](https://github.com/darthvython)     | mh.heresmann@gmail.com           |
---
## Proyecto semestral IMT2200: Introducción a la Ciencia de Datos 2026-2 · Grupo 5


Análisis de la brecha entre las notas de enseñanza media, NEM, y la PAES según la
dependencia administrativa del establecimiento y el nivel socioeconómico de los
estudiantes, y de su relación con el acceso a la educación superior, en los procesos
de admisión 2023-2026 y con datos abiertos del MINEDUC.

**Motivación y audiencia.** Entre 2011 y 2023, los egresados con promedio sobre 6,0
pasaron de 20% a 41%, y el NEM pondera en la admisión. Si el NEM no refleja igual la
preparación en todos los colegios, el acceso a la educación superior podría favorecer
a unos grupos sobre otros. El análisis le sirve al Mineduc, sobre todo ante el nuevo
Puntaje Ranking desde la admisión 2028, y a colegios, estudiantes y familias.

**Pregunta.** A igual PAES, ¿se asocian la dependencia del colegio y el nivel
socioeconómico con tener más o menos NEM? ¿Y esa brecha, con postular, quedar
seleccionado y matricularse?

**Hipótesis**, planteadas en el avance a partir del EDA y antes de estimar los
modelos:

1. A igual PAES, decil socioeconómico y sexo, los colegios SLEP mantienen una brecha
   positiva.
2. Con PAES baja, una mayor brecha se asocia a más matrícula, incluso a igual puntaje
   ponderado.

### Roles del equipo

| Integrante | Rol |
|---|---|
| Matías Segovia | Obtención, limpieza y unificación de las 16 bases de datos, acceso por etapas y análisis de sensibilidad |
| Matías Heresmann | Análisis exploratorio de datos, modelo jerárquico y colinealidad |
| Martín Visciglio y Benjamín Sáez | Integración de resultados, visualizaciones, comunicación, condiciones de uso de los datos y referencias |

### Resultados principales

Todos los resultados son **asociaciones**, no efectos causales. "A igual PAES"
significa que se comparan estudiantes con el mismo puntaje PAES, estandarizado por
año y electiva. La brecha está medida en DE del NEM: 1 DE más de brecha es tener 1 DE
más de NEM que el esperado para la PAES.

| Resultado | Valor | Dónde se obtiene |
|---|---|---|
| Muestra analítica | 654.142 estudiantes de 3.034 colegios, procesos 2023-2026. Los modelos jerárquicos usan 654.138 de 3.030 colegios, porque excluyen a 4 estudiantes cuyo colegio no tiene decil medio | `02_eda`, sección 9, y `03_modelamiento`, sección 1 |
| Colinealidad | VIF máximo 2,13, bajo el umbral de alerta de 5 | `03_modelamiento`, sección 2 |
| Peso del colegio, ICC del modelo nulo | 0,130 | `03_modelamiento`, sección 3 |
| **Hipótesis 1:** SLEP vs Part. subvencionado, a igual PAES | +0,17 DE, con IC 95% de 0,14 a 0,20, y entre +0,13 y +0,21 en todas las especificaciones | `03_modelamiento`, sección 7, y `05_sensibilidad_y_sintesis`, sección 1 |
| SLEP vs Municipal | +0,06 DE, con IC 95% de 0,05 a 0,08 | `03_modelamiento`, sección 7 |
| Mujeres vs hombres, a igual PAES | +0,38 DE de NEM | `03_modelamiento`, sección 4 |
| Decil del estudiante vs decil 1 | Entre +0,02 y +0,08 DE | `03_modelamiento`, sección 4 |
| Acceso: OR por +1 DE de brecha | 1,56 al postular, 2,19 al quedar seleccionado y 1,32 al matricularse | `04_acceso_por_etapas`, sección 2 |
| **Hipótesis 2:** selección con PAES baja | OR 2,58, que baja a 0,88 al controlar por el puntaje ponderado: la ventaja es mecánica | `04_acceso_por_etapas`, sección 3 |
| **Hipótesis 2:** matrícula de los seleccionados con PAES baja | OR 1,13, con IC 95% de 1,09 a 1,17, a igual puntaje ponderado, y 1,10 sin el grupo Ambas | `04_acceso_por_etapas`, sección 3, y `05_sensibilidad_y_sintesis`, sección 2.a |
| Acceso con Lectora y M1 como controles | La selección con PAES baja, a igual puntaje, queda en OR 1,03, con IC 95% de 0,94 a 1,13: no queda una asociación distinguible de cero. La matrícula de los seleccionados queda en 1,15 | `05_sensibilidad_y_sintesis`, sección 2.b |

### Estructura

```
imt2200/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── processed/           # panel_completo.parquet y muestra.parquet
├── docs/                    # propuesta, retroalimentación y libros de códigos 2026
├── imgs/                    # figuras (.png) y tablas (.csv) de los notebooks
├── notebooks/
│   ├── 01_carga_y_limpieza.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_modelamiento.ipynb
│   ├── 04_acceso_por_etapas.ipynb
│   └── 05_sensibilidad_y_sintesis.ipynb
└── src/
    └── funciones.py         # funciones que usan varios notebooks: estilo y
                             # guardado de figuras, puntajes z, preparación
                             # de datos, coeficientes, odds ratios, ICC y
                             # contraste SLEP - Municipal
```

### Cómo ejecutar

Los notebooks se corren **en orden**, porque cada uno deja un archivo que usa el siguiente.
Se ejecutan **desde la carpeta `notebooks/`**.

| Notebook | Entrada | Salida |
|---|---|---|
| `01_carga_y_limpieza` | 16 CSV desde Google Drive | `data/processed/panel_completo.parquet` |
| `02_eda` | `panel_completo.parquet` | `data/processed/muestra.parquet` e `imgs/*.png` |
| `03_modelamiento` | `muestra.parquet` | VIF, modelo jerárquico, diagnóstico de supuestos e ICC, con figuras en `imgs/mod_*.png` |
| `04_acceso_por_etapas` | `muestra.parquet` | Modelos logísticos del acceso, su ajuste y calibración, con figuras en `imgs/acc_*.png` |
| `05_sensibilidad_y_sintesis` | `muestra.parquet` | Sensibilidad, síntesis final y fuentes, con figuras en `imgs/sen_*.png` |

**Requisitos:** Python 3.12 y conexión a internet, porque `01` lee los 16 CSV
desde Google Drive. Los CSV son copias de las bases
públicas del Mineduc publicadas en https://datosabiertos.mineduc.cl, procesos de
admisión 2023 a 2026. Si Drive no permitiera descargarlos, se pueden bajar desde ese
portal y reemplazar, en `01`, las URL de `IDS_DRIVE` por las rutas de los archivos.

**Local**, con un entorno virtual en la carpeta `.venv/`:

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # macOS o Linux
pip install -r requirements.txt
jupyter lab notebooks/
```

Para reproducir el proyecto de principio a fin se ejecutan los cinco notebooks en
orden, desde la carpeta `notebooks/`. También se pueden ejecutar todos desde la
terminal, con el entorno activado y desde la carpeta del repositorio:

```bash
cd notebooks
jupyter nbconvert --to notebook --execute --inplace 01_carga_y_limpieza.ipynb 02_eda.ipynb 03_modelamiento.ipynb 04_acceso_por_etapas.ipynb 05_sensibilidad_y_sintesis.ipynb
```

Con un entorno virtual nuevo, instalar las librerías tomó cerca de 4 minutos y ejecutar los cinco notebooks, cerca de 32: unos 25 en `01`, que depende
de la velocidad de internet, y 3 minutos o menos en cada uno de los demás.

### Uso de herramientas de IA

En este proyecto se usó Claude, de Anthropic, como apoyo en la escritura,
simplificación y depuración del código, en la organización del repositorio y en
la documentación. También se usó para revisar resultados y proponer
alternativas metodológicas, como la brecha condicional, que como grupo evaluamos
antes de adoptarlas. Todas las decisiones del análisis fueron revisadas y
aprobadas por nosotros.
