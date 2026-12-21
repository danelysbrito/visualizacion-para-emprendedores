# 📊 Visualización de datos para emprendedores

### Convierte las ventas de tu negocio en gráficos que te dicen qué hacer: ejercicios gratis, en español y paso a paso

Tus datos ya te están diciendo cuál es tu producto estrella, qué días vendes más y quiénes son tus mejores clientes. El problema es que **una tabla con 500 filas no se entiende**, y un gráfico mal hecho tampoco. Aquí aprendes a hacer **gráficos claros que cuentan una historia** con **matplotlib** y **seaborn**, las librerías de Python más usadas para visualizar datos. 🚀

Todos los ejercicios usan las ventas de **Dulce Aroma**, una pastelería emprendedora de Santiago (datos de ejemplo de septiembre a noviembre de 2026).

✅ **No necesitas instalar nada.** Se abren en tu navegador con Google Colab.
✅ **Todo el código está comentado línea por línea.**
✅ **Cada ejercicio muestra la imagen del gráfico esperado**, para que compares el tuyo.
✅ **Soluciones aparte**, para que primero lo intentes tú.
✅ **Gratis**, solo necesitas una cuenta de Google.

> 🐼 **¿Nunca has usado pandas?** Te recomiendo hacer antes [Pandas para emprendedores](https://github.com/danelysbrito/pandas-para-emprendedores) (y si nunca has programado, [Python para emprendedores](https://github.com/danelysbrito/python-para-emprendedores)).

---

## 🎯 Lo que vas a construir

Al final harás este **reporte con los 5 gráficos que todo negocio debería mirar cada mes**, con conclusiones escritas automáticamente:

<img src="imagenes/06_mini_proyecto_ej6.png" width="760" alt="Reporte con los 5 gráficos de la pastelería Dulce Aroma">

---

## 📚 Contenido

Haz clic en el botón **"Open in Colab"** del notebook que quieras abrir:

| # | Tema | Qué vas a aprender | Ejercicios | Abrir ejercicios | Abrir soluciones |
|---|---|---|---|---|---|
| 01 | 🖌️ **Tu primer gráfico** | La receta de matplotlib: barras, líneas, colores, tamaño y guardar como imagen | 5 | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/danelysbrito/visualizacion-para-emprendedores/blob/main/ejercicios/01_primer_grafico.ipynb) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/danelysbrito/visualizacion-para-emprendedores/blob/main/soluciones/01_primer_grafico_soluciones.ipynb) |
| 02 | 🧭 **El gráfico correcto** | Barras, líneas, histograma, dispersión y dona: cuál usar para cada pregunta | 5 | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/danelysbrito/visualizacion-para-emprendedores/blob/main/ejercicios/02_elegir_grafico.ipynb) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/danelysbrito/visualizacion-para-emprendedores/blob/main/soluciones/02_elegir_grafico_soluciones.ipynb) |
| 03 | ✨ **Gráficos que cuentan** | Ordenar, destacar, etiquetar, ejes en pesos, anotaciones y títulos-conclusión | 5 | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/danelysbrito/visualizacion-para-emprendedores/blob/main/ejercicios/03_graficos_que_cuentan.ipynb) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/danelysbrito/visualizacion-para-emprendedores/blob/main/soluciones/03_graficos_que_cuentan_soluciones.ipynb) |
| 04 | 🌊 **seaborn** | countplot, barplot con `hue`, boxplot, mapa de calor y líneas por categoría | 5 | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/danelysbrito/visualizacion-para-emprendedores/blob/main/ejercicios/04_seaborn.ipynb) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/danelysbrito/visualizacion-para-emprendedores/blob/main/soluciones/04_seaborn_soluciones.ipynb) |
| 05 | 🧩 **Tu dashboard** | Varios gráficos en una imagen, tarjetas de números clave y `subplot_mosaic` | 4 | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/danelysbrito/visualizacion-para-emprendedores/blob/main/ejercicios/05_dashboard.ipynb) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/danelysbrito/visualizacion-para-emprendedores/blob/main/soluciones/05_dashboard_soluciones.ipynb) |
| 06 | 🏆 **Mini proyecto** | Los 5 gráficos que todo negocio debería mirar, en un reporte listo para compartir | 6 | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/danelysbrito/visualizacion-para-emprendedores/blob/main/ejercicios/06_mini_proyecto.ipynb) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/danelysbrito/visualizacion-para-emprendedores/blob/main/soluciones/06_mini_proyecto_soluciones.ipynb) |

Cada notebook tiene una **explicación corta con ejemplos** y luego ejercicios de menor a mayor dificultad: ⭐ fácil, ⭐⭐ medio, ⭐⭐⭐ desafío. En total son **24 ejercicios + 1 mini proyecto de 6 pasos**.

> 💡 **Recomendación:** hazlos en orden (01 → 06). Cada tema usa lo que aprendiste en el anterior.

### ✨ Antes y después

En el notebook 03 aprendes a pasar del gráfico "por defecto" a uno que se entiende en 3 segundos:

| 😐 Antes: muestra datos | 😍 Después: cuenta una historia |
|---|---|
| Todo del mismo color, nombres torcidos, `1e6` en el eje, título genérico | Ordenado, un solo color para lo importante, valores escritos en las barras, título con la conclusión |

Algunos de los gráficos que vas a hacer:

<img src="imagenes/03_graficos_que_cuentan_ej2.png" width="420" alt="Gráfico con el fin de semana destacado"> <img src="imagenes/06_mini_proyecto_ej5.png" width="420" alt="Curva de clientes 80/20">

---

## 🚀 Cómo abrirlos en Google Colab (sin instalar nada)

[Google Colab](https://colab.research.google.com/) es una herramienta gratuita de Google para escribir y ejecutar Python en el navegador. Ya trae pandas, matplotlib y seaborn instalados.

**Paso 1.** Haz clic en el botón [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/danelysbrito/visualizacion-para-emprendedores/blob/main/ejercicios/01_primer_grafico.ipynb) del notebook que quieras (en la tabla de arriba).

**Paso 2.** Inicia sesión con tu cuenta de Google si te lo pide.

**Paso 3.** ⚠️ **Guarda tu propia copia:** menú **Archivo → Guardar una copia en Drive**. Así tus respuestas quedan en tu Google Drive. (Si no lo haces, lo que escribas se pierde al cerrar la pestaña.)

**Paso 4.** Ejecuta **primero la celda "📥 Cargar los datos"**: descarga las ventas de la pastelería directamente desde este repositorio. Para ejecutar una celda, haz clic sobre ella y presiona ▶️ o **Shift + Enter**.

**Paso 5.** Lee la explicación, ejecuta los ejemplos y resuelve los ejercicios en las celdas que dicen **"Escribe tu código aquí 👇"**. Compara tu gráfico con la **imagen del resultado esperado**: no tiene que quedar idéntico, lo importante es que muestre lo mismo. 🎨

**Paso 6.** ¿Te quedaste pegada o pegado? Abre las **soluciones**: cada una está comentada línea por línea.

<details>
<summary>📂 ¿Puedo usar los datos de MI negocio?</summary>

¡Sí, esa es la idea! 🙌
1. Exporta tus ventas desde Excel o Google Sheets como **CSV** (Archivo → Descargar → .csv).
2. En Colab, haz clic en el ícono de la **carpeta 📁** (barra izquierda) y arrastra tu archivo ahí.
3. Cárgalo con su nombre: `ventas = pd.read_csv("mis_ventas.csv", parse_dates=["fecha"])` (si es Excel: `pd.read_excel("mis_ventas.xlsx")`).
4. Cambia los nombres de las columnas en el código por los de tu archivo.

Los archivos que subes a Colab se borran al cerrar la sesión: guarda siempre tu original.
</details>

<details>
<summary>🖼️ ¿Cómo descargo mis gráficos?</summary>

Agrega `fig.savefig("mi_grafico.png", dpi=200, bbox_inches="tight")` antes de `plt.show()`. La imagen aparece en la carpeta 📁 de Colab: clic derecho → **Descargar**. Sirve para presentaciones, reportes o tus historias de Instagram.
</details>

<details>
<summary>💻 ¿Y si prefiero usarlos en mi computador?</summary>

Descarga el repositorio (botón verde **Code → Download ZIP**) y abre los archivos `.ipynb` con [Jupyter](https://jupyter.org/install) o [VS Code](https://code.visualstudio.com/). Necesitas Python 3 con `pip install pandas matplotlib seaborn`. Para trabajar sin internet, cambia la URL de la celda de carga por `"../datos/ventas.csv"`.
</details>

<details>
<summary>❗ Me aparece un error, ¿qué hago?</summary>

- Lee la **última línea** del error: ahí Python te dice qué pasó.
- `NameError: name 'ventas' is not defined` (o `MORADO`, `pesos`, `DIAS`) → no ejecutaste la celda **📥 Cargar los datos**.
- `KeyError: 'nombre'` → escribiste mal el nombre de una columna (revisa mayúsculas, tildes y guiones bajos).
- `ValueError: shape mismatch` → la lista de colores o de nombres no tiene el mismo largo que tus datos.
- No aparece el gráfico → revisa que terminaste con `plt.show()`.
- Si todo se desordenó: **Entorno de ejecución → Reiniciar sesión** y ejecuta las celdas desde arriba.
</details>

---

## 🧁 Los datos

`datos/ventas.csv`: 468 pedidos de la pastelería Dulce Aroma (sep–nov 2026). Columnas: `id_pedido`, `fecha`, `cliente`, `producto`, `categoria`, `cantidad`, `precio_unitario`, `costo_unitario`, `canal`, `comuna`, `medio_pago`. Los precios están en pesos chilenos. Los datos son **inventados** para practicar (son los mismos de *Pandas para emprendedores*).

---

## 📁 Estructura del repositorio

```
visualizacion-para-emprendedores/
├── README.md                     ← Estás aquí
├── datos/
│   └── ventas.csv
├── imagenes/                     ← Gráficos de "resultado esperado" de cada ejercicio
├── ejercicios/                   ← Explicación + ejercicios para resolver
│   ├── 01_primer_grafico.ipynb
│   ├── 02_elegir_grafico.ipynb
│   ├── 03_graficos_que_cuentan.ipynb
│   ├── 04_seaborn.ipynb
│   ├── 05_dashboard.ipynb
│   └── 06_mini_proyecto.ipynb
└── soluciones/                   ← Soluciones comentadas línea por línea
    └── (los mismos 6, terminados en _soluciones.ipynb)
```

---

## 🧭 ¿Y después qué?

Ya sabes **mirar** tus datos. El siguiente paso es **predecir**: cuánto vas a vender la próxima semana y qué clientes van a volver a comprar. Eso es **Machine Learning con scikit-learn**, y viene pronto en Instagram. 👇

---

## 👩‍💻 Sobre mí

Soy **Danelys Brito**, ingeniera informática. Comparto contenido de **Inteligencia Artificial, Machine Learning y datos** explicado en simple, pensado para emprendedores.

📸 Instagram: [@danelys.brito](https://www.instagram.com/danelys.brito/)

Si estos ejercicios te sirvieron, **regálale una ⭐ a este repositorio** (botón *Star* arriba a la derecha) y compártelo con alguien que tenga un emprendimiento. 💛

---

<sub>Puedes usar y compartir este material libremente para aprender. Si lo compartes, menciona la fuente: [@danelys.brito](https://www.instagram.com/danelys.brito/).</sub>
