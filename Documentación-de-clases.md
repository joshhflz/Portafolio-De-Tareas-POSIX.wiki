# Sesión 1 Lunes 15 de Enero del 2024

En la primera clase, el profesor se presento nuevamente ante el grupo y nos detalló el plan de estudios junto con la estructura de evaluación que aplicaríamos durante el semestre. Además, nos asignó la tarea de investigar una distribución de Linux.

## Distribución Linux 
Investigué una distribución de Linux llamada Ubuntu. Es una distribución de código abierto basada en Debian y es una de las más populares y ampliamente utilizadas. Decidí explorar Ubuntu porque había escuchado que es muy amigable para los nuevos en esto y ofrece una amplia gama de software preinstalado, lo que facilita la transición al mundo de Linux. Después de investigar un poco más, descubrí que Ubuntu tiene una comunidad activa que proporciona soporte y actualizaciones regulares, lo que me brinda confianza en su estabilidad y seguridad. Además, me atrajo su compromiso con la accesibilidad y la inclusión, lo que significa que es una opción viable para una variedad de usuarios, independientemente de sus necesidades o habilidades técnicas. En resumen, elegí Ubuntu como mi distribución de Linux para investigar porque parece ofrecer una combinación sólida de facilidad de uso, estabilidad y soporte comunitario.

# Sesión 2 Miércoles 17 de Enero del 2024

En la siguiente sesión, cada uno de nosotros compartió las características de las distribuciones de Linux que investigamos. Fue interesante escuchar las diferentes opciones que existen y cómo cada una tiene sus propias fortalezas y enfoques. Después de esa discusión, el profesor nos enseñó algunos comandos básicos que se utilizan tanto en Windows como en Linux.

Uno de los comandos que aprendimos en Windows fue "TASKLIST", que muestra una lista de los procesos en ejecución, y "TASKKILL", que permite terminar un proceso específico.

En cuanto a Linux, aprendimos sobre "ps", que muestra información sobre los procesos en ejecución, y "kill", que se utiliza para finalizar un proceso. Estos comandos son fundamentales para administrar y controlar los procesos en un sistema Linux a través de la línea de comandos.

``` Windows TASKLIST TASKKILL

Linux ps kill CLI - Bash - Terminal - Prompt

uname 
```   
😄 😺 

y después de esto nos dejó de actividad hacer los ejercicios del PDF: [ExamenPracticoComandosParcial1].

# Sesión 3 Lunes 22 de Enero del 2024

En la sesión 3, nos dirigimos al pizarrón para escribir los comandos que habíamos practicado previamente del documento "examen práctico". Fue una experiencia práctica bastante útil, ya que nos permitió repasar y reforzar nuestros conocimientos sobre los comandos que serían evaluados. Después, el profesor nos explicó cómo utilizar esos comandos en la terminal de Ubuntu, lo cual fue muy instructivo. 

# Sesión 4 Miércoles 24 de Enero del 2024


En la 4rta clase, el profesor nos brindó una útil lección sobre cómo emplear los comandos básicos para navegar con mayor destreza en la terminal de Ubuntu. Nos guió a través de una serie de ejemplos prácticos para ilustrar cómo desplazarnos por el sistema de archivos.

Aprendimos a utilizar comandos como "cd" para cambiar de directorio. Por ejemplo, para acceder al directorio "desktop" dentro del usuario "tuxtter", escribimos: "cd /home/tuxtter/desktop".

También exploramos cómo moverse entre directorios utilizando la notación de puntos "..". Por ejemplo, si nos encontramos en el directorio "juegos" y queremos retroceder dos niveles hasta llegar al directorio "tuxtter", usamos: "cd ../../tuxtter".

Además, practicamos la manipulación de rutas absolutas y relativas. Por ejemplo, si queremos acceder al archivo "file.exe" ubicado en el directorio "desktop" del usuario "tuxtter", podemos usar una ruta relativa: "../../tuxtter/desktop/file.exe".

```   
/ /home tuxtter desktop
jhon peter Desktop juegos
../../../txt/desktop/file.exe /usr /bin /etc /root cd/home peter ../tuxtter/desktop/file.exe

```   


# Sesión 5 Lunes 29 de Enero del 2024

En la sesión 5, el profesor nos instruyó sobre el uso de los comandos para otorgar permisos a carpetas o archivos en la terminal de Ubuntu. Nos explicó los conceptos fundamentales de los permisos de lectura, escritura y ejecución.

Utilizamos el comando "chmod" para modificar los permisos. Con este comando, podemos asignar o quitar permisos de lectura (r), escritura (w) y ejecución (x) para el propietario, el grupo y otros usuarios.

Además, aprendimos sobre la representación octal de los permisos, donde cada dígito representa los permisos para el propietario, el grupo y otros usuarios, respectivamente. Los valores posibles van de 0 a 7, donde:

* 4 representa permisos de lectura (r).
* 2 representa permisos de escritura (w).
* representa permisos de ejecución (x).

Por ejemplo, para otorgar permisos de lectura y escritura al propietario, permisos de lectura al grupo y ningún permiso a otros usuarios, usaríamos el comando: "chmod 640 archivo".

```  
ch mod r w x chown 4 2 1

octal user grove others 0-7 u g o 
```   


# Sesión 6 Miércoles 31 de Enero del 2024

Nos dedicamos a hacer nuestros 18 bash script.

# Sesión 7 Miércoles 7 de Febrero del 2024

Nos familiarizamos con comandos relacionados con la gestión del sistema de archivos, como "cd" para cambiar de directorio, "chmod" para cambiar los permisos de archivos y carpetas, "ls" para listar el contenido de un directorio, "chown" para cambiar el propietario de archivos y "pwd" para mostrar la ruta del directorio actual.

```  
FileSystem Permisos cd chmod ls chown pwd cat

Editores utilidades paginadores vi . vim date more nano ifconfig less pico ip address tail edit head emacs

tail file.txt head file.txt

tail -f file.txt

grep "Mendoza"

case sensitive 
```   





# Sesión 8 Lunes 19 de Febrero del 2024

Practicamos el uso de los comandos "tail" y "head" para visualizar las últimas y primeras líneas de un archivo respectivamente:

```  
tail file.txt
head file.txt
```  
```
tail -f file.txt
  
```
Exploramos cómo utilizar "grep" para buscar patrones en archivos de texto, con la opción de ser "case sensitive" o no.
  
# Sesión 9 Miércoles 21 de Febrero del 2024

Hicimos el Examen de POSIX 1er Parcial
