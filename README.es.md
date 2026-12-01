# 🏦 LendingClub · Análisis de riesgo de crédito y cobranza · SQL y Tableau

🇬🇧 **[Read in English](README.md)**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-análisis-4479A1)
![Python](https://img.shields.io/badge/Python-preparación%20de%20datos-3776AB?logo=python&logoColor=white)
![Tableau Public](https://img.shields.io/badge/Tableau%20Public-dashboard-E97627?logo=tableau&logoColor=white)
![Git](https://img.shields.io/badge/Git%20y%20GitHub-control%20de%20versiones-F05032?logo=git&logoColor=white)

Análisis de riesgo de crédito de punta a punta de **1,345,350 préstamos cerrados** (LendingClub, 2007–2018): desde el CSV original hasta una base PostgreSQL limpia, métricas de riesgo y retorno en SQL, un dashboard bilingüe en Tableau y un resumen ejecutivo con recomendaciones.

---

## 🎯 Mensaje principal

> **En todos los grades, LendingClub cobró más interés del que perdió. Pero a mayor riesgo, el interés cubre la pérdida menos veces (de 4.1 en el grade A a cerca de 1.7 de D a G), y cuando un préstamo falla solo se recupera cerca del 13% del capital no pagado, sea cual sea el grade.**

📄 **Informe completo:** [Resumen ejecutivo (ES)](docs/resumen_ejecutivo_ES.md)

---

## 📊 Dashboard

👉 **[Abrir el dashboard interactivo en Tableau Public](https://public.tableau.com/views/LendingClubCreditRiskCollectionsRiesgodecrditoycobranza/1Howmuchislent)**

**Página 1 · Cuánto se presta**
[![Cuánto se presta](images/es_1_cuanto_se_presta.png)](https://public.tableau.com/views/LendingClubCreditRiskCollectionsRiesgodecrditoycobranza/1Howmuchislent)

**Página 2 · Riesgo o ganancia**
[![Riesgo o ganancia](images/es_2_riesgo_o_ganancia.png)](https://public.tableau.com/views/LendingClubCreditRiskCollectionsRiesgodecrditoycobranza/1Howmuchislent)

**Página 3 · Quién incumple**
[![Quién incumple](images/es_3_quien_incumple.png)](https://public.tableau.com/views/LendingClubCreditRiskCollectionsRiesgodecrditoycobranza/1Howmuchislent)

*El libro es bilingüe (3 páginas en español y 3 en inglés). Descárgalo desde la carpeta [`tableau/`](tableau/).*

---

## ❓ Preguntas del negocio

Es un caso de negocio simulado. Las preguntas las definí yo, a partir de los datos disponibles:

1. ¿Cuánto se presta y cómo evoluciona?
2. ¿Qué proporción de los préstamos no se paga?
3. ¿Qué perfiles de cliente y qué tipos de préstamo son más riesgosos?
4. ¿Cuánto se recupera de lo que no se pagó?

---

## 💡 Hallazgos principales

| Área | Hallazgo |
|---|---|
| 📈 **Volumen** | La emisión creció de **5 a 7,936 millones de dólares** entre 2007 y 2018. Los años recientes están incompletos: de lo emitido en 2018, solo el 11.4% ya cerró. |
| ⚠️ **Riesgo** | Del grade A al G, el incumplimiento sube unas **6.8 veces** y la tasa de interés solo unas **3.4 veces**: el riesgo crece más rápido que el precio. |
| 💰 **Retorno** | **Todos los grades dejaron ganancia**, y los más riesgosos dejaron más, pero con menos colchón (el interés cubre la pérdida 4.1 veces en A y cerca de 1.7 veces de D a G). |
| 🧾 **Cobranza** | Solo se recupera cerca del **13%** del capital no pagado, casi igual en todos los grades. |
| 👥 **Clientes** | Peor puntaje FICO o más deuda respecto al ingreso significa más incumplimiento (FICO menor a 680: 19.1% contra 4.7% con 780 o más). Los clientes verificados también incumplen más, lo más probable por a quién se verifica y no por la verificación en sí. |

---

## ✅ Recomendaciones

Dos ideas para **probar**, no conclusiones definitivas.

| # | Recomendación | Meta del KPI | Impacto estimado |
|---|---|---|---|
| 1 | Evaluar si la tasa de interés debería tomar más en cuenta la **deuda sobre ingreso (DTI)**, o limitar de forma experimental los préstamos a clientes con DTI de 30% o más | Retorno de la banda con DTI de 30% a 39.9%: **8.39% → 9.07%** (prueba de 12 meses) | ≈ **4.1 M USD** (hasta ≈ 9.8 M) sobre 608 M prestados |
| 2 | Probar una **cobranza más temprana y diferenciada por segmento**, en un piloto | Tasa de recuperación: **12.8% → 14%** | ≈ **9.6 M USD** sobre el capital no pagado histórico |

*Estimaciones aproximadas sobre cohortes históricas, acumuladas (no anuales) y sin descontar el costo de las acciones.*

**Para seguimiento:** vigilar los grades D a G (colchón delgado; el G tiene solo 1,866 préstamos) y reportar siempre el riesgo por cohorte, mostrando qué porcentaje de cada año ya cerró.

---

## 🔧 Proceso

| Paso | Herramienta | Qué hice |
|---|---|---|
| 1. Entorno | WSL (Linux en Windows), Git, PostgreSQL, GitHub CLI | Preparé desde cero todo el entorno de trabajo |
| 2. Conocer los datos | Python, SQL | Descargué los datos, los exploré y decidí qué préstamos y 29 columnas conservar |
| 3. Limpieza y ETL | PostgreSQL (SQL) | Cargué los datos como texto en una tabla de aterrizaje, luego los limpié y asigné tipos. **17 hallazgos de calidad de datos** documentados |
| 4. Análisis exploratorio | SQL | Revisé volumen, incumplimiento y perfiles; construí una vista de cohortes comparables (`loans_mature`) |
| 5. Métricas de riesgo y retorno | SQL | Tasa de incumplimiento, pérdida bruta y neta, recuperación y retorno por grade, y también FICO, DTI, propósito y plazo. Totales verificados por dos caminos |
| 6. Dashboard | Tableau Public | 3 páginas en español y 3 en inglés, con filtros y campos calculados |
| 7. Narrativa | Markdown | Resumen ejecutivo (ES/EN) con mensaje principal, recomendaciones con KPI e impacto, y limitaciones |

📚 **Detalles técnicos:** [Bitácora de calidad de datos](docs/data_quality_log.md) · [Scripts SQL](sql/)

Tableau Public no se conecta a bases de datos, así que el flujo es: **PostgreSQL → consultas SQL → archivos CSV en `clean/` → Tableau Public**.

---

## 🛠️ Habilidades que muestro

`SQL (PostgreSQL)` · `Limpieza de datos` · `Validación de datos` · `Vistas y JOINs` · `CTEs (WITH)` · `Python (preparación de datos)` · `Métricas de riesgo de crédito` · `Análisis por cohortes` · `Tableau Public` · `Campos calculados` · `Dashboards bilingües` · `Git y GitHub CLI` · `Resumen ejecutivo` · `Data storytelling`

---

## 📁 Estructura del repositorio

```
lending-club-credit-risk/
├── README.md                 ← Versión en inglés
├── README.es.md              ← Estás aquí
├── images/                   ← Capturas de los dashboards (ES/EN)
├── sql/                      ← Scripts de SQL y Python, en orden (00 → 10)
├── clean/                    ← Datos limpios y los CSV que usa Tableau
├── tableau/
│   └── lending_club_credit_risk.twbx   ← Libro de Tableau
└── docs/
    ├── executive_summary_EN.md
    ├── resumen_ejecutivo_ES.md
    └── data_quality_log.md   ← 17 hallazgos y decisiones documentados
```

`raw/` (los datos originales) no se sube por su tamaño.

---

## ▶️ Cómo reproducirlo

1. Descarga `accepted_2007_to_2018Q4.csv.gz` de [Kaggle](https://www.kaggle.com/datasets/wordsforthewise/lending-club), descomprímelo y ponlo en `raw/`.
2. Ejecuta los scripts de `sql/` en este orden:

| Script | Para qué |
|---|---|
| `00_make_subset.py` | Conserva los préstamos cerrados y 29 columnas: `clean/loans_subset.csv` |
| `01_create_staging.sql` | Crea la tabla `loans_raw` (todo como texto) |
| *(carga)* | `\copy loans_raw FROM 'clean/loans_subset.csv' WITH (FORMAT csv, HEADER true)` |
| `02_clean.sql` | Crea la tabla `loans` con tipos |
| `04_views.sql` | Crea la vista `loans_mature` |
| `07_issued_by_year.py` | Cuenta todos los préstamos emitidos por año, desde `raw/` |
| `08_create_issued_by_year.sql` | Crea `issued_by_year` (luego carga `clean/issued_by_year.csv` con `\copy`) |
| `06`, `09`, `10` `_export_*.sql` | Crean las vistas que alimentan a Tableau (exporta cada una con `\copy (...) TO ... CSV`) |

`03_eda.sql` y `05_risk_return.sql` contienen las consultas exploratorias y de riesgo y retorno.

3. Abre `tableau/lending_club_credit_risk.twbx` en Tableau Public, o consulta el [dashboard publicado](https://public.tableau.com/views/LendingClubCreditRiskCollectionsRiesgodecrditoycobranza/1Howmuchislent).

---

## ⚠️ Supuestos y limitaciones

- Solo hay préstamos aprobados; no hay solicitudes rechazadas.
- Se excluyeron los préstamos vigentes o en atraso. Las comparaciones de riesgo y retorno usan solo préstamos cuyo plazo ya venció. El corte (31 de diciembre de 2018) es un supuesto mío.
- Los retornos son acumulados durante la vida del préstamo, no anuales, y no incluyen costos operativos.
- Correlación no es causalidad: el efecto del DTI y del plazo no se separó por completo del efecto del grade.
- Los grupos pequeños, como el grade G (1,866 préstamos), son menos confiables.

Cada supuesto, con su razón, está en el [resumen ejecutivo](docs/resumen_ejecutivo_ES.md) y en [`docs/data_quality_log.md`](docs/data_quality_log.md).

---

## 🤝 Cómo trabajé este proyecto

Este proyecto fue también mi forma de aprender finanzas y reforzar SQL, Git y Tableau. Ejecuté y validé cada consulta, decidí qué incluir y construí los dashboards. Para entender mejor lo que mostraban las tablas y las gráficas, me apoyé en una IA (Claude), la cual me ayudó en la comprensión de conceptos de finanzas y banca que yo no conocía.

---

## 👩‍💻 Autora

**Dámaris Cubos Rosas** · Analista de Datos Junior
🔗 Portafolio: [LINK_PORTFOLIO](LINK_PORTFOLIO)

*Datos: préstamos aprobados de LendingClub 2007–2018, publicados en Kaggle por un tercero (no por LendingClub). Usados con fines educativos y de portafolio.*
