Comando: ip | Descripción: Muestra todas las interfaces asociadas a la IP address | Ejemplos: ip -4 addr
Parámetros: (i)> muestra y modifica las interfaz de la red, (addr/a)> mostrar y modificar protocolos, (r): mostrar y alterar la tabla de rutas, (n): mostrar y manipular objetos vencinos
-----------------------------------------------------------------------------------------------------------------------------
Comando: lsb_release | Parámetros: -v: Muestra la version LSB, -i;--id: muestra la cadena string del distribuidor, -d;--description: muestra la linea de cadena de texto de la distribucion. | Descripción:  muestra una distribucion específica de información | Ejemplos: lsb_release -a
-----------------------------------------------------------------------------------------------------------------------------
Comando: exit | Parámetros: N/A | Descripción: se usa para salir de la ventana de shell que se está ejecutando | Ejemplos: $exit
-----------------------------------------------------------------------------------------------------------------------------
Comando: clear | Parámetros: N/A | Descripción: Sirve para borrar toda la información o data escrita en el shell | Ejemplos:  $ clear
-----------------------------------------------------------------------------------------------------------------------------
Comando: pwd | Parámetros: -L: muestra el path simbólico, -P: muestra el path actual  | Descripción: muestra los paths de diferentes archivos | Ejemplos: /logs$ /bin/pwd
-----------------------------------------------------------------------------------------------------------------------------
Comando: /home | Parámetros:N/A | Descripción: Hace la redireccion al inicio | Ejemplos: /home
-----------------------------------------------------------------------------------------------------------------------------
Comando: touch | Parámetros: -a: puede acceder a algún documento, -c: es usado para crear o no un archivo, -c-d: usado para accesar y modificar el tiempo,  -m: es usado para cambiar la modificación del tiempo, -: es usado para reemplazar un archivo con otro, -t: esto es usado para crear un archivo usando un tiempo específico  | Descripción: es un comando usado para crear, cambiar y modificar el tiempo de un archivo | Ejemplos: touch Doc1
-----------------------------------------------------------------------------------------------------------------------------
Comando: cat | Parámetros: N/A | Descripción: es usada para leer archivos sin editarlos, puede crear, ver y concatenar archivos | Ejemplos:  $cat file 1file2
-----------------------------------------------------------------------------------------------------------------------------
Comando: apt| Parámetros: apt update: es básicamente una base de datos que contiene los registros de actualizaciones de los paquetes de todos los repositorios disponibles y habilitados dentro del sistema, apt full-upgrade: es para remover los paquetes instalados, apt install: este es para instalar los paquetes, apt remover: esta sirve para remover algún paquete instalada, apt autoremove: cuando un paquete depende de otro en el sistema, o algún paquete externo, este comando ayuda a instalar esos otros paquetes, apt list: este comando permite mostrar todas las listas de paquetes, incluyendo información de versiones, arquitecturas,etc, apt search: permite buscar algún paquete en específico, apt show: muestra la información de cada paquet, sus dependencias, tamaño, etc. 
----------------------------------------------------------------------------------------------------------------------------
Comando: top | Parámetros: N/A | Descripción: muestra el estado del sistema y la lista de procesos en ejecución | Ejemplo: tiempo real los procesos
----------------------------------------------------------------------------------------------------------------------------
Comando: htop | Parámetros: N/A | Descripción:visor de procesos para linux similar al comando top, pero mejor visible para el usuario | Ejemplos: moverse horizontal y vertical
----------------------------------------------------------------------------------------------------------------------------
Comando: ps | Parámetros: -e: visualiza info de todos los procesos, -j visualiza info del PGID y SID, -l: visualiza info demás sobre los procesos, -f visualiza parámetros del proceso, -a muestra los procesos de otros usuarios, -N niega el efecto de cualquier opcion no guardada, -x: muestra procesos no controlados por un terminal, -u pepe puede visualizar informacion de los usuarios pepe,  | Descripción: muestra procesos actuales del sistema | Ejemplos: ps -u root -N
----------------------------------------------------------------------------------------------------------------------------
Comando: kill | Parámetros: -9 -1: mata todos los procesos, -1: muestra lista de todas las señales posibles, 0: cierra todos los procesos excepto el de shell, -2: interrumpe procesos, se genera con la instrucción Ctrl + C, %1 mata el proceso 1, -9 $$ shell para salir sin guardar el historial de comandos | Descripción: comando para enviar una señal para terminar un proceso 
----------------------------------------------------------------------------------------------------------------------------
Comando: History | Parámetros: grep Update: busca todos los comandos que hayan usado el termino update | Descripción: muestra el historial de todos los comandos utilizados en el terminal | Ejemplos: history 7
----------------------------------------------------------------------------------------------------------------------------
Comando: Pstree | Parámetros: -a: muestra la linea de comandos utilizada, -g: muestra procesos agrupados,  | Descripción: Comando para ver árbol de procesos activos|
----------------------------------------------------------------------------------------------------------------------------
Comando: Neofetch | Parámetros: N/A | Descripción: Colectará información del escritorio o servidor 
----------------------------------------------------------------------------------------------------------------------------
Comando: ls | Parámetros: -a: muestra archivos del directorio actual, -t: ordena archivos por fecha de modificacion, -X: ordena archivos por extensión, -l: muestra info sobre el usuario, grupo, permisos, tamaño, fecha y hora de creación, -R: muestra el contenido de todos los subdirectorios de forma recursiva, -S: ordena resultados por tamaño de archivo | Descripción: listará archivos y directorios de la ruta que especifique o que encuentre el usuario | 
----------------------------------------------------------------------------------------------------------------------------
Comando: mkdir | Parámetros: N/A | Descripción: es usado para crear un nuevo subdirectorio o carpeta en el sistema de archivos | Ejemplos: mkdir Carlos
----------------------------------------------------------------------------------------------------------------------------
Comando: cd | Parámetros: N/A | Descripción: es usado para cambiar directorio de trabajo 
----------------------------------------------------------------------------------------------------------------------------
Comando: | Parámetros: | Descripción: | Ejemplos: 
----------------------------------------------------------------------------------------------------------------------------
Comando: pacman | Parámetros: -Syu: se encarga de actualizar el software, -Syuu: este comando fuerza la actualización de los paquetes, -Ss -paquete-: busca el paquete especifico por medio del parametro, -Qs paquete: este busca un paquete ya instalado para mostrar la informacion, -S paquete1 paquete2: este comando instala varios paquetes a la vez, -Sw paquet1e: este descarga un paquete sin cuestion de instalarlo desde un inicio, -R paquete1: este comando desisntala el paquete especificado por el parametro, paccache -r: este comando a diferencia de los otros borra  | Descripción: pacman es un comando que se encarga de gestionar todos los paquetes de todas las aplicaciones
----------------------------------------------------------------------------------------------------------------------------
Comando: ssh | Parámetros: N/A | Descripción: este comando provee comunicacion encriptada y segura entre dos sistemas sobre la red la cual no es segura | Ejemplos: ssh miusuario@nombreservidor.nombredominio
----------------------------------------------------------------------------------------------------------------------------
Comando: cat/proc/meminfo | Parámetros: N/A | Descripción: este comando funciona para observar el contenido que tiene un archivo, tales como los buffers, memoria, etc. | Ejemplos: N/A
----------------------------------------------------------------------------------------------------------------------------
Comando: cat/proc/sys/vm/swappiness | Parámetros: N/A | Descripción: este comando ubica fácilmente un archivo swap y su paso | Ejemplos: N/A
----------------------------------------------------------------------------------------------------------------------------
Comando: sudo | Parámetros: mkdir, apt install, apt-get, apt-update, mount | Descripción: este comando permite que los usuarios puedan ejecutar programas con los privilegios de seguridad tipo root| Ejemplos: sudo install netbeans, sudo apt install gnome, sudo mount, sudo apt-update
----------------------------------------------------------------------------------------------------------------------------
Comando: hostname | Parámetros: --fqdn, -i, -f, -a | Descripción: este comando funciona para establecer, obtener info, cambiar nombres etc de un equipo, además de la información propia del sistema| Ejemplos: N/A
----------------------------------------------------------------------------------------------------------------------------
Comando: apt | Parámetros: list, search, install, autoremove, update, upgrade, full-upgrade, edit-sources | Descripción: apt es un comando que de manera general se encarga de la instalación y eliminacion de paquetes/programas | Ejemplos: apt install glances, apt update, apt install netbeans
----------------------------------------------------------------------------------------------------------------------------
Comando: echo | Parámetros: N/A| Descripción: este comando se utiliza para obtener la información de la versión de control del shell instalado | Ejemplos: N/A
----------------------------------------------------------------------------------------------------------------------------
Comando: chmod| Parámetros: 777, 755, u, -c, -f, -R, -rwx, 666 | Descripción: este comando se encarga de cambiar los permisos de los archivos o directorios, cambiando reglas y demás para así definir un nuevo rol al usuario sobre el archivo que se desea acceder | Ejemplos: chmod 777 carlos(nombre carpeta), chmod -R 755 miarchivo, chmod 755 miarchivo.txt, 
----------------------------------------------------------------------------------------------------------------------------
Comando: df | Parámetros: -h, -i, -a, -all | Descripción: este comando tiene la función de informar el espacio total, ocupado o incluso libre de toda la información de sistema | Ejemplos:df -h, df -i, df -a




