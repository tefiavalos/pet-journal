# Diagramas

| Diagrama | Imagen | Código PlantUML |
|----------|--------|-----------------|
| Entidad-relación conceptual | [01-modelo-er-conceptual.png](1.%20Diagrama%20Entidad-Relaci%C3%B3n/01-modelo-er-conceptual.png) | [01-modelo-er-conceptual.puml](1.%20Diagrama%20Entidad-Relaci%C3%B3n/01-modelo-er-conceptual.puml) |
| Entidad-relación lógico (MongoDB) | [01-modelo-er-logico.png](1.%20Diagrama%20Entidad-Relaci%C3%B3n/01-modelo-er-logico.png) | [01-modelo-er-logico.puml](1.%20Diagrama%20Entidad-Relaci%C3%B3n/01-modelo-er-logico.puml) |
| Arquitectura por capas y módulos | [02-arquitectura-capas.png](2.%20Arquitectura%20por%20capas%20y%20m%C3%B3dulos/02-arquitectura-capas.png) | [02-arquitectura-capas.puml](2.%20Arquitectura%20por%20capas%20y%20m%C3%B3dulos/02-arquitectura-capas.puml) |
| Clases | [03-diagrama-clases.png](3.%20Diagrama%20de%20clases/03-diagrama-clases.png) | [03-diagrama-clases.puml](3.%20Diagrama%20de%20clases/03-diagrama-clases.puml) |

El código de cada diagrama se puede reproducir en https://plantuml.com/es/.

## Los dos diagramas entidad-relación

- **Conceptual:** muestra el dominio sin depender de la base de datos. Cada entidad se identifica por un dato propio cuando lo tiene: el usuario por su email y la mascota por su código de invitación. Responsable es la relación muchos a muchos entre usuario y mascota, y una tarea diaria se identifica por su actividad y la fecha. Las entidades que no tienen un dato propio que las identifique usan un id. Las relaciones se muestran con las líneas, sin claves foráneas.
- **Lógico (MongoDB):** muestra cómo se guardan los datos. La clave primaria de cada colección es el `_id` que genera MongoDB, y las referencias entre colecciones guardan ese `_id` (FK). El email y el código de invitación son claves candidatas (UK): son únicos, pero no se usan para relacionar colecciones. Los responsables se guardan embebidos dentro de la mascota.

En el diagrama de clases no se muestran el `_id` ni las referencias a otras clases, porque las representan las asociaciones. Los métodos de cada clase se implementan en los servicios de dominio (`backend/src/services`).

## Cambios respecto de la segunda entrega

- Se agregaron **Actividad recurrente** (`actividadesRecurrentes`), que guarda las actividades que se repiten todos los días y a partir de las cuales se generan las tareas diarias, y **Registro cotidiano** (`registrosCotidianos`), que guarda los cambios de peso y las notas de la mascota.
- Las tareas y los registros guardan qué usuario los hizo, y un evento futuro queda relacionado con el evento veterinario que se crea al marcarlo como realizado.
- En el diagrama de arquitectura se sacó el componente "Almacenamiento de fotos", porque la foto de la mascota se carga como un link a una imagen.

El modelo completo, con las 7 colecciones, está en [`database/README.md`](../../database/README.md) y en la sección 3 del [Informe final](../Pet%20Journal%20-%20Informe%20final.pdf).
