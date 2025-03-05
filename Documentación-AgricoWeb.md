# Resumen

Ante el problema de la desinformación y la escasez de aplicaciones de fácil acceso a información confiable sobre el cuidado de las plantas de interior más comunes, AgricoWeb propone un sistema de respuesta conciso, práctico y dinámico basado en los cuestionamientos más comunes sobre el cuidado de las plantas de interior. Para ello, se utilizaron tecnologías web como HTML5, CSS (y marcos de trabajo relacionados) y Flask. Además, se emplearon bases de datos relacionales desarrolladas en SQL.
El proyecto se desarrolló siguiendo el ciclo de vida del software, comenzando con la identificación de necesidades y requisitos, la modelación de diferentes prototipos, y culminando con la implementación y validación del sistema. El sistema está diseñado para responder dinámicamente a preguntas predefinidas.

Agricweb es una página web de interés principalmente para aquellos que recién inician en el cuidado de las plantas de interior y que no han tenido contacto previo con ninguna especie de planta.

# Abstract
Faced with the problem of misinformation and the lack of easily accessible applications providing reliable information on the care of common indoor plants, AgricoWeb proposes a concise, practical, and dynamic response system based on the most common questions regarding indoor plant care. To achieve this, web technologies such as HTML5, CSS (and related frameworks) and Flask were used. Additionally, relational databases developed in SQL were employed.
The project was developed following the software lifecycle, starting with the identification of needs and requirements, modeling different prototypes, and culminating in the implementation and validation of the system. The system is designed to dynamically respond to predefined questions.

AgricoWeb is a website primarily of interest to those who are new to indoor plant care and have had no previous contact with any plant species.

# Indice
1. [Cuadrante 1](#cuadrante-1)
    - [Problema, Necesidad o Interés](#problema-necesidad-o-interés)
    - [Alcance](#alcance)
    - [Objetivo General](#Objetivo-General)
    - [Pregunta de Investigación](#pregunta-de-investigación)
2. [Cuadrante 2](#cuadrante-2)
    - [Objetivos Específicos](#objetivos-específicos)
    - [Marco Teórico](#marco-teórico)
3. [Cuadrante 3](#cuadrante-3)
4. [Cuadrante 4](#cuadrante-4)

# Cuadrante 1

## Problema Necesidad o Interés
En los últimos 4 años, las ventas de flores y plantas aumentaron en más de un 35% (agritotal, 2021). Como tal, podemos comprender que el interés por la compra y venta de plantas y flores viene en constante crecimiento debido a sus beneficios. Consigo,  trae un margen de desconocimiento a la hora del sostenimiento de las diferentes plantas y sus especies, ya que por lo general,  el interés ha aumentado en las personas que anteriormente no han tenido experiencia con el cuidado específico de una planta independientemente su especie. Esto conlleva a que se les dé un mal trato o mal uso, echando a perder todo el proceso previo para el surgimiento de esas plantas manipuladas; afectando así el área de la floricultura y las especies. Ante esto, nos encontramos con poca información dinámica accesible que ayude a culturizar a quienes apenas están empezando en este mundo de las plantas de interiores o domésticas, causando entonces una pérdida de interés para el mantenimiento y cuidado de estas.

## Alcance
Agricoweb tiene el propósito de brindarle ayuda a las personas que tengan preguntas y dudas con respecto al cuidado de sus plantas domésticas o de interiores, como lo pueden ser su alimentación y su cuidado, esto se cumplirá mediante una página web que contenga variedad de preguntas y respuestas, en un espacio tipo chat se podrán encontrar varias preguntas predeterminadas las cuales el usuario podrá clickear y encontrar la respuesta a esa duda. Todas las preguntas se dividirán por temas como de cuidado, alimentación o ya sea por algunos tipos de plantas, esto para garantizar un fácil entendimiento y buena familiarización con la página web. AgricoWeb tendrá dos tipos de usuario, el usuario común y el administrador, el usuario común es el que podrá navegar por los alrededores de la página respondiendo sus dudas o inconvenientes que tenga relacionado a sus plantas, en caso de no encontrar respuesta a su pregunta este podrá dejar en un apartado la pregunta para tener en cuenta a ser contestada. El usuario administrador tendrá las mismas capacidades que el usuario normal, a diferencia de que este tiene la funcionalidad de gestionar las respuestas a las preguntas que el usuario ha dejado. Una pregunta luego de ser pasada por filtros y contestada por el administrador será publicada para que las demás personas que entren puedan ver la respuesta a esa pregunta de manera predeterminada. Las preguntas y las respuestas de toda la página web estarán en la base de datos de SQL, allí también reposan las preguntas nuevas y su respuesta respectivamente. Agrico Web está abierto para todas las personas que tengan acceso a internet y a un navegador.

## Objetivo General
Desarrollar una página web con python que informe de manera dinámica  a los usuarios sobre el cuidado de sus plantas de interior/domésticas utilizando tecnologías web como html, estilos css, y python por medio de su framework Flask con integración a bases de datos SQL.

## Pregunta de Investigación
¿Cómo podemos Desarrollar una página web que informe de manera dinámica  a los usuarios sobre el cuidado de sus plantas de interior/domésticas utilizando tecnologías web como html, estilos css y python por medio de su framework Flask con integración a bases de datos SQL?

# Cuadrante 2

## Objetivos Específicos
- Definir los requerimientos necesarios para establecer la idea óptima y centrada del aplicativo web
- Diseñar un prototipo, construir diagramas y demás arquitecturas basadas en los requerimientos ya identificados y establecidos con el fin de aterrizar las necesidades que debe suplir el aplicativo web. 
- Desarrollar el aplicativo de acuerdo con los diseños planteados traduciendo los requisitos identificados anteriormente para que el proyecto sea funcional. Incluyendo las tecnologías planteadas (Html, Css, SQL y Flask)
- Corregir errores o defectos de la aplicación web en base de su funcionamiento teniendo en cuenta diversas pruebas que involucren parte técnica y otra parte con el usuario mediante las validaciones correspondientes.
- Implementación del aplicativo web.
- Garantizar una constante retroalimentación para que el proyecto continúe siendo funcional mediante mantenimientos.

## Marco Teórico
En los últimos años, se ha observado un auge notable en el cuidado y adquisición de plantas domésticas. Agritotal (2021) informa de un aumento del 35% en las ventas, que va más allá de una mera tendencia estética. Este incremento refleja un cambio de mentalidad hacia la conexión con la naturaleza en los entornos urbanos. Las plantas no solo aportan atractivo visual, sino que también purifican el aire, alivian el estrés y promueven el bienestar y la productividad en hogares y espacios de trabajo.

Aunque la jardinería casera ha ganado popularidad, muchos jardineros principiantes luchan por cuidar sus plantas adecuadamente. La falta de conocimientos específicos y la excesiva información en Internet pueden dificultarles mantener sus plantas sanas y felices. Esto puede llevar a la frustración y al abandono de la afición a la jardinería. Por lo tanto, existe una necesidad urgente de una plataforma en línea que proporcione a los principiantes orientación personalizada y de fácil acceso confiable y para ayudar a los aficionados a la jardinería en el cuidado de sus plantas de interior.

Investigaciones anteriores destacan la necesidad de información confiable y fácilmente accesible para el cuidado exitoso de las plantas. Sin embargo, los estudios indican que la falta de información sobre los requisitos específicos de las plantas lleva a errores en su cuidado, desalentando a los jardineros domésticos Además, la escasez de recursos en línea que aborden las consultas e inquietudes frecuentes de los jardineros novatos agrava aún más este problema.

- **Agricoweb** fue construido utilizando tecnologías web como HTML, CSS, JavaScript y el framework Django de Python. Estas tecnologías permiten la creación de una plataforma interactiva y dinámica, haciendo que la navegación y la búsqueda de información sean fáciles para los usuarios.

- **HTML:** Es el lenguaje que se ha estandarizado para el diseño y creación de páginas o sitios web. Consiste en una Serie de etiquetas y elemento

- **CSS:** Lenguaje de diseño utilizado para gestionar los estilos visuales de las páginas web estructuradas en HTML.

- **Flask (python):** Es un framework o marco de desarrollo orientado a las páginas, sitios o aplicativos web para proporcionar una estructura y stacks de herramientas que facilitan el desarrollo lógico de la parte del Servidor (esto no lo ve el usuario) como lo son conexiones a bases de datos algoritmos y cálculos.

- Incorporar una **base de datos SQL** en Agricoweb es esencial para almacenar preguntas, respuestas y perfiles de usuarios. Esta integración permite una gestión eficiente de los datos, asegurando que los usuarios puedan encontrar fácilmente la asistencia que necesitan.

- Para crear una **experiencia en línea exitosa**, es crucial conocer las motivaciones y necesidades de los usuarios. En el caso de Agricoweb, nuestro objetivo es inspirar a los usuarios ofreciendo información útil y comprensible sobre el cuidado de las plantas. Al hacerlo, esperamos aumentar su placer y dedicación a la jardinería en casa.

- La **precisión y relevancia de la información** proporcionada en Agricoweb son críticas para su efectividad. Por lo tanto, es importante contar con conocimientos sólidos sobre agricultura y el cuidado de plantas para garantizar que la información proporcionada sea precisa y útil para los usuarios.

En conclusión AgricoWeb se apoya en un marco sólido que combina la teoría y práctica para crear una plataforma útil y eficaz para entusiastas del cuidado de las plantas de interior. Al ofrecer información relevante y fácil de entender, AgricoWeb puede impulsar el interés y a participación de la jardinería doméstica, mejorando tanto la salud de las plantas como el bienestar de los usuarios


