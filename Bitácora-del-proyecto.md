# Primer sprint
En el primer sprint pudimos ensayar y mejorar el manejo del tiempo. Encontramos dificultades para coordinar las tareas, tanto para el trabajo colaborativo como el sucesivo. El producto se desarrolló sin carry overs. En la retrospectiva pudimos identificar acciones claras que llevamos adelante en cada sprint posterior y sirvieron para mejorar la dinámica y la organización del trabajo. 

### [Retrospectiva](https://metroretro.io/board/LB2S2M9IOPM2#tutorialSnooze)
###### Resumen de acciones:
* Gitlab: hacer pequeños commits, no borrar ramas mergeadas sin squash de commits, mantener actualizado el board de tareas. 
* Comunicación: daily individual escrita vía discord (creamos el canal para ello).
* Desarrollo: incorporar el css como parte de las tareas a realizar del Front End, entregando componentes completos. 
* Organización: generar acuerdos sobre herramientas a utilizar, determinar DODs de las tareas en las plannings, tomar las decisiones de producto en equipo. 

### Requisitos obligatorios
* Repositorio en Gitlab. :white_check_mark:
* #1+ :white_check_mark: 
* #2+ :white_check_mark:
* #3+ :white_check_mark:
* #4+ :white_check_mark:
* #5+ :white_check_mark:
* #6+ :white_check_mark:
* #7+ :white_check_mark:
* API Categorías. #8 #10 :white_check_mark: 
* #9+ :white_check_mark:
* #11+ :white_check_mark:
* #12+ :white_check_mark:
* #13+ :white_check_mark:
* #14+ :white_check_mark:

### Requisitos opcionales
* No hubo requisitos opcionales en este sprint.

---

# Segundo sprint
El segundo sprint fue el más conflictivo de todos, dado que necesitamos hacer muchas consultas a la PO para delimitar y comprender los requisitos del sprint. Lo más provechoso fue la implementación de las acciones acordadas por el equipo en la retrospectiva del primer sprint, especialmente en el tema de las dailies individuales y la definición de DODs. Por otra parte, también fue muy positiva la refactorización de los inserts de la base de datos para poder trabajar de forma estable en Testing, Back end y Front end. 

Por otra parte, el uso de librerías externas representó un gran retraso en el trabajo del sprint, específicamente Leaflet y la galería. Incluso con varias consultas a los TLs, decidimos dejar el mapa de la página de alojamiento y la implementación responsive de la galería como carry over. Esto fue un gran desafío para el equipo, ya que las horas de trabajo plasmadas en esos componentes no se vieron materializadas en funcionalidades y requerimientos cumplidos del sprint.

### [Retrospectiva](https://metroretro.io/board/LBKBIJQ6C6DJ)
##### Resumen de acciones:
* Comunicación: hacer reuniones paralelas por área en vez de hablar en la sala general, respetar los turnos de cada uno para hablar, incorporar a la SM en discusiones grupales.
* Desarrollo: consultar a otros equipos sobre las herramientas que utilizaron y les funcionaron, poner plazos de pruebas antes de cambiar de herramienta o tarea. 
* Organización: establecer acuerdos de objetivos y disponibilidades de cada integrante del equipo. 

### Requisitos obligatorios
#### Épica: Usabilidad
- [x] Como usuario quiero poder visualizar las URLs amigables para navegar 
el sitio de forma intuitiva y recordarla de manera sencilla.
 * #102+ :white_check_mark:

#### Épica: Gestión de productos
- [x] Como administrador quiero poder gestionar los productos para utilizarlos en el sitio.
- [x] Como administrador quiero poder agregar una categoría a un producto para organizar los productos similares.
- [x] Como administrador quiero poder gestionar las ciudades para poder relacionarlas a productos.
- [x] Como administrador quiero poder indicar la ciudad de un producto para que los usuarios puedan conocer su ubicación y buscar por este dato.
- [x] Como administrador quiero poder gestionar las imágenes del producto para ilustrarlo. 
 * #90+ :white_check_mark:
 * #91 :white_check_mark:
 * #92+ :white_check_mark:
 * #93+ :white_check_mark:
 * #94+ :white_check_mark:
 * #95+ :white_check_mark:
 * #96+ :white_check_mark:
 * #97+ :white_check_mark:
 * #98+ :white_check_mark:
 * #99+ :white_check_mark:
 * #100+ :white_check_mark:
 * #101+ :white_check_mark:

#### Épica: Listado y búsqueda de productos
- [x] Como usuario quiero poder visualizar una lista de productos en el home para ver ejemplos y resultados de búsqueda.
- [x] Como usuario quiero poder realizar búsquedas por ciudad para poder encontrar el producto que coincida con mis intereses.
- [x] Como usuario quiero poder filtrar por una categoría para ver solo los productos de la categoría 
que me interesa.
- [x] Como usuario quiero ver una lista de productos aleatorios en el home cuando ingreso por primera vez.
 * Implementación de algoritmo aleatorio para mostrar los productos en el home. :white_check_mark:
 * #102+ :white_check_mark:
 * #105+ :white_check_mark:
 * #106+ :white_check_mark:

#### Épica: Visualización de productos
- [x] Como usuario quiero poder visualizar un producto para conocer todos los detalles del producto de manera clara e intuitiva:
  - Título y categoría.
  - Ubicación, imágenes, descripción y características.
  - Disponibilidad.
  - Política.
- [x] Como usuario quiero saber en qué ciudad se encuentra un producto para saber si podrá ser accesible de acuerdo a mi ubicación. 
- [x] Como usuario quiero poder visualizar las imágenes que describen un producto para comprender y conocer su estética.
- [x] Como usuario quiero poder visualizar la descripción de un producto para informarme sobre los detalles.
- [x] Como usuario quiero poder visualizar las características de un producto para saber con qué comodidades cuenta.
- [x] Como usuario quiero poder visualizar la política de uso de un producto para informarme sobre cuidados y precauciones.
 * #103+ :white_check_mark:

#### Épica: Reserva de productos
- [x] Como usuario quiero poder visualizar las fechas disponibles en el detalle de producto y poder acceder a la sección de reservas.
 * #104+ :white_check_mark:
 * #104+ :white_check_mark:

#### Épica: Acceso del servicio en la nube
- [x] Como usuario quiero poder acceder 24x7 y de forma online al servicio de búsqueda de productos para poder consultar la información y reservar en cualquier momento. 
 * 108+ :white_check_mark:

#### Otras tareas
 * #107+ :white_check_mark:
 * #118+ :white_check_mark:

### Requisitos opcionales
#### Épica: Usabilidad
- [x] Como usuario quiero que el sitio tenga un aspecto agradable y moderno para que la experiencia visual sea agradable.
 * Agregar transiciones y efectos visuales sobre elementos:
   * Al pasar el mouse (hover) sobre los elementos. :white_check_mark:
   * Al hacer clic sobre los botones. :white_check_mark:
- [x] Como usuario quiero que el listado muestre una cantidad limitada de productos y la posibilidad de ver los siguientes.
 * Paginación simple con botones para cambiar de página y seleccionar una página en particular. :white_check_mark:

#### Épica: Visualización de productos
- [x] Como usuario, quiero poder visualizar un mapa con la ubicación en la ficha del producto para poder orientarme de dónde estará.
 * Agregar bloque de mapa de Google o https://leafletjs.com/. :white_check_mark:
 * En la entidad producto agregar campos longitud y latitud. :no_entry:
 * Agregar un pop-up que al hacer clic en el marker emerja con la dirección (se pueden agregar más detalles o acciones). :no_entry:

#### Épica: Reserva de productos
- [x] Como usuario quiero que la fecha definida en una búsqueda sea recordada al entrar a visualizar el detalle y la reserva del producto para no tener que ingresarla nuevamente.
 * Persistir el valor del rango de fechas seleccionadas con local storage o context. :white_check_mark:

#### Épica: Valoración y socialización de productos
- [x] Como usuario autenticado quiero poder puntuar los productos con estrellas para dar mi opinión a otros usuarios.
 * Agregar una tabla llamada “puntuaciones” que tenga como atributos producto_id, usuario_id, 
   puntuacion (1-5). :white_check_mark:
 * Mapear la tabla creada anteriormente a una clase de nuestro modelo. :white_check_mark:
 * Agregar relación OneToMany entre producto y la nueva clase. :white_check_mark:
 * Ingresar una puntuación con una valoración de 1 a 5 estrellas. :white_check_mark:
 * Actualizar el producto mediante la API de productos para agregar una nueva puntuación. :white_check_mark:
 * Como usuario quiero poder visualizar en el listado de productos el promedio de la puntuación 
   realizada por otros usuarios para saber si es recomendable. :white_check_mark:
 * En el listado de productos, mostrar en cada producto una valoración de 1 a 5. :white_check_mark:
 * Crear un componente de puntuación y aplicarlo a cada producto del listado de la home y a la página 
   de detalle de producto. :white_check_mark:
 * Calcular el promedio utilizando el listado de puntuaciones de cada producto. :white_check_mark:
- [x] Como usuario quiero poder compartir productos en las redes sociales, para poder recomendarlos.
 * Agregar un botón en el detalle del producto para compartir en redes sociales. :white_check_mark:
 * Al hacer clic al botón que aparezca un bloque (emergente) que incluya íconos de redes sociales a 
   elección. :white_check_mark:
 * Al hacer clic en cualquier ícono de red social compartir el producto. :white_check_mark:
 * Investigar formas de compartir (biblioteca, componente o sitio de la red social). :white_check_mark:
- [x] Como usuario quiero poder compartir la aplicación en las redes sociales, para poder recomendarla.
 * Agregar botones de redes sociales a elección (ej: Facebook, Instagram). :soon:
 * Investigar formas de compartir (biblioteca, componente o sitio de la red social). :soon:
- [x] Como usuario quiero poder marcar/desmarcar productos como favoritos desde la lista de productos del home, para poder acceder a ellos posteriormente.
 * Agregar un ícono para añadir a favoritos con un corazón. :no_entry:
- [x] Como usuario autenticado quiero poder marcar/desmarcar un producto como favorito desde el detalle del producto, para poder acceder a este posteriormente.
 * Agregar un ícono para añadir a favoritos con un corazón. :white_check_mark:
- [x] Como usuario autenticado quiero poder acceder a mi lista de favoritos para poder ver los productos que marqué previamente.
 * Agregar una pantalla que liste los productos favoritos del usuario. :white_check_mark:

---

# Tercer sprint
El objetivo principal del tercer sprint fue darle un impulso al proyecto para que cumpla con todos los requisitos mínimos de los sprints anteriores. Antes de la planning seguimos trabajando en la refactorización del mapa y la galería que habían quedado como carry over, completando esas tareas. Alcanzamos con éxito y a tiempo las tareas obligatorias del sprint, pero al momento del deploy surgieron varios errores que tenían que ver tanto con problemas de código, como con incompatibilidades entre Apache y una SPA de React, especialmente en temas de redireccionamiento. Lamentablemente, el tema no se pudo solucionar con los TL y quedó como carry over. 

Un problema importante que se presentó en este sprint fue el afán de completar tareas adicionales a último momento, que terminó generando conflictos al mergear estas nuevas funcionalidades y, por falta de tiempo para reparar los bugs, en el producto final del Sprint. 


### [Retrospectiva](https://metroretro.io/board/LB9YGOEUJ978#tutorialSnooze)
###### Resumen de acciones:
* Gitlab: seguir los merges paso a paso, asegurándose de actualizar la rama propia antes de mergear a la principal. 
* Comunicación: ocuparse de saber qué está haciendo cada integrante del equipo, tratar de fortalecer la buena comunicación y de cooperar para entender cuando no es así, de modo de solucionarlo en el momento.
* Organización: mostrar en las dailies el trabajo que hicimos, organizar la presentación con tiempo y recursos grabados. 

### Requisitos obligatorios
#### Épica: Gestión de usuarios 
- [x] Como administrador quiero poder gestionar roles en el sitio para poder otorgar distintos permisos a los usuarios.
 * #122+  :white_check_mark:
 * #123+  :white_check_mark:
- [x] Como usuario anónimo quiero poder registrarme en el sitio para poder acceder a funcionalidades extras.
 * #124+ :white_check_mark:
 * #125+ :white_check_mark:
- [x] Como usuario registrado quiero poder iniciar sesión para poder acceder a funcionalidades extras.
 * #126+ :white_check_mark:
 * #127+ :white_check_mark:
- [x] Como usuario autenticado quiero poder cerrar sesión para poder navegar el sitio anónimamente
 * #128+ :white_check_mark:

#### Épica: Listado y búsqueda de productos
- [x] Como usuario quiero poder realizar búsquedas por fecha para poder encontrar el producto que coincida con mis intereses.
 * #129+ :white_check_mark:
- [x] Como usuario quiero poder realizar búsquedas por ciudad y fecha para poder encontrar el producto que coincida con mis intereses. 
 * #130+ :white_check_mark:

##### Épica: Reserva de productos
- [x] Como usuario quiero poder acceder a la sección de reservas desde el detalle de producto para poder reservarlo. 
 * #131+ :white_check_mark:
- [x] Como usuario autenticado quiero poder realizar reservas para poder utilizar los productos. 
 * #132+ :white_check_mark:
 * #13+ :white_check_mark:
 * #134+ :white_check_mark:
 * #135+ :white_check_mark:
- [x] Como usuario autenticado quiero poder visualizar una página de reservas con el detalle de producto para poder reservarlo. 
 * #136+ :white_check_mark:
- [x] Como usuario autenticado quiero poder ingresar los datos de mi reserva en la página de reservas para poder confirmarla
 * #137+ :white_check_mark:
 * #138+ :white_check_mark:
- [x] Como usuario autenticado quiero poder visualizar y seleccionar fechas disponibles en la página de reservas para poder definir el período de mi reserva
 * #139+ :white_check_mark:
- [x] Como usuario autenticado quiero visualizar una confirmación de reserva luego de reservar para asegurarme de que concreté el proceso. 
 * #140+ :white_check_mark:

#### Otras tareas
 * #141+ :white_check_mark:
 * #142+ :white_check_mark:
 * #143+ :white_check_mark:

### Requisitos opcionales
#### Épica: Reservas
- [x] Como propietario del producto me interesa relevar información extra sobre el usuario para saber si está vacunado y otros datos que quiera brindar.
 * Campos adicionales en el formulario de reserva. :no_entry:
   * Datos para el vendedor (textarea). 
   * Está vacunado contra el COVID-19 (checkbox). 
 * Agregar los campos en la entidad reserva. :no_entry:

#### Épica: Notificaciones
- [x] Como usuario en proceso de registro quiero recibir un correo electrónico luego de registrarme para asegurarme que mi mail quedó registrado correctamente.
 * Enviar un mensaje de confirmación vía mail luego de completar el registro. :white_check_mark:
- [x] Como usuario en proceso de registro quiero recibir un correo electrónico luego de registrarme para validar mi dirección y habilitar mi cuenta.
 * El usuario no podrá iniciar sesión hasta que no valide la cuenta de mail :soon:
- [x] Como usuario registrado quiero recibir un correo electrónico con los datos de mi reserva luego de reservar para validarlos y encontrarlos fácilmente.
 * Enviar un mensaje de confirmación vía mail luego de confirmar la reserva. :white_check_mark:

---

# Cuarto sprint
Durante el trabajo del sprint se revisaron y refactorizaron varias funcionalidades que, por diferencias de estilos y enfoques, generaban incompatibilidades en el deploy. El objetivo principal fue entregar un producto de calidad y con la menor cantidad de bugs posibles, por lo que el testing y la resolución de bugs priorizaron por sobre la implementación de nuevas funcionalidades no obligatorias. 
Los requerimientos obligatorios también se cumplieron cabalmente.  

### Retrospectiva: Pendiente

### Requisitos obligatorios
#### Épica: Gestión de productos
- [x] Como administrador quiero poder crear productos para que sean ofrecidos a los usuarios.
 * #147+ :white_check_mark:
- [x] Como administrador quiero ser informado que un producto se generó para conocer el estado de la creación.
 * #148+ :white_check_mark:
- [x] Como administrador quiero buscar y modificar productos para actualizar su información.
 * #149+ :white_check_mark:

#### Otras tareas
 * #152+ :white_check_mark:
 * #153+ :white_check_mark:
 * #154+ :white_check_mark:
 * #155+ :white_check_mark:

### Requisitos opcionales
#### Épica: Reservas
- [x] Como usuario autenticado quiero visualizar mis reservas para conocer mi historial.
 * #150+ :no_entry:
 * #151+ :no_entry:

#### Otras tareas
 * Añadir/Crear un script relacionado a ambas páginas en las pruebas de regresión automatizadas creadas con Selenium Web Driver/ JEST. :no_entry:
 * #156+ :no_entry:

Hay más información sobre la división de roles y metodologías de trabajo implementadas en la sección de [Metodología de trabajo](Metodología de Trabajo)

---

# Conclusiones del equipo de desarrollo

La principal fortaleza del equipo de desarrollo, que destacó transversalmente en el proyecto, es la adaptabilidad y evolución constantes de las condiciones de trabajos, según el contexto, los requisitos y las disponibilidades. Constantemente buscamos la forma de aprender, más y mejor, así como de mejorar en el trabajo individual que repercute directamente en el equipo. Nos mantuvimos constantes en la mirada como grupo y hacia el proyecto, buscando mejores formas de hacer e implementándolas de inmediato. 

La cooperación antes las dificultades fue indispensable para poder llegar a cada demo con un producto estable. El éxito más grande es el haber logrado un producto funcional, user-friendly y responsive, a partir de estilos de programación totalmente diferentes y sin experiencias de trabajo en equipo. Desde el lugar de cada uno, nos acercamos a trabajar y poner lo mejor de nuestros conocimientos y lógicas propias. En muchas ocasiones debimos volver sobre lo hecho para generar compatibilidades que beneficien al proyecto y, en la mayoría, alcanzamos soluciones superadoras, incorporando nuevas funcionalidades gracias a al refactorización y unificación de las anteriores. Creemos que este es el aprendizaje más destacable y el mayor éxito del equipo. De esto mismo nos llevamos el mayor desafío: aprender a establecer criterios comunes antes de trabajar, tomarnos el tiempo de compatibilizar ideas y tareas, utilizar tecnologías accesibles a todos los integrantes del equipo. 

Por otra parte, ante las situaciones conflictivas recurrimos al diálogo cuando fue posible y, cuando no, aprovechamos las retrospectivas para poder poner en común las rispideces y tratarlas como equipo. Tal vez la presencia constante de unx Scrum Master en toda la reunión de retrospectiva podría haber facilitado la disolución de conflictos y el fortalecimiento del equipo. Consideramos que nos faltó visión para entender que el problema de una persona o dos personas del equipo, afecta a todo el equipo de raíz y repercute directamente en su desempeño y motivación. Las cuestiones personales tampoco fueron fáciles de llevar, ya que varixs integrantes enfrentaron situaciones adversas en el transcurso de los sprints. Esto, sumado a la poca experiencia en instancias cooperativas de desarrollo, nos llevaron a comprender que el proyecto existe por el equipo, por eso es necesario estar atentxs a la salud, ánimo y motivación del mismo. 

Aprendimos mucho como equipo, sobre todo de cada uno. El gran desafío es seguir abriéndonos a la cooperación, ayudándonos a mejorar aquello que puede ser conflictivo, abordándolo con respeto y ánimos de solución, incorporando siempre las mejores prácticas de comunicación y trabajo conjunto. 

