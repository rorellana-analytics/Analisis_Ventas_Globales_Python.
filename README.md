# 📊 Analisis_Ventas_Globales — Rafael Ernesto Orellana Giménez

Repositorio de proyectos de análisis de datos y visualización en Python: limpieza, modelado relacional, análisis exploratorio, visualización y recomendaciones de negocio.

[GitHub](https://github.com/rorellana-analytics) · [LinkedIn](https://www.linkedin.com/in/rafael-ernesto-orellana-gim%C3%A9nez-700346264)

## 🛠️ Stack
- **Lenguaje:** Python 3
- **Datos:** Pandas, NumPy, SciPy
- **Visualización:** Matplotlib, Seaborn
- **Entornos:** Google Colab, Jupyter Notebook, VS Code, Git / GitHub

## 🚀 Proyecto 1: Ventas en Europa y Asia (2010–2017)
Archivo: Analisis_Ventas_Globales_Python.ipynb. El nombre conserva la expresión «Globales» por exigencia de la evaluación; aquí alude al volumen general del ejercicio simulado, sin implicar alcance mundial ni una empresa real.

**Pregunta:** ¿Qué categorías y países aportan más beneficio y dónde conviene concentrar esfuerzo?

> **Origen de los datos:** `events.csv`, `products.csv` y `countries.csv` son un conjunto ficticio, trabajado en el curso *Google Sheets* de la plataforma Kodree. No son registros de una empresa real.

**Datos:** 1,328 pedidos, 12 categorías y 45 países de 2 regiones, de enero de 2010 a julio de 2017.

**Proceso:**
- Se conserva el código ISO `'NA'` de Namibia (`keep_default_na=False`).
- Se normalizan canal, prioridad y códigos de país, y se validan fechas y costos.
- Se eliminan 2 pedidos sin `Units Sold`. No se imputan.
- 82 pedidos (6.2 %) sin país se etiquetan «Sin asignar» y se excluyen de los cortes geográficos.
- Pruebas estadísticas con α = 0.05 (Kruskal-Wallis, Mann-Whitney, Pearson, Spearman, chi-cuadrado).

**Resumen ejecutivo**

Sobre 1,328 pedidos, los ingresos suman $1,702,129,408 y el beneficio $501,434,459 (margen 29.5%; ticket promedio $1,281,724).
Recomendación: concentrar el esfuerzo por categoría, no por país. Priorizar Cosmetics, Office Supplies, Household, Baby Food (59.4% del beneficio) y revisar el precio o la permanencia de Personal Care, Beverages, Fruits (5.0%).

**Hallazgo 1 · La categoría decide el beneficio**

Cosmetics lidera con $92,723,306 (18.5%) y margen 39.8%.
Office Supplies factura más ($402,213,996) pero su margen es 19.4%.
Fruits aporta 0.3% del beneficio: precio unitario $9.33, $2.41 de margen por unidad.
Beverages tiene margen 33.0% (más que Office Supplies), pero su beneficio es bajo por el precio unitario ($47.45), no por el margen.

**Hallazgo 2 · Los países no se diferencian**

Los 10 primeros países suman 29.3% del beneficio (un reparto parejo daría 22.2 %).
Beneficio por pedido entre países: p = 0.974 → sin evidencia de diferencia. Mezcla de categorías por país: p = 0.727.
Europa aporta 94.7% del beneficio con país y 93.4% de los pedidos.

**Hallazgo 3 · Canal, envío y calendario no explican el beneficio**

Online vs Offline: p = 0.664 → sin evidencia de diferencia.
Envío vs beneficio: r = 0.060, p = 0.028. Relación estadísticamente detectable pero despreciable (r² = 0.36%).
Día de la semana: p = 0.653 → sin evidencia de diferencia.
Beneficio anual entre $53,387,995 y $87,884,066, sin tendencia clara; 2017 llega solo hasta 23-Jul.

## Visualizaciones

Para ver el desarrollo del trabajo completo y los gráficos, abre [Ver el notebook ejecutable en Google Colab](https://colab.research.google.com/drive/1G6EeJQ4nEm3jKe3V5VHWfRaPCTXqF5gU?usp=sharing) en Google Colab. También puede abrir las imágenes en la carpeta "Images" adjunta en este repositorio.

**Hallazgos:**
1. **La categoría decide el beneficio.** Cosmetics, Office Supplies, Household y Baby Food suman 59.4 %. Personal Care, Beverages y Fruits suman 5.0 %. No hay una regla 80/20. Beverages tiene margen de 33 %, pero su precio unitario es bajo.
2. **Los países no se diferencian.** Beneficio por pedido entre países: p = 0.974.
3. **Canal, envío y día de la semana no explican el beneficio.** Reparto casi 50/50 entre Offline y Online (p = 0.664). Envío vs beneficio: r = 0.060 (r² = 0.36 %). Envío promedio: 24.8 días.

**Recomendación:** priorizar por categoría y revisar los precios de las de menor aporte.

**Limitaciones:**
- **Datos simulados.** Hay 12 productos con precio y costo fijos. El beneficio por categoría refleja sobre todo el precio asignado, no el comportamiento de clientes. Los repartos casi uniformes (canal, prioridad, días de envío) son típicos de datos generados.
- **Alcance.** Solo Europa y Asia (45 países). No es un análisis global.
- **Sin país.** El 6 % de los pedidos no tiene país. Entran en los totales y salen de los cortes geográficos.
- **Sin canastas.** Cada pedido tiene una sola línea de producto: no se puede analizar venta cruzada.
- **Estacionalidad.** Con unos 10 pedidos por celda categoría-mes, el mapa de calor no permite afirmar patrones.
- **2017 parcial.** Los datos terminan en julio de 2017.
- **Pedidos excluidos.** Se eliminaron los 2 pedidos con `Units Sold` nulo en lugar de imputarlos.

**Uso:** abre el notebook en Colab y ejecuta todas las celdas. Los gráficos se guardan en `Images/`.

## 📂 Estructura
├── Data/ # CSV fuente (eventos, productos y países)
├── Images/ # Gráficos exportados
├── .gitignore # Archivos que Git ignora
├── Analisis_Ventas_Globales_Python.ipynb # Cuaderno principal
├── Informe ejecutivo # Resumen del análisis
├── LICENSE # MIT (aplica al código, no a los datos)
├── README.md # Documentación
└── requirements.txt # Dependencias

*Los datos pertenecen a su fuente (Kodree).*
