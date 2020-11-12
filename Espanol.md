- [Obtener token](#obtener-token)
- [Cliente de transifex](#cliente-de-transifex)
  * [Instalación](#instalación)
  * [Actualización](#actualización)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


# Obtener token

Lo primero que debe hacer es obtener un token para iniciar sesión en transifex desde la terminal. El cliente necesita un token API Transifex para autenticarse. Si aún no tiene un token, puede generar uno en https://www.transifex.com/user/settings/api/.

El token es una credencial de acceso a su cuenta de transifex, sea cuidadoso y no la comparta con nadie.

# Cliente de transifex

`transifex-client` se usa herramienta para terminal que permite administrar los recursos de transifex.

## Instalación

Se instala con los siguiente comandos.

`sudo apt install python-pip git`

`sudo pip install transifex-client`

## Actualización

Para actualizar el cliente, ejecute:

`pip install --upgrade transifex-client`

También puede ver qué versión del cliente está ejecutando actualmente con este comando:

`tx --version`

## Configuración de conexión del cliente

Ejecute el siguiente comando y pegue el token de transifex cuando lo solicite.

`tx init --skipsetup`

El archivo **`~/.transifexrc`** contiene el token y sus credenciales de acceso a transifex, sea cuidadoso y no lo comparta con nadie.

# Repositorio de traducciones

El repositorio de traducciones es simplemente una carpeta que contiene los archivos de configuración, los script (ejecutables) y las traducciones.

## Crear repositorio

Cree una carpeta donde vaya a guardar las traducciones y descargue el software de transifex-tools con el siguiente comando.

`git clone https://github.com/igatjens/transifex-tools.git`

Luego, para dar permisos de ejecución a los scripts, ejecute el siguiente comando.

`cd transifex-tools/ && chmod +x *.sh`

## Archivos de configuración
### project.conf
Es un archivo de texto que contiene el nombre del proyecto en Transifex y la URL correspondiente en el siguiente formato.

`Nombre del proyecto = URL`

Recuerde que Transifex está organizado con la siguiente jerarquía.
Equipo
  |--Proyecto
     |--Recursos
        |--Idioma


### os_translations.conf