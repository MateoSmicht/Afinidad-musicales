# 🎵 Musical Affinity Calculator

> Aplicación de escritorio en **Java** diseñada para analizar y calcular el grado de compatibilidad musical entre diferentes usuarios basándose en sus historiales y preferencias.

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Data Structures](https://img.shields.io/badge/Data%20Structures-Graphs%20%26%20Sets-blue?style=for-the-badge)
![Swing](https://img.shields.io/badge/GUI-Swing-green?style=for-the-badge)

## 📋 Descripción

Este proyecto fue desarrollado en el marco de la materia **Programación III** de la Licenciatura en Sistemas (UNGS). El objetivo principal es modelar una red de usuarios y preferencias musicales para aplicar algoritmos que cuantifiquen cuán "cercanos" son dos perfiles.

El sistema permite la gestión de usuarios, carga de canciones/géneros y la ejecución de un motor de recomendación que sugiere nuevos contactos o canciones basándose en la similitud de gustos (Afinidad).

## 🚀 Funcionalidades Principales

* **Gestión de Perfiles:** Altas, bajas y modificaciones de usuarios y sus bibliotecas musicales.
* **Cálculo de Afinidad:** Algoritmo que compara listas de reproducción para devolver un porcentaje de compatibilidad.
* **Recomendaciones:** Sugerencia de canciones que escuchan usuarios con alta afinidad al perfil consultado.
* **Reportes Estadísticos:** Visualización de los géneros más populares o los usuarios más activos.

## 🧠 Lógica y Algoritmos

El núcleo del proyecto reside en la comparación eficiente de conjuntos de datos. Para determinar la afinidad, se implementaron estructuras que optimizan la búsqueda y cruce de información:

1.  **Modelado de Datos:** Se utilizan estructuras no lineales (como Grafos o Mapas Hash) para relacionar `Usuarios` <-> `Canciones`.
2.  **Algoritmo de Similitud:** Se aplica lógica de Teoría de Conjuntos (Intersección vs. Unión) para calcular coeficientes de coincidencia.
🛠️ Tecnologías Utilizadas
Lenguaje: Java SE.

Interfaz Gráfica: Java Swing.

Persistencia: Manejo de archivos / Estructuras en memoria.

Herramientas: JUnit (para pruebas unitarias), Git.

📸 Capturas de Pantalla
<img width="784" height="589" alt="Captura2" src="https://github.com/user-attachments/assets/c0c2b2d5-03fc-46de-b065-4ba342e3f236" />

<img width="779" height="596" alt="Captura" src="https://github.com/user-attachments/assets/92cb265e-bea5-41ea-86e4-4e5a779e73c9" />

👤 Autor
Mateo Damian Smicht

LinkedIn: www.linkedin.com/in/mateosmicht

Email: mateosmicht13@gmail.com
