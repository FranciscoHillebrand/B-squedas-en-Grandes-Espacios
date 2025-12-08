# 🔍 A* Heuristic Comparator: Manhattan vs. Euclídea

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat&logo=python)
![Library](https://img.shields.io/badge/Library-NetworkX-green)
![Library](https://img.shields.io/badge/Library-Matplotlib-orange)
![GUI](https://img.shields.io/badge/GUI-Tkinter-yellow)

Una aplicación gráfica interactiva desarrollada en Python para visualizar y comparar el rendimiento del algoritmo **A* (A-Star)** utilizando dos heurísticas diferentes: **Distancia Manhattan** y **Distancia Euclídea (Línea Recta)**.

La herramienta permite generar grafos aleatorios o definir grafos personalizados para observar paso a paso cómo cada heurística influye en la exploración de nodos y el tiempo de ejecución.

## ✨ Características

* **Visualización en tiempo real:** Animación paso a paso de la búsqueda del camino óptimo en dos gráficos simultáneos.
* **Comparación de Heurísticas:**
    * 🟢 **Manhattan:** $|x_1 - x_2| + |y_1 - y_2|$
    * 🔵 **Euclídea:** $\sqrt{(x_1 - x_2)^2 + (y_1 - y_2)^2}$
* **Métricas de Rendimiento:** Muestra el tiempo de ejecución (en ms) y la cantidad de nodos visitados por cada método.
* **Entrada Flexible:**
    * Generación automática de grafos aleatorios.
    * Entrada manual de nodos (coordenadas) y aristas (conexiones y pesos).
* **Interfaz Gráfica (GUI):** Construida con `Tkinter` e integrada con `Matplotlib`.

## 🚀 Instalación y Requisitos

Para ejecutar este proyecto, necesitas tener instalado Python 3. Asegúrate de instalar las librerías externas necesarias:

```bash
pip install networkx matplotlib
