# 📊 Proyecto: Análisis Exploratorio de Datos

**Curso:** Análisis de Datos  
**Institución:** Instituto Tecnológico Metropolitano (ITM)  
**Semestre:** 2026-1  

---

## 📝 Descripción

Proyecto práctico que abarca la exploración, análisis exploratorio (EDA), preprocesamiento y reducción de dimensionalidad sobre tres bases de datos de diferente tipo. El objetivo es aplicar las técnicas vistas en clase para comprender la naturaleza de los datos, detectar patrones y preparar los datos para futuros modelos de Machine Learning.

---

## 🗂️ Bases de datos seleccionadas

| # | Base de Datos | Tipo | Fuente | Registros | Atributos |
|---|---|---|---|---|---|
| 1 | **FIFA 23 Complete Player Dataset** ✅ | Tabular (CSV) | [Kaggle](https://www.kaggle.com/datasets/stefanoleone992/fifa-23-complete-player-dataset) | ~18,000+ | 89 |
| 2 | **BBC Sport Dataset** | Texto (NLP) | [Kaggle](https://www.kaggle.com/datasets/maneesh99/sports-datasetbbc) | 737 | 2 (texto + categoría) |
| 3 | **NBA Shot Logs (2014-15)** | Texto (NLP) | [Kaggle](https://www.kaggle.com/datasets/dansbecker/nba-shot-logs) | ~128,000 tiros | ~21 columnas |

---

## 🔍 Fase 1: Exploración y justificación de la base de datos tabular

Para la base de datos tabular principal, exploramos **3 opciones** antes de tomar una decisión:

### Opción A: FIFA 23 Complete Player Dataset ✅ (Seleccionada)

| Característica | Detalle |
|---|---|
| **Fuente** | [Kaggle — stefanoleone992](https://www.kaggle.com/datasets/stefanoleone992/fifa-23-complete-player-dataset) |
| **Tipo de fuente** | Secundaria (extraída de EA Sports FIFA 23 vía SoFIFA.com) |
| **Registros** | ~18,000+ jugadores |
| **Atributos** | 89 columnas (numéricas y categóricas) |
| **Tamaño** | ~7 MB |
| **Documentación** | Alta — 200+ notebooks públicos en Kaggle, discusiones activas |

**Ventajas:**
- Gran variedad de variables numéricas (30+ atributos de habilidad como Pace, Shooting, Passing, etc.) ideales para correlaciones, PCA y clustering.
- Mezcla rica de variables categóricas (Nationality, Club, BestPosition, PreferredFoot, WorkRate) que permiten análisis univariado y multivariado completo.
- Variables económicas (ValueEUR, WageEUR) con distribuciones sesgadas, perfectas para estudiar outliers y transformaciones.
- Relaciones naturales entre variables (edad vs rendimiento, posición vs atributos, valor vs overall) que generan hipótesis interesantes.
- Excelente documentación y comunidad activa en Kaggle.

### Opción B: 2022-2023 Football Player Stats (FBref) ❌ (Descartada)

| Característica | Detalle |
|---|---|
| **Fuente** | [Kaggle — vivovinco](https://www.kaggle.com/datasets/vivovinco/20222023-football-player-stats) |
| **Tipo de fuente** | Secundaria (estadísticas reales de FBref/StatsBomb) |
| **Registros** | ~2,600 jugadores |
| **Atributos** | ~120 columnas |
| **Documentación** | Media — pocos notebooks de referencia |

**Desventajas frente a FIFA 23:**
- Aunque tiene más columnas, la mayoría son estadísticas acumuladas muy similares entre sí (goles, goles por 90 min, goles esperados, goles sin penalti...), lo que genera redundancia alta y correlaciones triviales que no aportan tanto al análisis.
- Muchas columnas tienen valores faltantes significativos (jugadores que no participaron en ciertas competiciones).
- Menor variedad de tipos de variables: casi todo es numérico continuo, con pocas categóricas útiles para análisis univariado.
- Documentación y notebooks de referencia limitados comparado con FIFA 23.
- Los nombres de columnas usan abreviaturas poco intuitivas (Gls, Ast, xG, npxG, PrgC, etc.) que dificultan la interpretación.

### Opción C: NBA Shot Logs (2014-15) ❌ (Descartada)

| Característica | Detalle |
|---|---|
| **Fuente** | [Kaggle](https://www.kaggle.com/datasets/dansbecker/nba-shot-logs) |
| **Tipo de fuente** | Secundaria (datos de la NBA vía NBA Stats API) |
| **Registros** | ~128,000 tiros |
| **Atributos** | ~21 columnas |
| **Documentación** | Media — algunos notebooks disponibles |

**Desventajas frente a FIFA 23:**
- Dataset muy grande (+128K registros) pero con pocas columnas (21), lo que limita la riqueza del análisis multivariado y la aplicación de PCA.
- Los datos son de eventos individuales (tiros), no de entidades (jugadores), lo que dificulta el análisis univariado de perfiles.
- Pocas variables categóricas útiles (básicamente equipo y tipo de tiro).
- Los datos son de la temporada 2014-15, relativamente desactualizados.
- Menos interesante para el contexto colombiano/latinoamericano donde el fútbol tiene más relevancia que el baloncesto.

### Tabla comparativa resumen

| Criterio | FIFA 23 ✅ | FBref 22-23 ❌ | NBA Shot Logs ❌ |
|---|---|---|---|
| **Variedad de atributos** | Alta (89 cols, mix numérico/categórico) | Media (120 cols pero redundantes) | Baja (21 cols) |
| **Calidad de datos** | Alta (pocos faltantes) | Media (muchos faltantes) | Alta |
| **Aplicabilidad para EDA** | Excelente (outliers, distribuciones, correlaciones) | Buena | Limitada |
| **Aplicabilidad para PCA** | Excelente (30+ atributos de habilidad) | Media (redundancia) | Baja (pocas variables) |
| **Documentación en Kaggle** | Alta (200+ notebooks) | Baja (~20 notebooks) | Media (~40 notebooks) |
| **Relevancia temática** | Alta (fútbol, contexto global) | Alta (fútbol real) | Media (NBA, menos contexto local) |
| **Interpretabilidad** | Alta (nombres claros) | Baja (abreviaturas) | Alta |

**Conclusión:** FIFA 23 ofrece el mejor equilibrio entre variedad, calidad, documentación y aplicabilidad para las tres fases del proyecto (EDA, preprocesamiento y PCA).

---

## 📁 Estructura del repositorio

```
├── README.md                        # Este archivo
├── dataset/                            # Datos
│   └── .gitkeep
├── 01_FIFA23_EDA.ipynb          # EDA completo — FIFA 23 (Tabular)
```
---

## 🔬 Metodología por fase

### Fase 1: Exploración de bases de datos
- Exploración de al menos 3 bases de datos de al menos 2 tipos diferentes.
- Documentación de fuente, tipo de datos, características básicas y nivel de documentación.
- Justificación de la selección final basada en completitud, relevancia y manejabilidad.

### Fase 2: Análisis Exploratorio de Datos (EDA)
- Revisión y tratamiento de valores faltantes.
- Detección de outliers (IQR, Z-score, boxplots).
- Análisis de distribuciones (histogramas, KDE, skewness).
- Análisis univariado y multivariado.
- Correlaciones y relaciones entre variables (heatmaps, pairplots).
- Construcción de hipótesis iniciales.
- Visualizaciones clave (radar charts, violin plots, scatter plots).
- Resumen de al menos 5 insights principales.

### Fase 3: Preprocesamiento y reducción de dimensionalidad
- Imputación de valores faltantes (mediana por grupo).
- Codificación de variables categóricas (Label Encoding, One-Hot Encoding).
- Escalado de variables numéricas (StandardScaler).
- Reducción de dimensionalidad con PCA y visualización de resultados.

---

## 🛠️ Tecnologías y librerías

- **Python 3.10+**
- **pandas** — manipulación de datos
- **numpy** — operaciones numéricas
- **matplotlib / seaborn** — visualización
- **scikit-learn** — preprocesamiento, PCA
- **scipy** — pruebas estadísticas
- **Jupyter Notebook** — desarrollo interactivo

---

## ▶️ Cómo ejecutar

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/usuario/proyecto-analisis-datos.git
   cd proyecto-analisis-datos
   ```

2. Instalar dependencias:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter
   ```

3. Abrir los notebooks

---

## 🎥 Video explicativo

Enlace al video (máx. 8 minutos):

---

## 👥 Integrantes

| Nombre | GitHub |
|---|---|
| *Diego Ramirez* | [@Diego1949](https://github.com/Diego1949) |
| *Liliana Arias* | [@Lili1823](https://github.com/Lili1823) |
| *Mateo Bolivar* | [@TheTGM](https://github.com/TheTGM) |

---

## 📄 Licencia

Proyecto académico — ITM 2026-1.