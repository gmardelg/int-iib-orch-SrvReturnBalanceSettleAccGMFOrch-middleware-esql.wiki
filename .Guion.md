# Tabla de Contenido

- [Descripcion de Entrega o Cambio](#descripción-de-entrega-o-cambio)
  - [Glosario](#glosario)
  - [Prerrequisitos](#prerrequisitos)
  - [Configuracion de Objetos MQ](#configuración-de-objetos-mq)
  - [Configuracion Base de Datos](#configuración-base-de-datos)
  - [Despliegue de Componente de Configuracion en WSRR](#despliegue-de-componente-de-configuración-en-wsrr)
  - [Despliegue de los Componentes de la Solución](#despliegue-de-los-componentes-de-la-solución)
  - [Configuracion Consumo de Servicios REST](#configuración-consumo-de-servicios-rest)
- [DESCRIPCIÓN DEL PROCEDIMIENTO DE REVERSO](#descripción-del-procedimiento-de-reverso)  
  - [Restauracion de los Componentes de la Solución](#restauración-de-los-componentes-de-la-solución)
  - [Restauracion de Objetos MQ](#restauración-de-objetos-mq)
  - [Restauracion Base de Datos](#restauración-base-de-datos)
  - [Restauracion de Componente de Configuracion en WSRR](#restauración-de-componente-de-configuración-en-wsrr)

## Descripcion de Entrega o Cambio

Guión de montaje para el paso entre ambientes del Banco Popular para el requerimiento que corresponde a los servicios de SrvDebitToAccountOrch:

Servicio encargado de orquestar los pagos dirigidos a una compra realizada con una TC

## Glosario

NOTA: Para la correcta ejecución de los comandos que hacen parte del guión de montaje y sus anexos, se debe realizar el reemplazo de las siguientes palabras clave con el valor adecuado para cada ambiente:

BROKERNAME: Reemplazar por el nombre de la instancia de IBM Integration Bus creada para el ambiente donde se ejecutarán los comandos.

GRUPOEJECUCION: Reemplazar por el nombre del grupo de ejecución donde se desplegaran las aplicaciones.

WSRRURL: Reemplazar por la URL del ambiente de WSRR donde se realizará el despliegue.

WSRRUSER: Reemplazar por nombre de usuario usado para conectarse a WSRR.

QMNAME: Reemplazar por el nombre el Queue Manager creada para el ambiente donde se ejecutarán los comandos.

DBUSER: Reemplazar por el nombre de usuario usado para conectarse a la base de datos.

FOLDERPATH: Reemplazar por la ruta base donde reposa la documentación, scripts y fuentes ubicada en el directorio de SVN: 


## Prerrequisitos

Para el montaje de los servicios de SrvDebitToAccountOrch que cubren los escenarios descritos en el numeral *2. Descripción de entrega o cambio*, es necesario tener desplegados previamente los componentes comunes descritos a continuación:

|**Componente**|**Descripcion**|**Ruta del Guion de instalacion**|**Servidor de Integracion en el cual desplegar**|
| :-: | :-: | :-: | :-: |
|<p>GlobalCacheJava</p><p>GlobalCache</p>|Librerías comunes de la nueva arquitectura|svn://10.200.156.33/REPOSITORIO_SISTEMAS_INTEGRACION/BUS/PRODUCCION/DESPLIEGUES/DESPLIEGUES_PR/BUS/Commons/GlobalCacheJava|BPOPADL|
|Commons|Librerías comunes de la nueva arquitectura|svn://10.200.156.33/REPOSITORIO_SISTEMAS_INTEGRACION/BUS/PRODUCCION/DESPLIEGUES/DESPLIEGUES_PR/BUS/Commons/Commons|BPOPADL|
|CommonRestLib|Librerías comunes de la nueva arquitectura|svn://10.200.156.33/REPOSITORIO_SISTEMAS_INTEGRACION/BUS/PROYECTOS/Proyectos/Z_Canales/Lineamientos/Commons_REST/CommonRestLib|BPOPADL|


- Cada archivo .bar generado se debe configurar con 25 instancias adicionales.
- Para realizar la instalación se debe validar que el directorio donde se requieran colocar los archivos ejecutables, tenga permisos de ejecución del usuario mqsi.
- El componente se debe desplegar en el grupo de ejecución: BPOPADL


## Configuracion de Objetos MQ

Utilizando una herramienta de transferencia de archivos remota (p.e: WinSCP) conectarse al servidor de IIB con el usuario mqsi y copiar los scripts de configuración de objetos MQ: 

MQ-SrvDebitToAccountOrch.mq y Verify_MQ-SrvDebitToAccountOrch.mq que se encuentran en el directorio */FOLDERPATH/MQ*.

1. Utilizando la consolaSSH (Putty) asignar permisos (775) sobre los scripts en el servidor.
1. Utilizando la consolaSSH (Putty) ejecutar los siguientes comandos como usuario mqsi:

runmqsc QMNAME  < /FOLDERPATH/*MQ-SrvDebitToAccountOrch.mq* |tee MQ-SrvDebitToAccountOrch.log

runmqsc QMNAME  < /FOLDERPATH/Verify_MQ-SrvDebitToAccountOrch.mq |tee Verify_MQ-SrvDebitToAccountOrch.log

1. Verificar que los dos scripts no generen errores.
1. Descargar los archivos MQ-SrvDebitToAccountOrch.log y Verify_MQ-SrvDebitToAccountOrch.log que se generan en el punto 2 como soporte de evidencias del despliegue.

## Configuracion Base de Datos

N/A

## Despliegue de Componente de Configuracion en WSRR

N/A

## Despliegue de los Componentes de la Solucion

*(configuracion bar en propiedades que lo requiera)*

Utilizando una herramienta de transferencia de archivos remota (Ej, WinSCP) conectarse al servidor de IIB con el usuario mqsi y copiar el archivo de despliegue *SrvDebitToAccountOrch.bar* que se encuentran en el directorio */FOLDERPATH/BAR*.

Utilizando la consolaSSH (Putty)  asignar permisos (775) sobre cada archivo de despliegue en el servidor.

Se debe validar/ajustar el valor de los parámetros en el archivo .properties (**SrvDebitToAccountOrch.properties**), de acuerdo con la necesidad que se tenga en el respectivo ambiente en donde se desplegará el presente servicio. Para ambiente de desarrollo tendríamos los siguientes parámetros/variables a configurar como mínimo, cuyos valores deberán ajustarse en QA y Producción de acuerdo con los requerimientos no funcionales de cada ambiente.

| **Parametro / Variable** | **Valor Sugerido** | **Descripcion** |
|---|---|---|
| bancopopular.service.orq.DebitToAccount_Orch1#additionalInstances | <ul><li>**DEV:** 25</li><li>**QA:** 25</li><li>**PRD:** 25</li></ul> | Instancias Adicionales |
| bancopopular.service.orq.DebitToAccount_Orch2#additionalInstances | <ul><li>**DEV:** 25</li><li>**QA:** 25</li><li>**PRD:** 25</li></ul> | Instancias Adicionales |

Utilizando la consola SSH (Putty) ejecutar los siguientes comandos como usuario mqsi: 

mqsideploy *BROKERNAME* -e *GRUPOEJECUCION* -a */FOLDERPATH/SrvDebitToAccountOrch.bar* -w 200 | tee BAR_REVERSE_SrvDebitToAccountOrch.log

Descargar los archivos *BAR_SrvDebitToAccountOrch.log* y que se generan como soporte de evidencias.

## Configuracion Consumo de Servicios REST

N/A

# DESCRIPCION DEL PROCEDIMIENTO DE REVERSO

## Restauracion de los Componentes de la Solucion

Utilizando la consola SSH (Putty) ejecutar los siguientes comandos como usuario mqsi: 

mqsideploy *BROKERNAME*  -e  *GRUPOEJECUCION* -d SrvDebitToAccountOrch -w 200 | tee BAR_REVERSE_SrvDebitToAccountOrch.log

Descargar los archivos *BAR_REVERSE_SrvDebitToAccountOrch.log que se generan como soporte de evidencia.

## Restauracion de Objetos MQ

Utilizando una herramienta de transferencia de archivos remota (Ej, WinSCP) conectarse al servidor de IIB con el usuario mqsi y copiar los scripts de configuración de objetos MQ: Reverse_MQ-SrvDebitToAccountOrch.mq y Verify_MQ-SrvDebitToAccountOrch.mq que se encuentran en el directorio */FOLDERPATH/MQ*.

1. Utilizando la consolaSSH (Putty) asignar permisos (775) sobre los scripts en el servidor.
1. Utilizando la consolaSSH (Putty) ejecutar los siguientes comandos como usuario mqsi:

runmqsc QMNAME  < /FOLDERPATH/Reverse_MQ-SrvDebitToAccountOrch.mq |tee Reverse_MQ-SrvDebitToAccountOrch.log

runmqsc QMNAME  < /FOLDERPATH/Verify_MQ-SrvDebitToAccountOrch.mq |tee Verify_MQ-SrvDebitToAccountOrch.log

1. Verificar que los dos scripts no generen errores.
1. Descargar los archivos Reverse_MQ-SrvDebitToAccountOrch.log y Verify_MQ-SrvDebitToAccountOrch.log que se generan en el punto 2 como soporte de evidencias del despliegue.

## Restauracion Base de Datos

N/A

## Restauracion de Componente de Configuracion en WSRR

N/A