<div align="center">

# Optimización de Agendas Médicas con Sobrecupo Controlado

### Estudio computacional comparativo de heurísticas y metaheurísticas de trayectoria bajo incertidumbre simulada

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-2.4-013243?logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.2-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Contexto](https://img.shields.io/badge/Contexto-Acad%C3%A9mico-6f42c1)

</div>

---

## Resumen ejecutivo

La inasistencia de pacientes genera capacidad ociosa, mientras que el sobrecupo indiscriminado incrementa la espera y las horas extra. Este proyecto modela la agenda semanal de un médico como un problema de **optimización combinatoria con evaluación basada en simulación**, y determina conjuntamente el sobrecupo y la reserva para urgencias en cada franja horaria.

Con un presupuesto de 3 000 evaluaciones por corrida, el **recocido simulado** obtuvo un costo medio de **66.74**, una reducción del **13.8 %** respecto a la heurística *greedy* (77.42), y superó a la búsqueda local en **10 de 10 semillas**.

## Pregunta de investigación e hipótesis

> **Pregunta.** Con el mismo presupuesto de evaluaciones, ¿un método de trayectoria como el recocido simulado consigue una agenda de menor costo que los métodos básicos?

> **Hipótesis.** El recocido simulado logra menor costo y menor variabilidad que la búsqueda aleatoria, la heurística *greedy* y la búsqueda local.

## Formulación matemática

El horizonte comprende **5 días × 8 franjas de una hora**, con capacidad nominal de **4 turnos por franja**.

**Variables de decisión**

| Variable | Dominio | Descripción |
|:--|:--|:--|
| $s_{df}$ | $\{0,1,2\}$ | Sobrecupo en el día $d$, franja $f$ |
| $r_{df}$ | $\{0,1,2\}$ | Turnos reservados para urgencias |

**Restricciones**

$$0 \le s_{df} \le 2, \qquad 0 \le r_{df} \le 2, \qquad \sum_{f} s_{df} \le 6 \quad \forall d$$

**Pacientes agendados**

$$a_{df} = \min\left(D_{df},\; 4 - r_{df} + s_{df}\right)$$

**Función objetivo**

$$\min Z = 1.0\,U + 0.6\,E[V] + 0.4\,E[W] + 1.5\,E[H]$$

| Término | Componente | Peso |
|:--|:--|--:|
| $U$ | Solicitudes sin turno | 1.0 |
| $E[V]$ | Capacidad vacía | 0.6 |
| $E[W]$ | Espera (cola transferida a la franja siguiente) | 0.4 |
| $E[H]$ | Horas extra (cola remanente al cierre del día) | 1.5 |

La esperanza se estima sobre **200 escenarios fijos** (números aleatorios comunes), por lo que la función objetivo es determinista para una instancia dada. Los pesos constituyen un supuesto de modelado.

El espacio de búsqueda tiene una cota superior de $9^{40} \approx 1.5 \times 10^{38}$ combinaciones, lo que hace inviable la enumeración exhaustiva.

## Arquitectura del experimento

```mermaid
flowchart LR
    A[Generación de instancias] --> B[Simulación de escenarios]
    B --> C[Evaluador con control de factibilidad y presupuesto]
    C --> D[Ajuste de parámetros<br/>instancia de ajuste]
    D --> E[Experimento comparativo<br/>instancia de evaluación]
    E --> F[Métricas, convergencia y agenda resultante]
```

## Métodos evaluados

| Método | Categoría | Estrategia |
|:--|:--|:--|
| Búsqueda aleatoria | Línea base | Muestreo de soluciones factibles |
| *Greedy* | Línea base constructiva | Reserva según urgencias esperadas y sobrecupo según inasistencia no compensada |
| Búsqueda local | Mejora iterativa | Primera mejora con reinicio aleatorio; parte del *greedy* |
| Recocido simulado | Metaheurística de trayectoria | Criterio de aceptación $e^{-\Delta/T}$ y enfriamiento geométrico $T \leftarrow \alpha T$; parte del *greedy* |

**Vecindario:** perturbaciones de ±1 en $s$ o $r$, e intercambio de sobrecupo entre franjas de un mismo día.

## Protocolo experimental

| Elemento | Especificación |
|:--|:--|
| Instancia de ajuste | Semilla 7 |
| Instancia de evaluación | Semilla 2026 |
| Escenarios por instancia | 200 (semilla 99) |
| Rejilla de ajuste | $T_0 \in \{0.5, 1, 2\}$, $\alpha \in \{0.998, 0.999\}$ |
| Semillas de ajuste | 101–105 |
| Semillas de evaluación | 1–10 |
| Presupuesto | 3 000 evaluaciones por corrida (*greedy*: 1) |
| Configuración seleccionada | $T_0 = 0.5$, $\alpha = 0.998$ |

### Modelo de datos sintéticos

| Parámetro | Generación |
|:--|:--|
| Demanda $D_{df}$ | Distribución de Poisson con mayor intensidad en la mañana y los lunes |
| Probabilidad de inasistencia | Perfil base por hora (18 %–32 %) con ruido normal |
| Tasa de urgencias | Uniforme entre 0.2 y 1.2 por franja |

## Resultados

| Método | Media de $Z$ | Desv. estándar | Mejor | Peor | Mejora vs. *greedy* |
|:--|--:|--:|--:|--:|--:|
| **Recocido simulado** | **66.741** | **0.058** | **66.672** | **66.832** | **13.79 %** |
| Búsqueda local | 67.639 | 0.342 | 66.908 | 68.152 | 12.63 % |
| *Greedy* | 77.415 | — | 77.415 | 77.415 | 0.00 % |
| Búsqueda aleatoria | 78.558 | 1.384 | 75.982 | 80.261 | −1.48 % |

### Análisis de compromisos

| Agenda | Sin turno | Vacíos | Espera | Horas extra | $Z$ |
|:--|--:|--:|--:|--:|--:|
| Sin sobrecupo ni reserva | 49 | 29.30 | 23.83 | 2.98 | 80.57 |
| *Greedy* | 46 | 27.00 | 26.45 | 3.09 | 77.42 |
| Búsqueda local (mejor) | 29 | 16.76 | 48.14 | 5.73 | 66.91 |
| Recocido simulado (mejor) | 28 | 16.06 | 50.84 | 5.80 | 66.67 |

La mejora **no es gratuita**: frente al *greedy*, la mejor agenda del recocido reduce los pacientes sin turno y la capacidad vacía, a cambio de aproximadamente el doble de espera y más horas extra.

## Verificación y aseguramiento de calidad

El notebook incorpora **11 pruebas automatizadas**, todas superadas en la ejecución registrada:

- Factibilidad de las soluciones *greedy*, aleatorias y vecinas.
- Rechazo de violaciones a los límites por franja y por día.
- Determinismo de la función objetivo.
- Contraste con cálculos analíticos y efecto marginal del sobrecupo.
- Consistencia de la suma ponderada y del balance de flujo de pacientes.

## Reproducibilidad

```bash
git clone https://github.com/Camxeroth/Citas_Sobrecupos.git
cd Citas_Sobrecupos
pip install numpy pandas matplotlib jupyter
jupyter notebook "Examen_Metaheuristicas_Citas_Sobrecupo (2).ipynb"
```

También puede ejecutarse en Google Colab. Los archivos generados se almacenan en `datos/`:

| Archivo | Contenido |
|:--|:--|
| `instancia_evaluacion.csv` | Instancia reportada |
| `instancia_ajuste.csv` | Instancia de calibración |
| `ajuste_recocido.csv` | Resultados de la rejilla de parámetros |
| `resultados_corridas.csv` | Resultados por método y semilla |

## Limitaciones y amenazas a la validez

- Los datos son **sintéticos**; no se ha validado el modelo con registros clínicos.
- Los resultados corresponden a **una sola instancia de evaluación**.
- Los pesos de la función objetivo no han sido sometidos a análisis de sensibilidad.
- No se incluye una prueba de significancia estadística.
- No se conoce el óptimo global ni una cota inferior.

## Trabajo futuro

- Explorar temperaturas iniciales y factores de enfriamiento menores, dado que la configuración elegida está en el borde de la rejilla.
- Evaluar múltiples instancias y perfiles de demanda.
- Analizar la sensibilidad a los pesos.
- Incorporar pruebas estadísticas no paramétricas.

## Referencias

1. Kirkpatrick, S., Gelatt, C. D., & Vecchi, M. P. (1983). Optimization by simulated annealing. *Science*, 220(4598), 671–680.
2. Glover, F., & Laguna, M. (1997). *Tabu Search*. Kluwer Academic Publishers.

## Autores

**Víctor Acaro · Leandre Luzuriaga · Camilo Morocho**

Examen práctico del primer parcial · Metaheurísticas · Periodo 2026-2S

---

> **Aviso:** proyecto con fines académicos. No constituye un sistema de apoyo a decisiones clínicas validado para producción.
