## Funcionalidades:
1. Crear un Post
2. Crear un Articulo
3. Cambiar tema de UI
4. Crear un Tag
5. Visualizar un contenido en la pagina
6. Asignar un tag a un post o articulo
7. Crear un miembro
8. Editar un miembro
9. Eliminar un miembro
10. Cambiar visibilidad de un contenido


## Escenarios:

| ID | Escenario | Descripcion | Autor |
|----|---------------| ---| ---| 
| ES001  | Inicio sesión - Cambiar Tema - Crear Post - Visualizar Contenido  | Un usuario administrador hace login, cambia el tema de su interfaz grafica, despues crea un post y finalmente verifica que el post se pueda ver en su sitio web| @MartinGalvanCastro |
| ES002  | Inicio sesión - Cambiar Tema - Crear Page - Visualizar Contenido  | Un usuario administrador hace login, cambia el tema de su interfaz grafica, despues crea una pagina y finalmente verifica que la pagina se pueda ver en su sitio web| @MartinGalvanCastro |
| ES003  | Inicio sesión - Crear Etiqueta - Crear Post - Visualizar Contenido | Un usuario administrador hace login, crea una etiqueta y despues crea un post y finalmente verifica que el post se pueda ver en su sitio web| @MartinGalvanCastro |
| ES004  | Inicio sesión - Crear Etiqueta - Crear Page - Visualizar Contenido | Un usuario administrador hace login, crea una etiqueta y despues crea una paginay finalmente verifica que la pagina se pueda ver en su sitio web| @MartinGalvanCastro |
| ES005  | Inicio sesión - Programar un post - Validar que se programe correctamente | Un usuario administrador hace login, crea un post y lo programa su publicacion, valida que se programe correctamente | @MartinGalvanCastro |
| ES006  | Inicio sesión - Programar una page - Validar que se programe correctamente | Un usuario administrador hace login, crea un post y lo programa su publicacion, valida que se programe correctamente | @MartinGalvanCastro |
| ES007 | Iniciar sesión - crear post - crear etiqueta - asignar etiqueta a post - validar post con etiqueta en admin | Un usuario inicia sesión, crea un post, luego crea una etiqueta y la asigna al post. Posteriormente valida que el post con la etiqueta asignada se visualice correctamente en el panel de administración. | @julianrvillamil
| ES008 | Iniciar sesión - modificar post - validar asignación de etiqueta a post - validar post con etiqueta modificada en admin | Un usuario inicia sesión, modifica un post existente y valida que la asignación de etiqueta al post se haya realizado correctamente. Luego, verifica en el panel de administración que el post modificado con la etiqueta actualizada se visualice correctamente.  | @julianrvillamil
| ES009 | Iniciar sesión - borrar post - validar eliminación de post en admin |  Un usuario inicia sesión, elimina un post y verifica que la eliminación del post se haya realizado correctamente en el panel de administración. | @julianrvillamil
| ES010 | Iniciar sesión - crear post - crear etiqueta - asignar etiqueta a post - validar publicación de post con etiqueta como usuario lector de post | Un usuario inicia sesión, crea un post, crea una etiqueta y la asigna al post. Luego, valida que el post con la etiqueta asignada se publique correctamente y pueda ser visualizado por un usuario lector de post.  | @julianrvillamil
| ES011 | Iniciar sesión - crear post - modificar post - validar post con etiqueta como usuario lector de post | Un usuario inicia sesión, crea un post y luego lo modifica. Luego, valida que el post modificado se pueda visualizar correctamente por un usuario lector de post.  | @julianrvillamil
| ES012 |  Iniciar sesión, visualiza el dashboard-navegar a metadadata-crear metadata google-validar que la etiqueta esté bien creada|Un usuario navega a settings, despues selecciona la opcion de metadata, para despues ingresar la informacion que quiere que salga en la metadata|@Sebascerpo|
| ES013 |  Inicio Sesion- visualizo el dashboard- navego a settings- ingreso en make site private- presiono el boton de activar sitio privado- ingreos la contraseña- guardo la informacion y verifico que este bien guardada|El usuario navega a ajustes, despues selecciona que quiere el sitio privado, genera una contraseña, la guarda y confrima|@Sebascerpo|
| ES014 | Inicio Sesion- visualizo el dashboard- navego a settings- ingreso en make site private-presiono el boton de desactivar sitio privado- guardo la informacion y verifico que este bien guardada|Un usuario navega a settings, en la parte de 'hacer sitio privado' desmarca la seleccion, de esta forma el sitio que quede estará publico|@Sebascerpo|
| ES015 |Inicio Sesion- visualizo el dashboard- navego a settings-ingreso los links de redes- guardo la informacion|El usuario navega a settings, despues navega hacia la parte de social accounts, ahi ingresa los links de las cuentas en facebook y twitter, guarda la infromacion y verifica los cambios|@Sebascerpo|
| ES016 | Inicio Sesion-visualizo el dashboard-navego a settings- ingreso en access- modifico el acceso a los post- visualizar que la configuracion quedó aplicada|El usuario navega a settings, posteriormente navega hacia el item 'access', ahi selecciona que tipo de acceso quiere que tengan los usuarios suscritos, a sus paginas |@Sebascerpo|
| ES017 |  Iniciar sesión - crea un miembro - crea un contenido - cambia el acceso del contenido a solo miembros - valida que el contenido es solo para miembros | Un usuario administrador inicia sesión, ingresa a la sección miembros y crea un miembro, luego se dirige a crear un POST para actualizarlo con cambio de acceso a solo miembros, guarda y valida que solo miembros puedan ver el POST desde el filtro de POSTS. |  @Dafonseca15 
| ES018 |  Iniciar sesión - crear un miembro - editar miembro - validar cambio en miembro | Un usuario administrador inicia sesión, ingresa a la sección miembros y crea un miembro, luego lo filtra en la sección de miembros e ingresa nuevamente para editarlo, al actualizar se vuelve a la lista de miembros y lo filtra para buscarlo de nuevo y verificar el cambios. |  @Dafonseca15
| ES019 |  Iniciar sesión - crear un miembro - eliminar miembro - validar que el miembro fue eliminado | Un usuario administrador inicia sesión, ingresa a la sección miembros y crea un miembro, luego se dirige a la lista de miembros para filtrarlo, allí lo selecciona para ingresar a su contenido y dar en la opción de eliminar miembro, al aceptar y confirmar la eliminación se dirige nuevamente a la lista de miembros para ser filtrado y no se encuentre más. |  @Dafonseca15
| ES020 |  Inicar sesion - crear miembro - cambiar valor del newsletter - validar que se actualizo correctamente | Un usuario administrador inicia sesión, ingresa a la sección miembros y crea un miembro, luego se dirige a la lista de miembros para filtrarlo, allí lo selecciona para editar su contenido, en este caso cambiar el estado de newsletters, salva cambios y se dirige nuevamente a la lista de miembros para ser filtrado y confirmar de la actualización del miembro.| @Dafonseca15