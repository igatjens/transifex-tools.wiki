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