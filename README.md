# API de Prediccion de Precios de Viviendas en California

Este proyecto ofrece una API REST para predecir el valor medio de las viviendas en California usando aprendizaje automatico. Esta construido con FastAPI y desplegado en Railway.

## Descripcion general

La API utiliza un modelo entrenado de tipo `RandomForestRegressor` para estimar precios de viviendas a partir de caracteristicas clave como ubicacion, ingresos y propiedades del inmueble. El modelo se entrena con el dataset clasico de viviendas de California del libro *Hands-On Machine Learning*.

## Estructura de archivos

### `main.py`
- **Proposito**: Archivo principal de la aplicacion.
- **Funciones**:
  - Carga el dataset desde una URL publica.
  - Separa los datos en conjuntos de entrenamiento y prueba.
  - Construye una tuberia de preprocesamiento para variables numericas y categoricas.
  - Entrena un modelo `RandomForestRegressor` dentro de una tuberia completa (preprocesamiento + modelo).
  - Expone un endpoint POST en `/predict` usando FastAPI.
  - Acepta entrada en formato JSON que coincide con el esquema `HouseData`.
  - Devuelve el valor predicho redondeado a dos decimales.

### `requirements.txt`
- **Proposito**: Lista todas las dependencias necesarias para ejecutar la aplicacion.
- **Paquetes principales**:
  - `fastapi`: Framework web para construir la API.
  - `uvicorn`: Servidor ASGI para ejecutar la app.
  - `scikit-learn`: Biblioteca de machine learning.
  - `pandas`: Manejo y carga de datos.
  - `numpy`: Operaciones numericas.
  - `joblib`, `python-multipart`: Bibliotecas de soporte para FastAPI y el modelo.

## Como usar la API

### Endpoint


### Cuerpo de la peticion (JSON)
Envia un objeto JSON con los siguientes campos:

| Campo                  | Tipo   | Descripcion                              |
|------------------------|--------|------------------------------------------|
| `longitude`            | float  | Longitud de la vivienda                  |
| `latitude`             | float  | Latitud de la vivienda                   |
| `housing_median_age`   | float  | Edad media de las viviendas en el bloque |
| `total_rooms`          | float  | Numero total de habitaciones en el bloque|
| `total_bedrooms`       | float  | Numero total de dormitorios en el bloque |
| `population`           | float  | Poblacion total en el bloque             |
| `households`           | float  | Numero total de hogares                  |
| `median_income`        | float  | Ingreso medio en el bloque (en decenas de miles) |
| `ocean_proximity`      | string | Proximidad al oceano (`NEAR BAY`, `INLAND`, `<1H OCEAN`, etc.) |

### Ejemplo de peticion json
{
  "longitude": -122.23,
  "latitude": 37.88,
  "housing_median_age": 41.0,
  "total_rooms": 880.0,
  "total_bedrooms": 129.0,
  "population": 322.0,
  "households": 126.0,
  "median_income": 8.3252,
  "ocean_proximity": "NEAR BAY"
}

### Ejemplo de respuesta
{
  "predicted_median_house_value": 286600.00
}

## Despliegue

- La aplicacion esta desplegada en **Railway**.
- URL publica de la API: `https://modeloia.up.railway.app`
- Documentacion interactiva (Swagger UI): `https://modeloia.up.railway.app/docs`
- Railway instala automaticamente las dependencias desde `requirements.txt`.
- El servidor se inicia con el comando: `uvicorn main:app --host 0.0.0.0 --port $PORT`