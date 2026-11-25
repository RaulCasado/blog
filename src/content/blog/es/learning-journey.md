---
title: "Mi sprint de autoaprendizaje: lo que me enseñaron siete semanas de Kaggle, CS50 y React"
description: "Una retrospectiva de un periodo intensivo de autoaprendizaje: machine learning en Kaggle, fundamentos de Python con CS50, construir un proyecto de React desde cero y las lecciones difíciles sobre alcance, arquitectura y herramientas por el camino."
pubDate: "2025-09-15"
heroImage: '../../../assets/blog/weekly/blog-meta.jpg'
heroImageAlt: 'Un espacio de trabajo que representa semanas de aprendizaje y desarrollo continuo'
tags: ['career', 'python', 'web_development']
lang: 'es'
---

Durante un tramo de finales del verano de 2025 llevé un diario semanal de lo que iba aprendiendo. Ahora he juntado aquellas notas en una sola retrospectiva: leer el arco completo de una vez tiene más sentido que siete entradas sueltas. Esto es lo que de verdad me enseñaron esas semanas.

## Machine learning, a fondo, en Kaggle

En Kaggle seguí los itinerarios en orden, sin ir saltando de uno a otro. El orden importaba:

- **ML intermedio**: pipelines para no ensuciar los flujos, validación cruzada para evaluar de verdad, XGBoost como caballo de batalla con datos estructurados y el **data leakage**, ese bug que te infla las métricas en silencio hasta que producción te pone en tu sitio.
- **Visualización de datos** con Seaborn: barplots, heatmaps, scatter/regplots y distribuciones. Aprendí a *mirar* los datos antes de ponerme a modelarlos.
- **Feature engineering**: codificar categóricas, juntar columnas para dar más contexto, información mutua para elegir las variables más informativas y PCA para la dimensionalidad. La lección se repetía: una buena feature suele ganarle a un modelo más sofisticado.
- **Deep learning** con TensorFlow/Keras: de una sola neurona a la clasificación binaria.
- **Visión por computador**: redes convolucionales de principio a fin. Convolución y ReLU, max pooling, stride/padding, convnets propias y data augmentation. Aquí aprendí paciencia: algunos ejercicios pedían 50 épocas a unos 6 minutos cada una. Esperar horas por una sola ejecución te hace respetar el cómputo.
- **Series temporales**: ARIMA/LSTM y una prudencia sana con activos ruidosos como las criptomonedas. También escalado frente a normalización y el oficio poco glamuroso de limpiar datos.

## Fundamentos de Python con CS50

En paralelo terminé el **CS50's Introduction to Programming with Python** de Harvard: funciones, condicionales, bucles y excepciones, tests unitarios, entrada/salida de archivos, expresiones regulares y POO. Las regex fueron el módulo que más me costó. Son útiles, pero depurarlas es un dolor, y me recordaron que la herramienta más ingeniosa no siempre es la más legible.

## La lección más valiosa: el alcance gana a la complejidad

Para el proyecto final de CS50 construí el Juego de la Vida de Conway con una arquitectura MVC completa y una interfaz en Tkinter. Estaba orgulloso... hasta que la comunidad me señaló que estaba **sobreingenierizado** para lo que pedía el curso. Escoció después de todo el trabajo, pero fue la lección más útil del periodo: entender el *alcance* de un problema importa tanto como saber programarlo. Dejé el proyecto en GitHub y construí algo más ajustado a la tarea real.

## Construyendo ProjectOrganizer: de las features a los cimientos

El hilo principal de estas semanas fue un proyecto personal: una app para centralizar proyectos, tareas, registros diarios, ideas y recursos. Ahí es donde el aprendizaje se volvió real.

- **Decisiones de arquitectura desde el principio**: React Router para la navegación, `localStorage` como primera capa de datos y una única fuente de verdad para el estado.
- **Un refactor grande**: un componente `ProjectDetail` se había convertido en un monolito con más de 20 imports y prop drilling por todas partes. Metí la Context API de React para quitarme el prop drilling de encima, saqué lógica a hooks y servicios (`useSwal`, una clase `DateUtils`) y usé barrel exports para domar los imports. La forma funcional de actualizar el estado (`setState(prev => …)`) arregló sin ruido toda una clase de race conditions.
- **Herramientas y disciplina**: Husky + Commitlint + Prettier + lint-staged para estandarizar commits y formato. Dieciocho commits en una semana, pero el código quedó mucho más mantenible.

## Y el blog que estás leyendo

Parte de esas semanas fueron a parar a esta web: migrarla y refactorizarla en Astro, y añadir la búsqueda y el filtrado por tags para que siga siendo navegable cuando crezcan los posts. Construir tus propias herramientas es una de las mejores formas de aprender: notas cada aspereza en tus propias manos.

## A qué se redujo todo

Mirando atrás, los temas técnicos importan menos que los hábitos que me dejaron: estudiar con estructura, terminar lo que empiezo, pedir feedback aunque duela y cuidar los cimientos de un proyecto, no solo las features. Esa mentalidad es la que me llevé al trabajo profesional, y la razón por la que sigo escribiendo aquí.

Un año después volví sobre estas semanas con otra pregunta: ¿todo esto me enseñó algo o solo me hizo sentir productivo? La respuesta, con 347 fuentes y un tutor socrático de por medio, está en [Learn-maxxing: 46 documentos para descubrir que el problema no era el método](/es/blog/learn-maxxing-46-documentos).
