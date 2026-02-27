# ⚡ Best Fit vs Worst Fit — Simulador de Asignación de Memoria

> Simulador interactivo para comparar los algoritmos **Best Fit** y **Worst Fit** de asignación de memoria en sistemas operativos.

---

## 📋 Descripción

Esta aplicación web permite visualizar y comparar en tiempo real cómo los algoritmos **Best Fit** y **Worst Fit** administran la memoria de un sistema. El usuario puede configurar el tamaño total de la memoria, el número de bloques y los procesos a asignar, y observar de manera animada cómo cada algoritmo distribuye los recursos.

Proyecto desarrollado por: **Equipo alfa buena maravilla onda dinamita escuadrón lobo**

---

## 🚀 Características

- **Comparación lado a lado** de Best Fit y Worst Fit en tiempo real.
- **Visualización animada** de los bloques de memoria (ocupados y libres).
- **Estadísticas automáticas** por algoritmo:
  - Fragmentación total (KB)
  - Memoria asignada (KB)
  - Número de procesos asignados
- **Lista de asignaciones** detallada por proceso y bloque.
- **Configuración flexible**: tamaño de memoria, número de bloques y procesos personalizables.
- **Interfaz futurista** con animaciones, partículas y diseño neón.

---

## 🖥️ Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| HTML5 | Estructura de la página |
| CSS3 | Estilos, animaciones y diseño responsivo |
| JavaScript (Vanilla) | Lógica de los algoritmos y renderizado dinámico |
| Google Fonts | Tipografías Orbitron y Rajdhani |

No requiere frameworks ni dependencias externas (solo conexión para cargar las fuentes de Google).

---

## ⚙️ Cómo usar

1. **Abre** el archivo `index.html` en cualquier navegador moderno.
2. **Configura** los parámetros en el panel superior:
   - *Tamaño Total de Memoria (KB)*: memoria total disponible del sistema.
   - *Número de Bloques*: en cuántos bloques se divide la memoria.
   - *Número de Procesos*: cuántos procesos se intentarán asignar.
3. **Ingresa** el tamaño (en KB) de cada proceso en los campos generados.
4. **Haz clic** en `EJECUTAR SIMULACIÓN`.
5. **Observa** los resultados comparativos en los paneles de Best Fit y Worst Fit.

---

## 🧠 Algoritmos implementados

### Best Fit
Asigna el proceso al bloque libre **más pequeño que sea suficiente** para contenerlo. Minimiza el desperdicio inmediato pero puede generar muchos fragmentos pequeños con el tiempo.

### Worst Fit
Asigna el proceso al bloque libre **más grande disponible**. Deja los residuos más grandes, con la idea de que esos espacios sobrantes aún puedan ser útiles para futuros procesos.

---

## 📁 Estructura del proyecto

```
📦 proyecto
 └── index.html       # Archivo principal (HTML + CSS + JS en un solo archivo)
```

---

## 📸 Vista previa

El simulador muestra:
- Una **barra de memoria** visual con segmentos de color para zonas ocupadas (azul) y libres (gris).
- **Tarjetas de estadísticas** animadas para cada algoritmo.
- **Lista de asignaciones** indicando qué proceso fue a qué bloque.

---

## 📌 Notas

- Los bloques de memoria se generan con tamaños **aleatorios** en cada simulación para mayor variedad.
- Si un proceso no puede ser asignado (no hay bloque con espacio suficiente), simplemente no aparece en la lista de asignaciones.
- El simulador se ejecuta automáticamente con valores por defecto al cargar la página.

---

## 📄 Licencia

Proyecto académico de libre uso con fines educativos.
