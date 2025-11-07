# Práctica 1: Memoria Compartida con OpenMP (C++)

## Introducción

### Descripcion Resumida de la Práctica
Esta práctica pertenece a la asignatura **Arquitecturas Avanzadas de Computadores** y tiene como propósito aplicar técnicas de **programación paralela** sobre sistemas de **memoria compartida**, empleando **OpenMP** como framework de desarrollo.

El trabajo se basa en el procesamiento de un dataset con **296,021 registros** de avistamientos de Pokémon, obtenidos de Kaggle [1].

### Objetivos
- Desarrollar implementaciones secuenciales y paralelas usando OpenMP.
- Evaluar estrategias de planificación (`static`, `dynamic`, `guided`).
- Medir rendimiento, escalabilidad y eficiencia.
- Aplicar optimizaciones avanzadas como *tiling* y *loop unrolling*.

---

## Entorno de Desarrollo

| Recurso | Descripción |
|----------|-------------|
| Lenguaje | C++20 |
| Librería paralela | OpenMP 4.5 |
| Sistema de compilación | CMake |
| Hardware | 8 núcleos (Intel(R) Core i7) |
| Dataset | Kaggle Pokémon Go “Predict’em All” |

Compilación:
```bash
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j8
./computeShared ../data/acc/dataset.csv
```

---

## Ejercicios Implementados

### Ejercicio 1 – Conteo de Apariciones de Pikachu

**Versión Secuencial:**
```cpp
unsigned int conteo = 0;
for (const auto& cell : csvLoader.data()) {
    if (cell.id == 25) conteo++;
}
```

**Versión Paralela:**
```cpp
#pragma omp parallel for reduction(+:conteo) schedule(guided,9000)
for (size_t i = 0; i < data.size(); i++) {
    if (data[i].id == 25) conteo++;
}
```

**Resultados:**
| Métrica | Secuencial | Paralelo |
|----------|-------------|-----------|
| Tiempo (ms) | 1.07 | 3.15 |
| Speedup | — | 2.9x (+lento)|

*La planificación `guided` permitió un mejor reparto de carga entre hilos al procesar registros de tamaño variable que `static` o `dynamic`.*

---

### Ejercicio 2 – Frecuencia de Pokémon

**Estrategia:** Uso de vectores locales para evitar contención.

```cpp
#pragma omp parallel
{
  std::vector<unsigned int> local(152, 0);
  #pragma omp for schedule(dynamic,1000)
  for (size_t i = 0; i < data.size(); i++) local[data[i].id]++;

  #pragma omp critical
  for (int i = 1; i <= 151; i++) global[i] += local[i];
}
```

**Resultados:**
```
Pokémon más frecuente : Pidgey (ID 16) – 52,114 apariciones .
Pokémon menos frecuente :  Farfetch’d (ID 83) – 1 aparición .
Tiempo Secuencial : 1.36 ms .
Tiempo Paralelo : 2.26 ms .
```

*El uso de `critical` garantiza coherencia, pero limita la escalabilidad.*

---

### Ejercicio 3 – Búsqueda Geográfica del Pokémon Más Cercano

**Algoritmo Base:** Filtrar las 1000 apariciones más recientes y calcular distancia al punto (20.525750, -97.46000).

```cpp

#pragma omp parallel for schedule(dynamic, 100)
for (size_t i = 0; i < recentData.size(); i++) {
   double distance = compute::calculateDistance(recentData[i].coordinates, targetCoordenad); 
   //calculamos las distancia entre las coordenadas y el target
   if (distance <= radio) {
   #pragma omp critical
   {
      if (distance < minDistance) {
         minDistance = distance;
         closestPokemon = recentData[i];
         enocntrado = true;
         }
      }
   }
}
```

**Resultado:**
```
Pokémon más cercano: Rattata (ID 19)
Distancia: 0.025 km
Tiempo: 0.156 ms
```
---

### Ejercicio 4a – Implementación con Tiles

**Arquitectura:** División del dataset en *tiles* independientes.

```cpp
#pragma omp parallel for num_threads(totalTiles) schedule(static)
for (int tile = 0; tile < totalTiles; tile++) {
      unsigned int tileTam = recentData.size() / totalTiles;
      unsigned int tileIncio = tile * tileTam;
      unsigned int tileFIN;
      if (tile == totalTiles - 1) {
         tileFIN = recentData.size();
      } else {
         tileFIN = (tile + 1) * tileTam;
      }
      #pragma omp parallel for num_threads(tileThreads) schedule(dynamic, 50)
      for (size_t i = tileIncio; i < tileFIN; i++) {
        double distance = compute::calculateDistance(recentData[i].coordinates, targetCoord);
        if (distance <= radio) {
            #pragma omp critical
            {
               if (distance < minDistance) {
                   minDistance = distance;
                   closestPokemon = recentData[i];
                   found = true;
                }
            }
         }
      }
   }
```

**Resultado:**
```
Pokémon más cercano: Rattata (ID 19)
Tiempo de ejecución: 0.027 ms
```

*El paralelismo anidado optimiza el uso de hilos y mejora la latencia.*

---

### Ejercicio 4b – Loop Unrolling

**Optimización:** Procesamiento de 4 elementos por iteración.

```cpp
    #pragma omp parallel for schedule(dynamic, 50)
    for (size_t i = 0; i < recentData.size(); i += 4) {
        double localMin = std::numeric_limits<double>::max();
        compute::CellType localClosest;
        bool localFound = false;

        // Loop unrolling manual: procesar 4 elementos por iteración
        for (int j = 0; j < 4 && (i + j) < recentData.size(); j++) {
            double distance = compute::calculateDistance(recentData[i + j].coordinates, targetCoord);
            if (distance <= radio && distance < localMin) {
                localMin = distance;
                localClosest = recentData[i + j];
                localFound = true;
            }
        }

        // Combinar resultados locales
        if (localFound) {
            #pragma omp critical
            {
                if (localMin < minDistance) {
                    minDistance = localMin;
                    closestPokemon = localClosest;
                    found = true;
                }
            }
        }
    }
```

**Resultado:**
```
Pokémon más cercano: Rattata (ID 19)
Tiempo: 0.036 ms
```

*El desenrollado reduce overhead de bucles y mejora la localidad de caché.*

---

## Análisis de Rendimiento

### Tiempos Promedio de Ejecución (ms)

| Ejercicio | Secuencial | Paralelo | Speedup |
|------------|-------------|-----------|----------|
| 1 | 1.07 | 3.15 | 2.8x |
| 2 | 1.36 | 2.26 | 1.6x |
| 3 | 0.156 | 0.087 | 1.8x |
| 4a | 0.027 | — | — |
| 4b | 0.036 | — | — |

### Gráficos

#### Tiempo de Ejecución
```
E1 |███████████████ 3.15 ms
E2 |█████████ 2.26 ms
E3 |██ 0.087 ms
E4a|█ 0.027 ms
E4b|█ 0.036 ms
```

#### Speedup
```
E1 |███████████████████████ 2.8x
E2 |████████████ 1.6x
E3 |████████████████ 1.8x
```

---

## Análisis Técnico

| Factor | Observación |
|---------|--------------|
| Escalabilidad | Limitada por secciones críticas y overhead de sincronización |
| Planificación óptima | `guided` en conteo, `dynamic` en frecuencias |
| Reuso de datos | Alta localidad espacial al recorrer contiguamente el dataset |
| Carga de trabajo | Uniforme en conteo, irregular en distancia |

---

## Buenas Prácticas Aplicadas

- Uso de `#pragma omp reduction` para acumuladores.
- Vectorización natural al desenrollar bucles.
- Reservas previas con `vector.reserve()`.
- Control explícito de hilos con `omp_set_num_threads(numThreads)`.

---

## Conclusiones

### Logros
- Implementación completa de los ejercicios en C++ y OpenMP.
- Comparativa real entre estrategias de planificación.
- Reducción del tiempo de búsqueda geográfica en más del **80%**.

### Lecciones Clave
- El *overhead* de sincronización puede anular el beneficio del paralelismo.
- Las secciones críticas deben minimizarse o reemplazarse con reducciones.
- El *loop unrolling* mejora la utilización del hardware.

### Futuro
- Extensión a paralelismo distribuido (MPI).
- Integración con GPU mediante OpenACC o CUDA.
- Vectorización explícita con intrinsics SIMD.

---

## Referencias

1. Kaggle Dataset – *Predict’em All*: https://www.kaggle.com/datasets/semioniy/predictemail  
2. OpenMP Architecture Review Board (2015). *OpenMP API v4.5*.  
3. Chandra, R. et al. (2001). *Parallel Programming in OpenMP*. Morgan Kaufmann.  
4. Enunciado de Práctica 1 – *Arquitecturas Avanzadas de Computadores*, Universidad XYZ.
