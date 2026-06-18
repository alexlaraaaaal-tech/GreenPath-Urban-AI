# GreenPath: AI-Powered Urban Micro-Mobility Optimizer

Building AI course project

## Summary
GreenPath es una solución basada en inteligencia artificial diseñada para optimizar las rutas de micro-movilidad urbana (bicicletas y patinetes eléctricos) en tiempo real. El sistema predice la demanda de vehículos en diferentes puntos de la ciudad, sugiere rutas seguras basadas en la infraestructura ciclista y optimiza la distribución de las flotas para reducir la huella de carbono urbana.

## Background
El crecimiento de la micro-movilidad ha generado nuevos desafíos en las ciudades inteligentes:
* **Desequilibrio de flotas:** Hay zonas con exceso de vehículos y otras completamente desabastecidas.
* **Seguridad vial:** Los usuarios suelen transitar por vías de alta velocidad debido a la falta de información sobre ciclovías seguras.
* **Impacto ambiental ineficiente:** Las furgonetas que redistribuyen los patinetes generan tráfico y emisiones si no siguen rutas optimizadas.

Este proyecto aborda directamente los Objetivos de Desarrollo Sostenible (ODS) de ciudades sostenibles y acción por el clima, ayudando a que el transporte limpio sea la opción más eficiente y segura.

## Data sources and AI methods
El modelo se nutre de tres fuentes principales de datos abiertos:
1. **Datos de uso en tiempo real (General Bikeshare Feed Specification - GBFS):** Coordenadas, disponibilidad e historial de viajes.
2. **OpenStreetMap (OSM):** Información detallada sobre carriles bici, estado del pavimento y topografía.
3. **Datos meteorológicos locales:** Para ajustar la predicción de demanda según el clima.

### Métodos de IA utilizados:
* **Predicción de Demanda:** Redes Neuronales Recurrentes (LSTM) y algoritmos de regresión (XGBoost) para predecir cuántos vehículos se necesitarán en cada estación con 2 horas de antelación.
* **Optimización de Rutas:** Algoritmos de aprendizaje por refuerzo combinados con variaciones del problema del viajante (A* modificado) para calcular trayectorias óptimas de redistribución de flota y rutas de usuarios seguros.

```python
# Ejemplo conceptual del cálculo de optimización de distribución
import numpy as np

def predict_demand(station_history, weather_factor):
    """Predicción simple de demanda basada en peso histórico y clima"""
    base_demand = np.mean(station_history)
    return float(base_demand * weather_factor)

# Simulación de estaciones: [historial de viajes], factor climático (1.2 = buen tiempo)
demand_station_A = predict_demand([12, 15, 14, 18, 22], 1.2)
print(f"Demanda estimada para la Estación A: {demand_station_A:.2f} vehículos")
