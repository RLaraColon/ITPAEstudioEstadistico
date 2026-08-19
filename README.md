# Software Estadístico Web

Una plataforma de análisis estadístico y control estadístico de procesos (SPC) que se ejecuta **100% en el navegador del cliente (Client-Side)** mediante JavaScript puro.

Diseñada con una arquitectura modular de alto rendimiento, precisión numérica de doble punto flotante (IEEE-754) y diseño completamente responsivo para computadoras, tabletas y teléfonos móviles.

---

## 🚀 Características Principales

* **Cero dependencias externas y cero consumo de tokens/APIs**: Funciona sin backend, servidores de inferencia ni conexión obligatoria a internet tras la carga inicial.
* **Álgebra Lineal Numéricamente Estable**: Solución de regresión lineal múltiple mediante **Descomposición QR por Transformaciones de Householder** ($\mathcal{O}(\kappa)$).
* **Acumulación de Un Solo Paso**: Algoritmo de **Welford** para el cálculo exacto de momentos centrales (media, varianza, asimetría y curtosis).
* **Gráficas Vectoriales en Canvas HiDPI / Retina**: Renderizado de alta resolución adaptado dinámicamente al `devicePixelRatio` del dispositivo.
* **Diseño Responsivo Multi-Dispositivo**:
  * *Escritorio*: Vista clásica dividida (Hoja de datos y Ventana de sesión).
  * *Móvil / Tablet*: Pestañas de cambio rápido y cuadros modales apilables.
* **Dataset Maestro Pre-cargado**: Conjunto de datos integrado para validar todas las pruebas y procedimientos estadísticos con un solo clic.

---

## 📊 Módulos Estadísticos Incluidos

1. **Estadísticas Descriptivas**: Tamaño muestral ($N, N^*$), media, error estándar, desviación estándar, varianza, coeficiente de variación ($CV$), cuantiles ($Mín, Q_1, Mediana, Q_3, Máx, IQR$), asimetría y curtosis.
2. **Pruebas de Hipótesis**:
   * Prueba $t$ de una muestra ($H_0: \mu = \mu_0$).
   * Prueba $t$ de dos muestras independientes (con y sin varianzas iguales).
   * Prueba de normalidad de **Anderson-Darling** ($A^2$, $A^{*2}$ y aproximación de Stephens para el valor $p$).
3. **Modelado y ANOVA**:
   * **Regresión Lineal Simple y Múltiple** con descomposición QR, tabla ANOVA y significancia de coeficientes.
   * **ANOVA de un solo factor (One-Way)** con tabla de análisis de varianza y $R^2$.
4. **Control Estadístico de Procesos (SPC) y Calidad**:
   * Gráfica de control $\bar{X}-R$ con constantes estándar ($A_2, D_3, D_4$).
   * Gráfica de control $I-MR$ (Valores individuales y rango móvil).
   * **Análisis de Capacidad del Proceso (Normal)**: Índices potenciales ($C_p, C_{pk}, C_{pl}, C_{pu}$), índices de rendimiento general ($P_p, P_{pk}$) y límites de especificación (LIE / LSE).
5. **Gráficas Estadísticas**:
   * Histograma con curva normal ajustada.
   * Gráfica de probabilidad normal ($Q-Q\text{ Plot}$).
   * Diagrama de caja (*Boxplot*).
   * Diagrama de dispersión bivariado.
   * Diagrama de Pareto con regla 80/20.
6. **Herramientas de Cálculo**:
   * Generador de números aleatorios (Normal, Uniforme, Exponencial).
   * Calculadora de fórmulas entre columnas.
   * Importación y exportación de archivos CSV / TSV.

---

## 🛠️ Estructura del Repositorio

```text
├── index.html       # Aplicación web completa (HTML5 + CSS3 + JS puro)
├── README.md        # Documentación técnica y guía de uso
└── LICENSE          # Licencia de código abierto (MIT)
```

---

## 🌐 Despliegue Inmediato en GitHub Pages

Para publicar la aplicación de forma gratuita y accesible desde cualquier navegador:

1. Crea un nuevo repositorio en GitHub (ejemplo: `software-estadistico-web`).
2. Sube el archivo `index.html` a la rama `main`.
3. Ve a **Settings** > **Pages** en tu repositorio.
4. En **Build and deployment** > **Source**, selecciona `Deploy from a branch` y elige la rama `main` / `root`.
5. Haz clic en **Save**. En pocos segundos, la aplicación estará disponible en:
   ```text
   https://<tu-usuario>.github.io/software-estadistico-web/
   ```

---

## 💻 Ejecución Local

No requiere instalación de Node.js, servidores locales ni librerías:
1. Clona el repositorio:
   ```bash
   git clone https://github.com/<tu-usuario>/software-estadistico-web.git
   ```
2. Abre `index.html` en cualquier navegador web moderno (Google Chrome, Firefox, Safari o Microsoft Edge).

---

## 📄 Licencia

Este proyecto se distribuye bajo la licencia MIT. Consulta el archivo `LICENSE` para más detalles.
