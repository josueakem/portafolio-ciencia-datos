# 12. Ética

## Checklist del proyecto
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


## Un caso de O'Neil: vigilancia preditiva

Los programas de vigilancia predictiva son un ejemplo claro de cómo un algoritmo aparentemente neutral puede volverse injusto cuando cumple con los tres rasgos de un arma de destrucción matemática, que señala Cathy O’Neil:

- **Opacidad**: La gente no sabe cómo el programa calcula que una calle es "peligrosa" ni puede cuestionarlo. Además, el modelo tiene una trampa oculta: confunde los reportes policiales con el crimen real, ignorando que donde hay más policías siempre se van a registrar más faltas.

- **Escala**: No es una decisión aislada de un policía, sino un sistema que se aplica todos los días a ciudades enteras, etiquetando zonas completas y afectando a miles de vecinos al mismo tiempo solo por el lugar donde viven.

- **Daño**: Se crea un círculo vicioso. Como el sistema manda más patrullas a barrios históricamente vigilados (casi siempre zonas de bajos recursos), ahí se levantan más infracciones menores. Esos datos vuelven a alimentar al programa, que "confirma" que la zona es peligrosa y manda todavía más policía, criminalizando de más a las mismas comunidades.

- **¿Cómo hacerlo menos dañino?** Dejaría de alimentar el modelo con faltas menores o detenciones que ocurren solo porque había una patrulla pasando por ahí, y lo entrenaría únicamente con denuncias reales de delitos graves hechas por ciudadanos.

## Ficha de datos del dataset
- **Origen y periodo:** Plataforma Nacional de Datos Abiertos, base de ocupación hotelera en los 70 destinos principales monitoreados Datatur, 2016–2024.
- **Datos personales:** Ninguno, son agregados por destino, categoría y mes sin personas identificables.
- **Quién falta:** Destinos fuera del catálogo de 64 centros y alojamiento no hotelero (como Airbnb).
- **Sesgo conocido:** Sobrerrepresentación de ciudades y destinos del interior.
- **No usarlo para:** Evaluar hoteles individuales, medir turismo informal o recortar apoyo a plazas pequeñas.