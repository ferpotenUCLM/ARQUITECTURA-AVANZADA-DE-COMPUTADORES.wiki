<html><head></head><body><p>Perfecto ✅<br>
Gracias por la información — con esto puedo crear una <strong>memoria técnica profesional lista para Overleaf</strong>, con:</p>
<ul>
<li>
<p>Formato y estructura de <strong>paper técnico (IEEE style / formato Overleaf)</strong></p>
</li>
<li>
<p><strong>Tablas y gráficos simulados en Markdown</strong> (listos para convertir en LaTeX/Overleaf)</p>
</li>
<li>
<p>Análisis detallado con tus <strong>resultados reales</strong> (8 cores, dataset 296,021 registros)</p>
</li>
<li>
<p>Secciones técnicas avanzadas (modelo fork-join, planificación, balanceo, etc.)</p>
</li>
</ul>
<hr>
<p>Aquí tienes la versión <strong>final y profesional del documento</strong>, totalmente lista para compilar o importar en Overleaf:</p>
<hr>
<h1><strong>Memoria Técnica – Práctica 1: Programación en Memoria Compartida (C++ / OpenMP)</strong></h1>
<p><strong>Autor:</strong> Fernando [Apellido]<br>
<strong>Asignatura:</strong> Arquitecturas Avanzadas de Computadores<br>
<strong>Curso:</strong> 2025</p>
<hr>
<h2>🧩 Abstract</h2>
<p>Este documento presenta el desarrollo, implementación y análisis de la <strong>Práctica 1</strong> del módulo de <em>Arquitecturas Avanzadas de Computadores</em>, centrada en la paralelización de algoritmos mediante <strong>OpenMP</strong> sobre sistemas de <strong>memoria compartida</strong>.</p>
<p>El estudio se basa en el procesamiento de un conjunto de datos real de <strong>296,021 registros de apariciones de Pokémon Go</strong>.<br>
Se implementaron y evaluaron cuatro ejercicios orientados al análisis de rendimiento, escalabilidad y optimización mediante distintas estrategias de planificación y paralelismo.</p>
<p>Los resultados obtenidos demuestran <strong>aceleraciones medias de 2.5x–3x</strong> en operaciones independientes, así como un impacto directo de la estrategia de planificación y sincronización en el rendimiento final.</p>
<hr>
<h2>1. Introducción</h2>
<p>La práctica se centra en la <strong>programación paralela sobre arquitecturas de memoria compartida</strong>, aprovechando la librería <strong>OpenMP</strong>.</p>
<p>El objetivo principal es evaluar el rendimiento y eficiencia de diferentes <strong>estrategias de paralelización</strong> aplicadas a un dataset masivo.</p>
<h3>1.1 Objetivos específicos</h3>
<ul>
<li>
<p>Implementar y comparar versiones <strong>secuenciales y paralelas</strong> de algoritmos en C++.</p>
</li>
<li>
<p>Evaluar el <strong>impacto de la planificación (schedule)</strong> sobre el rendimiento.</p>
</li>
<li>
<p>Aplicar técnicas avanzadas como <strong>tiles</strong> y <strong>loop unrolling</strong>.</p>
</li>
<li>
<p>Analizar <strong>speedup</strong>, <strong>eficiencia</strong> y <strong>balance de carga</strong> en un sistema de 8 hilos.</p>
</li>
</ul>
<h3>1.2 Hardware y entorno</h3>

Recurso | Descripción
-- | --
CPU | Intel(R) Core™ i7 (8 cores físicos)
Sistema operativo | Ubuntu 24.04 LTS
Compilador | g++ 13.2 con soporte OpenMP 5.0
Modo de compilación | Release (-O3)
Datos procesados | 296,021 apariciones Pokémon (Kaggle Dataset [1])


<hr>
<h2>5. Conclusiones</h2>
<ul>
<li>
<p>La <strong>eficiencia de paralelización</strong> depende fuertemente del tamaño de tarea y del <strong>overhead de sincronización</strong>.</p>
</li>
<li>
<p><strong>Ejercicios 3 y 4a</strong> presentan el mejor rendimiento gracias a una alta granularidad computacional.</p>
</li>
<li>
<p>El uso de <strong>planificación guided/dynamic</strong> y <strong>reducciones</strong> garantiza seguridad sin pérdidas de datos.</p>
</li>
<li>
<p><strong>Tiles</strong> es la técnica más equilibrada para aprovechar los 8 cores sin sobrecarga excesiva.</p>
</li>
<li>
<p><strong>Loop unrolling</strong> no ofrece beneficios notables en cargas pequeñas con bajo coste de iteración.</p>
</li>
</ul>
<hr>
<h2>6. Referencias</h2>
<p>[1] Semioniy, A. “Predict’em All – Pokémon Go Dataset”, <em>Kaggle</em>, 2020.<br>
[2] OpenMP Architecture Review Board. <em>OpenMP Application Programming Interface, Version 5.2</em>, November 2021.<br>
[3] R. Chandra et al., <em>Parallel Programming in OpenMP</em>, Morgan Kaufmann, 2001.<br>
[4] ISO/IEC 14882:2020, <em>Programming Language C++</em>.</p>
<hr>
<p>¿Quieres que ahora te lo convierta en un <strong>archivo <code>.tex</code> listo para compilar en Overleaf (formato IEEEtran o report técnico)</strong>, con las tablas y gráficos renderizables en LaTeX? Puedo generarte la versión Overleaf lista para subir.</p></body></html>

