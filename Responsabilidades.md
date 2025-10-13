# Asignacion de implementación de entidades
| Entidad        | Responsable de la implementación |
|----------------|----------------------------------|
| Receta         | Sebastián                        |
| Preparación    | Sebastián                        |
| Ingrediente    | Sebastián                        |
| Servicio       | Didier                           |
| Comentario     | Didier                           |
| Foto           | Didier                           |
| Usuario        | Ángel                            |
| Comensal       | Ángel                            |
| Perfil         | Ángel                            |
| Chef           | Nicolás                          |
| Profesional    | Nicolás                          |
| Aficionado     | Nicolás                          |
| Evento         | Julián                           |
| Categoría      | Julián                           |
| Restaurante    | Julián                           |

# Reglas de Negocio

| Entidad/asociación | Método | Regla | Responsable |
|--------------------|--------|-------|-------------|
| Usuario | Create | No se puede crear un usuario sin nombre ni correo electrónico. | Angel Diaz |
| Usuario | Create | No se puede registrar un usuario con un correo ya existente. | Angel Diaz |
| Usuario-Perfil | Delete | Al eliminar un usuario se debe eliminar su perfil. | Angel Diaz |
| Usuario-Evento | Delete | Al eliminar un usuario se deben actualizar los eventos en los que estaba inscrito. | Angel Diaz |
| Perfil-Usuario | Create | No se puede crear un perfil sin tener un usuario asociado. | Angel Diaz |
| Perfil | Create | No se puede crear un perfil sin descripción ni foto. | Angel Diaz |
| Perfil | Delete | No se puede eliminar un perfil que tenga un usuario asociado. | Angel Diaz |
| Perfil-Foto | Delete | Al elimina un perfil se deben eliminar todas sus fotos. | Angel Diaz |
| Evento | Create | No se puede crear un evento sin nombre, ubicación, descripción ni fecha. | Angel Diaz |
| Evento | Create | La fecha del evento debe ser igual o posterior a la fecha actual. | Angel Diaz |
| Evento | Create | No pueden existir dos eventos con el mismo nombre y fecha. | Angel Diaz |
| Evento | Delete | No se puede eliminar un evento si tiene usuarios inscritos. | Angel Diaz |
| IngredientePreparacionEntity | Create | Debe existir una preparación y un ingrediente que serán asociados, con un gramaje y una porción. | Sebastian Acevedo |
| IngredientePreparacionEntity | Read | Se pueden consultar ingredientes de una preparación; esta debe estar enlazada con un ingrediente. | Sebastian Acevedo |
| RecetaEntity | Create | Al crear una receta se le asocian las preparaciones y los pasos. La receta se crea con nombre, tiempo de preparación, porciones y descripción del platillo. | Sebastian Acevedo |
| RecetaEntity | Update | La receta puede ser modificada. Hay un error si esta no existe, pues no se puede actualizar. | Sebastian Acevedo |
| RecetaEntity | Delete | Las recetas pueden ser borradas. Al hacerlo, esto conlleva romper relaciones con las preparaciones. | Sebastian Acevedo |
| RecetaEntity | Read | Las recetas pueden ser leídas y consultadas, ya sea una sola o todas en general. | Sebastian Acevedo |
| PreparacionEntity | Create | Para la preparación se debe tener un nombre y pasos establecidos. | Sebastian Acevedo |
| PreparacionEntity | Update | Si existe una preparación con el mismo nombre, esta se actualiza; si no existe, se crea. | Sebastian Acevedo |
| PreparacionEntity | Read | Se pueden hacer consultas de todas las preparaciones o de una en particular. | Sebastian Acevedo |
| IngredienteEntity | Create | No puede haber dos ingredientes con el mismo nombre. Un ingrediente puede pertenecer a los tres macronutrientes. Un ingrediente debe pertenecer al menos a un macronutriente. Puede no tener fotos (ser añadidas después). Uno o varios ingredientes pueden ser añadidos a una preparación. | Sebastian Acevedo |
| IngredienteEntity | Update | No se puede cambiar el nombre a otro que ya esté en uso. Debe seguir teniendo al menos una clasificación (Proteína, Grasa, Carbohidrato). | Sebastian Acevedo |
| IngredienteEntity | Read | Se pueden hacer consultas de todos los ingredientes o de un ingrediente en particular. | Sebastian Acevedo |
| ChefAficionadoEntity | Create | La experiencia y la especificación del mejor platillo son obligatorias. | Nicolas Hernandez |
| ChefAficionadoEntity | Update | Solo puede actualizar sus propios datos (verificación de ID de usuario/sesión). El método editarReceta solo permite modificar recetas que estén asociadas. | Nicolas Hernandez |
| ChefAficionadoEntity | Delete | No se puede eliminar si tiene recetas activas. Si quiere eliminar la cuenta, primero debe eliminar las recetas que tenga. Solo se puede eliminar si no está relacionado con ningún otro registro pendiente. | Nicolas Hernandez |
| ChefProfesionalEntity | Create | Solo se puede marcar como verificado si cumple con los requisitos establecidos por la plataforma. No se puede crear sin indicar su especialidad. | Nicolas Hernandez |
| ChefProfesionalEntity | Update | Verificar que el chef exista antes de actualizar sus datos. No se puede modificar el estado de verificación directamente sin aprobación de la administración del sistema. | Nicolas Hernandez |
| ChefProfesionalEntity | Delete | No se puede eliminar si tiene servicios activos o pendientes por ser contratados. | Nicolas Hernandez |
| UtensiliosEntity | Create | No se pueden crear utensilios con el mismo nombre y marca. El registro del nombre es obligatorio. | Nicolas Hernandez |
| UtensiliosEntity | Update | Verificar que el utensilio exista antes de actualizarlo. | Nicolas Hernandez |
| UtensiliosEntity | Delete | No se puede eliminar si está siendo utilizado en cualquier paso de preparación asociado a una receta activa. | Nicolas Hernandez |
| RestauranteEntity | Create | Deben existir uno o más ChefProfesionales que serán asociados al restaurante. La relación es Many-to-Many: un chef profesional puede tener varios restaurantes y un restaurante puede ser gestionado por varios chefs profesionales. Se crea con nombre, horario(s) y porciones (≥1). Puede asociarse opcionalmente con UbicacionRestaurante y EstrellasMichelin (ambas relaciones son One-to-One). | Julian Rojas |
| RestauranteEntity | Read | Se puede consultar por ID, nombre o chef profesional. La lectura puede incluir sus fotos, la ubicación, las estrellas Michelin y la lista de chefs asociados. | Julian Rojas |
| RestauranteEntity | Update | Solo los chefs profesionales asociados (o roles autorizados) pueden editar. Debe preservarse la cardinalidad Many-to-Many con chefs, permitiendo agregar o remover chefs sin duplicados. La relación con UbicacionRestaurante y EstrellasMichelin se mantiene como One-to-One. | Julian Rojas |
| RestauranteEntity | Delete | No se puede eliminar el restaurante si tiene servicios activos o eventos vinculados. Para poder eliminarlo, primero se deben desvincular o eliminar explícitamente su Ubicación, EstrellasMichelin y Fotos. Al eliminar el restaurante, la relación con los ChefsProfesionales se desvincula eliminando las filas correspondientes en la tabla intermedia (restaurante_chef). | Julian Rojas |
| EstrellasMichelinEntity | Create | Debe indicarse la cantidad de estrellas (rango 0–3) y una descripción opcional. Se asocia de forma One-to-One a un restaurante y no puede existir sin este. | Julian Rojas |
| EstrellasMichelinEntity | Read | Se puede consultar por ID o por restaurante, mostrando la calificación Michelin asociada. | Julian Rojas |
| EstrellasMichelinEntity | Update | Solo un chef profesional asociado al restaurante (o rol autorizado) puede modificar la cantidad de estrellas. Debe mantenerse la unicidad 1–1 con el restaurante. | Julian Rojas |
| EstrellasMichelinEntity | Delete | Si se elimina el restaurante, su registro de EstrellasMichelin debe eliminarse manualmente o desvincularse previamente. | Julian Rojas |
| UbicacionRestauranteEntity | Create | Debe tener una dirección válida. Se asocia One-to-One a un restaurante y opcionalmente One-to-One a una foto (representación visual de la ubicación). No puede existir sin restaurante. | Julian Rojas |
| UbicacionRestauranteEntity | Read | Se puede consultar por ID o por restaurante, incluyendo la foto asociada. | Julian Rojas |
| UbicacionRestauranteEntity | Update | Permite actualizar la dirección o reemplazar la foto. Se debe conservar la unicidad 1–1 con el restaurante y la foto. | Julian Rojas |
| UbicacionRestauranteEntity | Delete | Si se elimina el restaurante, su ubicación debe eliminarse o desvincularse manualmente antes de la eliminación. | Julian Rojas |
