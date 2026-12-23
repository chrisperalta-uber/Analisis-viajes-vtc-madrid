Random Forest con datos reales de mis viajes de VTC en Madrid para predecir la rentabilidad. Con solo 9 observaciones de un fin de semana, el modelo aprendió que la relación precio/distancia es clave y clasificó correctamente un viaje de 6 km a 3,90 € como no rentable. El siguiente paso sería ampliar el dataset a cientos de viajes y validar con matriz de confusión y F1-Score


## 📌 Resumen del proyecto
Modelo de clasificación (Random Forest) para predecir si un viaje de VTC en Madrid es rentable, a partir de variables operativas como distancia, hora, tiempo de espera, precio y día de la semana.

**Hallazgo principal:** La relación precio/distancia es el factor más determinante para predecir la rentabilidad. Un viaje de 6 km a 3,90 € fue clasificado correctamente como no rentable.

## 🎯 Problema de negocio
Como conductor de VTC, maximizar el ingreso por hora es clave. Este proyecto busca responder: *¿qué características de un viaje (distancia, precio, hora, día) hacen que sea rentable?*

## 📊 Datos
- **Fuente:** Datos reales de viajes de un fin de semana (viernes, sábado y domingo) como conductor de VTC en Madrid.
- **Muestra:** 9 observaciones (3 por día).
- **Variable objetivo:** `rentable` (1 = precio/distancia >= 1,4 €/km; 0 = no rentable).
- **Variables predictoras:** distancia (km), hora (decimal), tiempo de espera (min), precio (€), día (codificado numéricamente).

## 🛠️ Metodología
1. **Limpieza y transformación:** Conversión de la variable `dia` a valores numéricos; normalización de la hora a formato decimal.
2. **Modelado:** `RandomForestClassifier` (10 árboles) de `scikit-learn`.
3. **Evaluación:** Matriz de confusión y F1-Score (próximo paso: ampliar el dataset a ~100 viajes para validar el modelo).

## 🔍 Resultados y conclusiones
- El modelo identificó la relación precio/distancia como la variable más influyente.
- Predicción de ejemplo: viaje de 6 km a 3,90 € en sábado → **No rentable** (coherente con el umbral de rentabilidad definido).

## ⚠️ Limitaciones
- Muestra muy pequeña (9 viajes, un solo fin de semana).
- No incluye variables externas como clima, tráfico o zonas geográficas detalladas.
- El modelo es una prueba de concepto; no debe usarse para decisiones operativas sin ampliar los datos.

## 🔧 Cómo reproducirlo
1. Abrir `viajes_findesemana_turnotarde.ipynb` en Google Colab o Jupyter.
2. Ejecutar las celdas en orden.

## 📬 Contacto
- Chris Peralta | inmuebleperalta2019@gmail.com | 
