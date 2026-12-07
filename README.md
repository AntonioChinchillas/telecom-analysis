# ConnectaTel – Análisis de Clientes y Patrones de Uso

Este repositorio contiene el análisis exploratorio de los clientes de **ConnectaTel**, una empresa de telecomunicaciones. El objetivo es entender cómo usan el servicio sus clientes y detectar oportunidades para mejorar la oferta de planes.

## 🧠 Objetivo del proyecto

- Identificar y corregir problemas de calidad en los datos (nulos, sentinels, fechas imposibles).
- Resumir el comportamiento de uso de cada cliente (llamadas, mensajes y minutos).
- Analizar distribuciones y valores extremos (outliers).
- Segmentar a los clientes por **nivel de uso** y por **edad**.
- Generar recomendaciones de negocio para mejorar los planes actuales o crear nuevos.

## 📊 Datasets utilizados

| Dataset | Registros | Descripción |
|---|---|---|
| `plans` | 2 | Planes disponibles (Basico y Premium): precio mensual, mensajes, minutos y GB incluidos, y costo por excedente. |
| `users` | 4,000 | Información de los clientes: edad, ciudad, fecha de registro, plan contratado y fecha de cancelación. |
| `usage` | 40,000 | Registros de uso de 2024: cada fila es una llamada (`call`, con su duración) o un mensaje (`text`, con su longitud). |

## 📁 Contenido del repositorio

- `S7 Version-Estudiante-Project-ConnectaTel.ipynb` → Notebook principal con la limpieza, el EDA, las distribuciones, los outliers, la segmentación y las conclusiones.
- `README.md` → Información del proyecto.

## 🔎 Etapas del análisis

1. **Exploración inicial:** revisión de la estructura, los tipos de datos y los valores nulos de cada tabla.
2. **Limpieza de datos:**
   - Reemplazo del sentinel `-999` en `age` por la mediana.
   - Conversión del valor `?` en `city` a nulo.
   - Conversión de las columnas de fecha a `datetime` y marcado como nulas de las fechas imposibles (posteriores a 2024).
   - Verificación de que los nulos en `duration` y `length` son estructurales (MAR), porque dependen del tipo de registro.
3. **Agregación por usuario:** cálculo de la cantidad de mensajes, la cantidad de llamadas y los minutos totales por cliente, y unión con la tabla de usuarios.
4. **Visualización de distribuciones:** histogramas por plan para la edad y las métricas de uso.
5. **Detección de outliers:** boxplots y método IQR para identificar valores extremos y decidir si mantenerlos.
6. **Segmentación de clientes:** clasificación por nivel de uso (Bajo, Medio, Alto) y por edad (Joven, Adulto, Adulto Mayor).
7. **Insight ejecutivo:** conclusiones y recomendaciones para el negocio.

## ▶️ Cómo abrir el notebook en Google Colab

Haz clic en el siguiente botón:

[![Open In Colab]([https://colab.research.google.com/assets/colab-badge.svg](https://colab.research.google.com/drive/1hkItp4kBWN2kJOAb35arG-5jEqIfGKzE?usp=sharing))

1. Abre el archivo `.ipynb` en GitHub.
2. Selecciona el URL y abrela desde Google Colab

## 📘 Cómo reproducir el análisis

1. Abre `nS7 Version-Estudiante-Project-ConnectaTel.ipynb`, en Colab o en Github.
2. Asegúrate de que los archivos CSV estén disponibles en la carpeta `data/`. En Colab, también puedes subirlos manualmente desde el panel de archivos.
3. Ejecuta las celdas **en orden, de arriba abajo**. La limpieza modifica los datos, así que ejecutar una celda dos veces puede alterar los resultados. Si eso pasa, usa **Entorno de ejecución → Reiniciar y ejecutar todo**.

### Librerías necesarias

```
pandas
numpy
matplotlib
seaborn
```

En Colab ya están instaladas. En local, puedes instalarlas con:

```
pip install pandas numpy matplotlib seaborn
```

## 💡 Principales hallazgos

- El plan **no cambia el comportamiento de uso**: los clientes Premium usan el servicio casi igual que los Basico.
- Los **clientes Basico de alto uso** son la principal oportunidad de upselling hacia Premium.
- Los outliers de uso corresponden a **clientes intensivos reales**, no a errores, y se mantuvieron en el análisis.
