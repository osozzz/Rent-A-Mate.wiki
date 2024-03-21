1.	Logo equipo
<Dele una identidad a su equipo, diseñe un logo que represente a su equipo. Coloque en este espacio el logo de su equipo (no importa si el logo no tiene nada que ver con su proyecto). Lea el siguiente texto para que entienda que tipo de logo esperamos. >
 

2.	Modelo verbal definitivo
<Explique en qué consiste el proyecto que pretende realizar, defina el alcance del proyecto, los actores involucrados y el beneficio de la propuesta que se presentará.>
El proyecto busca crear una aplicación web de comercio electrónico con el nombre de RentAMate, que servirá como una plataforma integral para el alquiler de casas y apartamentos ya sea como arrendador publicando sus casas o apartamentos, o como arrendatario explorando las diferentes opciones disponibles que tendrá la pagina para que escoja la de su preferencia. Esto con el objetivo de brindar a los usuarios una selección diversa y accesible de opciones de vivienda.
El alcance del proyecto incluirá el diseño y desarrollo de la aplicación web, así como la implementación de funcionalidades clave como la búsqueda avanzada, la visualización detallada de las propiedades, la gestión de perfiles de usuarios y otras características adicionales como la opción de calificar y dejar comentarios a las propiedades y dueños, la integración de sistemas de pago seguros(hasta donde sea posible) y la capacidad de gestionar listados tanto para vendedores como para arrendadores.

Los actores involucrados en el proyecto incluirán al equipo de desarrollo de software, que se encargará del diseño, programación y mantenimiento de la aplicación, así como a los usuarios finales que utilizarán RentAMate para encontrar y gestionar propiedades. También se considerará la participación de vendedores y arrendadores (Probablemente para fines académicos serán datos ficticios)
El beneficio de esta propuesta radica en la creación de un entorno digital que simplifica y agiliza el proceso de búsqueda y transacción de viviendas, tanto para arrendadores como para arrendatarios. Los usuarios tendrán acceso a una amplia variedad de opciones de vivienda en un solo lugar, lo que les permitirá encontrar la propiedad que mejor se adapte a sus necesidades y preferencias. Además, RentAMate ofrecerá una experiencia de usuario intuitiva y segura, promoviendo la confianza y la satisfacción en todas las interacciones.
3.	Diagrama de clases
<Desarrolle el diagrama de clases del proyecto – este diagrama de clases se enfocará en el dominio de la aplicación (elementos del negocio). Enfóquese en los modelos, olvídese de los controladores, u otras clases adicionales programadas.>  
4.	Diagrama de arquitectura
<Desarrolle un diagrama de la arquitectura MVT del proyecto, enfóquese en la relación entre los clientes y el servidor, y especifique claramente las capas MVT en el diagrama.>

 
Explicacion del diagrama:
Cliente: Representa la interfaz de usuario a través del navegador web o cualquier otro cliente que interactúe con el servidor.
Servidor: Es donde se ejecuta la lógica del servidor y se almacenan los datos. Se divide en tres capas MVT:
Capa de Vista (Vistas): Aquí se encuentran las vistas de Django que procesan las solicitudes del cliente y generan las respuestas correspondientes. Las vistas interactúan con los modelos y las plantillas según sea necesario.
Capa de Modelo (Modelos): Contiene los modelos de Django que definen la estructura y el comportamiento de los datos de la aplicación, como User, Renters, Post, Reviews, Messages, Accommodation, Payment y SavedPost.
Capa de Plantillas (Templado): Incluye las plantillas HTML que se utilizan para generar las páginas web que se envían al cliente como respuesta a las solicitudes. Estas plantillas pueden contener lógica de presentación y se combinan con datos proporcionados por las vistas antes de ser enviadas al cliente.
