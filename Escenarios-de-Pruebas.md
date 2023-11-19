## Escenarios elegidos para pruebas de regresión visual

1. Crear una página
2. Publicar una página
3. Dejar de programar la publicación de una página.
4. XXX
5. XXX


Funcionalidad | Herramienta | Descripción v5 | Cambios v4 |
 -- | -- | -- | -- |
 Crear una página | Playwright | Al hacer el login de manera correcta se puede crear una página y en esta crear una card de tipo markdown. Se verifica el resultado al salir de la página de edición y volver a esta página seleccionándola en la lista y verificando que tiene los nuevos contenidos. Se revisan las funcionalidades de listar páginas y crear una página | La creación de páginas tuvo unos cambios en los selectores y en las descripciones del menu de cards.  |
 Editar una página | Playwright | Al hacer el login de manera correcta se puede editar una página ya creada. Se puede seleccionar uno de los componentes hijos y editarlo. Además se verifica el resultado al salir de la página de edición y volver a la página, viendo los cambios. Se revisan las funcionalidades de listar páginas y editar una página. | La edición de página tuvo unos cambios en el uso de selectores.  |
 Publicar una página funciona de manera inmediata | Playwright | Al hacer el login de manera correcta se puede seleccionar una página que ya haya sido creada, luego publicarla de manera inmediata. Al ser publicada, se regresa a la lista de páginas, se filtra por páginas publicadas y se verifica si esta existe | La publicación de página tuvo grandes cambios entre versiones, pues desde la v5 se abre una nueva página para hacer la publicación. En la v4 esto se maneja como un menú que se abre y tiene las mismas funcionalidades que la v5. |
 Publicar una página funciona aunque no sea una publicación inmediata, se programa para publicar después | Playwright | Al hacer el login de manera correcta se puede seleccionar una página que ya haya sido creada, luego publicarla pero seleccionando que no en este momento sino en el futuro. Cuando esto sucede, se regresa a la lista de páginas, se filtra por páginas programadas y se verifica si esta existe | La programación para la publicación de la página tuvo grandes cambios a diferencia de la v5, pues en la v4 todo sucede dentro de un mismo menú, no en una nueva página. |
 Dejar de programar la publicación de una página | Playwright | Al hacer el login de manera correcta se puede seleccionar una página que haya sido programada para ser publicada. Al seleccionarla se hace click en 'Unschedule' para dejar de publicar. La página también se pone en estado de Draft, por lo que se vuelve a la página principal y se filtra por páginas sin publicar. Nuestra página debería estar ahí | La desprogramación para la publicación de la página tuvo grandes cambios a diferencia de la v5, pues en la v4 todo sucede dentro de un mismo menú, no en una nueva página. La demás funcionalidad sigue la misma lógica, aunque se selecciona con radio buttons. |
Crear un tag publico | Cypress | Al hacer el login de manera correcta se puede crear un nuevo tag publico, con color, nombre y descripción |  |
Crear un tag interno | Cypress | Al hacer el login de manera correcta se puede crear un nuevo tag interno, con color, nombre y descripción |  |
Validar el ingreso de información para un tag | Cypress | Al hacer el login de manera correcta arroja un valor de error si la información ingresada en el campo de color es errada |  |
Eliminar tag | Cypress | Al hacer el login de manera correcta, se edita un tag y se elimina |  |
Editar tag | Cypress | Al hacer el login de manera correcta se edita la información de un tag de manera correcta |  |
Ver la vista previa de un post | Cypress | Al hacer el login de manera correcta se lista los posts, se abre el editor, se llena un titulo y se ve la vista previa
Despublicar el post mas reciente y eliminarlo  | Cypress | Al hacer el login de manera correcta se se lista los posts publicados, se selecciona el post mas reciente, se los selecciona, se abre las opciones y se lo elimina
Ver estadisticas del ultimp post | Cypress | Al hacer el login de manera correcta se se lista los posts publicados, se selecciona las estadisticas del post mas reciente, se lo edita y se sepublica
Publicar un post | Cypress | Al hacer el login de manera correcta se se lista los posts, se crea un post con un tilulo y se lo publica
Editar un post publicado | Cypress | Al hacer el login de manera correcta se se lista los posts publicados, se selecciona el post mas reciente, se edita el titulo y se lo actualiza

