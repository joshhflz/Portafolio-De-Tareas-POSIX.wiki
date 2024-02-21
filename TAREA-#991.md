# Unidad I. INTRODUCCIÓN A LOS SISTEMAS OPERATIVOS POSIX
## Propósito de la unidad I: Explicar los elementos constitutivos y la filosofía de trabajo de un sistema POSIX para el conocimiento de fundamentos.

### 1) Historia de los S.O. POSIX
La historia de los sistemas operativos POSIX es una evolución fascinante que se remonta a los primeros días de la informática moderna. POSIX (Portable Operating System Interface) es un conjunto de estándares que especifica una interfaz para sistemas operativos compatibles con Unix. Aunque Unix es anterior a POSIX, muchos de los principios y conceptos que subyacen en POSIX se derivan de Unix.

Aquí hay un resumen de los hitos más importantes en la historia de los sistemas operativos POSIX:

* Nacimiento de Unix (1969-1970s): Unix fue desarrollado en los laboratorios Bell de AT&T en la década de 1960 y principios de 1970 por un equipo que incluía a Dennis Ritchie, Ken Thompson y Brian Kernighan. Fue uno de los primeros sistemas operativos en utilizar un diseño modular y orientado a componentes, lo que lo hacía altamente portable y flexible.

* Estándares POSIX (1980s): A medida que Unix ganaba popularidad en la comunidad informática, surgieron preocupaciones sobre la falta de estándares que garantizaran la portabilidad de aplicaciones entre diferentes variantes de Unix. En respuesta a esto, el IEEE (Instituto de Ingenieros Eléctricos y Electrónicos) comenzó a desarrollar los estándares POSIX en la década de 1980. El objetivo era establecer una interfaz común para los sistemas operativos compatibles con Unix.

* Publicación de POSIX.1 (1988): La primera especificación POSIX, conocida como POSIX.1, se publicó en 1988. Definía una interfaz estándar para las funciones básicas del sistema operativo, como la gestión de procesos, la gestión de archivos y las llamadas al sistema.

* Ampliaciones de POSIX (1990s): A lo largo de la década de 1990, se lanzaron varias extensiones y revisiones de los estándares POSIX originales para abordar nuevas tecnologías y requisitos. Estos incluyeron POSIX.2, que agregaba funcionalidades como soporte para expresiones regulares extendidas y herramientas de procesamiento de texto; POSIX.1b, que abordaba la concurrencia y el entorno de ejecución en tiempo real; y POSIX.1c, que proporcionaba extensiones para la programación en tiempo real.

* Adopción generalizada (1990s-2000s): A medida que los estándares POSIX maduraron y se expandieron, fueron adoptados por una amplia gama de sistemas operativos Unix y Unix-like. Esto incluía variantes comerciales de Unix, como Solaris, HP-UX y AIX, así como sistemas operativos de código abierto como Linux y FreeBSD.

* Persistencia y evolución continua (2000s-presente): A lo largo de las últimas décadas, los estándares POSIX han seguido evolucionando para mantenerse al día con los avances tecnológicos y las cambiantes necesidades de la informática. Aunque algunos críticos han argumentado que POSIX puede ser demasiado restrictivo en comparación con otros enfoques más modernos, sigue siendo una especificación importante para garantizar la portabilidad y la interoperabilidad entre sistemas operativos Unix y Unix-like.

En resumen, la historia de los sistemas operativos POSIX es una historia de colaboración y estandarización en la comunidad informática, destinada a hacer que los sistemas Unix y Unix-like sean más portables y compatibles entre sí. Aunque ha habido críticas y desafíos a lo largo del camino, POSIX sigue siendo una parte fundamental del paisaje informático actual.


<a href="https://ibb.co/dK85crN"><img src="https://i.ibb.co/F7RDWKQ/unix.jpg" alt="unix" border="0"></a>



### 2) Definición de los S.O. POSIX
Los sistemas operativos POSIX son aquellos que se adhieren a un conjunto de estándares establecidos por el IEEE, diseñados para garantizar la portabilidad y compatibilidad entre diversos sistemas Unix y Unix-like. Estos estándares definen una interfaz común para funciones fundamentales del sistema operativo, como la gestión de procesos y archivos, así como las llamadas al sistema.

Los sistemas POSIX se basan en los principios desarrollados en Unix, pero están diseñados para ser independientes de la plataforma, lo que permite su implementación en una variedad de arquitecturas de hardware y sistemas informáticos. Esto facilita la portabilidad y la compatibilidad entre diferentes sistemas operativos POSIX, lo que a su vez simplifica el desarrollo y la migración de aplicaciones entre ellos.

Ejemplos de sistemas operativos POSIX incluyen Linux, FreeBSD, macOS y varias variantes comerciales de Unix como Solaris y AIX. Estos sistemas implementan las especificaciones POSIX de manera que las aplicaciones escritas para uno de ellos puedan ejecutarse en otros sistemas POSIX con mínimas o ninguna modificación requerida.


### 3) Elementos de los S.O. POSIX
Los sistemas operativos POSIX se definen por un conjunto de estándares que establecen una serie de elementos esenciales para asegurar la portabilidad y compatibilidad entre diversos sistemas Unix y Unix-like. Entre estos elementos se encuentran:

* Llamadas al sistema: Estándares que determinan cómo los programas interactúan con el núcleo del sistema operativo, facilitando funciones como la gestión de procesos y archivos.

* Interfaz de línea de comandos: Proporciona una forma estándar para que usuarios y desarrolladores interactúen con el sistema a través de comandos escritos en intérpretes de comandos como Bash o Zsh.

* Gestión de procesos: Define cómo se crean, ejecutan, suspenden, reanudan y terminan los procesos.

* Gestión de archivos: Establece operaciones estándar para la creación, apertura, lectura, escritura, cierre y eliminación de archivos y directorios.

* Redirección y tuberías: Normativas que permiten redirigir la entrada y salida estándar de un programa y crear tuberías para la comunicación entre procesos.

* Gestión de señales: Especifica cómo se manejan las señales, que son mecanismos de comunicación asíncrona entre procesos.

* Entorno de ejecución: Define el entorno estándar en el que se ejecutan los programas, incluyendo variables de entorno y argumentos de línea de comandos.

* Herramientas y utilidades estándar: Incluye un conjunto de herramientas y utilidades de línea de comandos estándar, como grep, sed y awk, para realizar tareas comunes de manera consistente.
