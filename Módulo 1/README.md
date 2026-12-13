# Análisis de patrones de ocupación hotelera y demanda turística en los 64 destinos principales de México.

## Pregunta
¿Cómo ha cambiado la llegada de turistas nacionales entre 2016 y 2024 según el tipo de destino y la categoría del hotel? 

La pregunta es de tipo exploratoria.

## Datos
- **Fuente**: Plataforma Nacional de Datos Abiertos
https://www.datos.gob.mx/dataset/ocupacion_hotelera_70_destinos_principales_monitoreados_datatur/resource/53fd6153-84c7-4485-ae32-62112251c1a4
- **Periodo**: Abarca registros del año 2016 al 2024.
- **Número de filas**: 31,147.
- **Variables**: 
    - **anio**: Año de registro.
    - **mes**: Mes de registro (del 1 al 12: de Enero a Diciembre).
    - **tipo_centro**: Tipo de centro turístico.
    - **subtipo_centro** : Subtipo de centro turí­stico.
    - **centro**: Nombre del centro turí­stico.
    - **categoria**: Nivel de categorí­a del centro turístico. (1-5 estrellas)
    - **llegada_turistas_residentes**: Total de turistas nacionales.

## Análisis
- Promedio mensual de llegada de turistas no residentes (5 estrellas) por subtipo de centro: Máximo en Centros Integralmente Planeados con 90,534 turistas/mes.
- Total anual de llegada de turistas residentes por categoría hotelera (2023): Liderado por hoteles de 4 estrellas con 15,084,716 turistas.
- Rango de disponibilidad de cuartos (3 estrellas) por tipo de centro: Máximo de 396,087 cuartos (Centros de Ciudades) y mínimo de 1,400 cuartos (Centros de Playa).
- Promedio mensual de turistas-noche de no residentes: 28,987 noches-turista por mes.
- Desviación estándar de cuartos ocupados por turistas residentes: 27,375.6 cuartos (alta dispersión respecto a la media).

### Capturas

![](img/resumen.png)

![](img/tabla%20dinamica%202.png)

![](img/tabla%20dinamica%203.png)

![](img/tabla%20dinamica%201.png)

## Hallazgos
En los centros tradicionales dentro de los destinos de playa se perdieron 3.5 millones de turistas nacionales entre 2022 y 2024, mientras el resto de los centros de playa se mantenían las llegadas estables o crecían; por eso recomendamos implementar campañas de promoción y paquetes dirigidos al turismo nacional en estos destinos, para recuperar parte de la demanda y evitar que continúe disminuyendo.

### Gráficos

![](img/visuales.png)

## Dashboard

![](img/dashboard.png)

**Decisión que apoya**: En qué tipos de destino y categorías hoteleras conviene focalizar las campañas de promoción para turistas nacionales.

## Consideraciones éticas

### Checklist
| # | Pregunta | Sí/No | En una línea |
| :---: | :--- | :---: | :--- |
| 1 | ¿Datos personales? | ❌ | Datos agregados por centro turístico. Sensibles, tampoco |
| 2 | ¿Reidentificar? | ❌ | No hay individuos, solo agregados hoteleros. |
| 3 | ¿Representación? | ✔️ | 19 de 64 destinos son de playa, 38 del interior. |
| 4 | ¿Proxy? | ❌ | No se usa para decidir sobre nadie. |
| 5 | ¿Perjudicados? | ❌ | Nadie, salvo que se use para retirar inversión o promociones a destinos de menor volumen. |
| 6 | ¿Explicable? | ✔️ | Son conteos. |
| 7 | ¿Escala? |  | 64 centros turísticos. |
| 8 | ¿Apelar? | ❌ | Si un hotel reporta mal a Datatur, el dato queda fijo en el histórico. |

### Ficha de datos del dataset

- **Origen y periodo:** Plataforma Nacional de Datos Abiertos, base de ocupación hotelera en los 70 destinos principales monitoreados Datatur, 2016–2024.
- **Datos personales:** Ninguno, son agregados por destino, categoría y mes sin personas identificables.
- **Quién falta:** Destinos fuera del catálogo de 64 centros y alojamiento no hotelero (como Airbnb).
- **Sesgo conocido:** Sobrerrepresentación de ciudades y destinos del interior.
- **No usarlo para:** Evaluar hoteles individuales, medir turismo informal o recortar apoyo a plazas pequeñas.

## Valor y siguientes pasos
El valor de mi análisis es que permite decidir en qué destinos y categorías hoteleras enfocar inversión y campañas de promoción según la evolución de la demanda nacional; podría ser de apoyo para inversionistas hoteleros o gerentes de departamentos como Marketing u Operaciones.

- **Python**: Realizar limpieza del dataset, cálculos de métricas inciales o gráficos de variables de interés para después ahondar en un análisis más profundo.
- **Modelo**: Ajustar un modelo de predicción o pronóstico sobre la llegada de turistas nacionales para los próximos 5 o 10 años.
- **Despliegue**: Subir el modelo a la nube (por ejemplo, con una API) para que cualquier persona pueda consultar los pronósticos.