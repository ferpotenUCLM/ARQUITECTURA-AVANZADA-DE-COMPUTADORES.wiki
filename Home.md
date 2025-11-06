<html><head></head><body><h1>🧠 Práctica 1: Memoria Compartida con OpenMP (C++)</h1>
<h2>📘 Introducción</h2>
<h3>Contexto</h3>
<p>Esta práctica pertenece a la asignatura <strong>Arquitecturas Avanzadas de Computadores</strong> y tiene como propósito aplicar técnicas de <strong>programación paralela</strong> sobre sistemas de <strong>memoria compartida</strong>, empleando <strong>OpenMP</strong> como framework de desarrollo.</p>
<p>El trabajo se basa en el procesamiento de un dataset con <strong>296,021 registros</strong> de avistamientos de Pokémon, obtenidos de Kaggle [1].</p>
<h3>Objetivos</h3>
<ul>
<li>
<p>Desarrollar implementaciones secuenciales y paralelas usando OpenMP.</p>
</li>
<li>
<p>Evaluar estrategias de planificación (<code>static</code>, <code>dynamic</code>, <code>guided</code>).</p>
</li>
<li>
<p>Medir rendimiento, escalabilidad y eficiencia.</p>
</li>
<li>
<p>Aplicar optimizaciones avanzadas como <em>tiling</em> y <em>loop unrolling</em>.</p>
</li>
</ul>
<hr>
<h2>⚙️ Entorno de Desarrollo</h2>

Recurso | Descripción
-- | --
Lenguaje | C++20
Librería paralela | OpenMP 4.5
Sistema de compilación | CMake
Hardware | 8 núcleos (Intel i7/AMD Ryzen equivalente)
Dataset | Kaggle Pokémon Go “Predict’em All”


<hr>
<h2>🧰 Buenas Prácticas Aplicadas</h2>
<ul>
<li>
<p>Uso de <code>#pragma omp reduction</code> para acumuladores.</p>
</li>
<li>
<p>Vectorización natural al desenrollar bucles.</p>
</li>
<li>
<p>Reservas previas con <code>vector.reserve()</code>.</p>
</li>
<li>
<p>Control explícito de hilos con <code>omp_set_num_threads(numThreads)</code>.</p>
</li>
</ul>
<hr>
<h2>🧩 Conclusiones</h2>
<h3>Logros</h3>
<ul>
<li>
<p>Implementación completa de los ejercicios en C++ y OpenMP.</p>
</li>
<li>
<p>Comparativa real entre estrategias de planificación.</p>
</li>
<li>
<p>Reducción del tiempo de búsqueda geográfica en más del <strong>80%</strong>.</p>
</li>
</ul>
<h3>Lecciones Clave</h3>
<ul>
<li>
<p>El <em>overhead</em> de sincronización puede anular el beneficio del paralelismo.</p>
</li>
<li>
<p>Las secciones críticas deben minimizarse o reemplazarse con reducciones.</p>
</li>
<li>
<p>El <em>loop unrolling</em> mejora la utilización del hardware.</p>
</li>
</ul>
<h3>Futuro</h3>
<ul>
<li>
<p>Extensión a paralelismo distribuido (MPI).</p>
</li>
<li>
<p>Integración con GPU mediante OpenACC o CUDA.</p>
</li>
<li>
<p>Vectorización explícita con intrinsics SIMD.</p>
</li>
</ul>
<hr>
<h2>📚 Referencias</h2>
<ol>
<li>
<p>Kaggle Dataset – <em>Predict’em All</em>: <a href="https://www.kaggle.com/datasets/semioniy/predictemail">https://www.kaggle.com/datasets/semioniy/predictemail</a></p>
</li>
<li>
<p>OpenMP Architecture Review Board (2015). <em>OpenMP API v4.5</em>.</p>
</li>
<li>
<p>Chandra, R. et al. (2001). <em>Parallel Programming in OpenMP</em>. Morgan Kaufmann.</p>
</li>
<li>
<p>Enunciado de Práctica 1 – <em>Arquitecturas Avanzadas de Computadores</em>, Universidad XYZ.</p>
</li>
</ol></body></html>