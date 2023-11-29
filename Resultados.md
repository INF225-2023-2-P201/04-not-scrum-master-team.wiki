## Resultados Sprint Backlog 1

* Simulación de red:
Se crea la red a través del simulador Cisco Packet Tracer:
[Red simulada](https://github.com/INF225-2023-2-P201/04-not-scrum-master-team/blob/main/Proyecto_ISW.pkt)
![image](https://github.com/INF225-2023-2-P201/04-not-scrum-master-team/assets/104530048/d3f9ec8f-2de0-4121-aeda-8457b02848e5)

* Creación y llenado de la base de datos:
Se crea la base de datos usando phpMyAmdin y MySQL, definiendo los dispositivos que participaran en la red
![imagen](https://github.com/INF225-2023-2-P201/04-not-scrum-master-team/assets/74474110/c9f32da7-a9f9-470b-a11b-f54599b63959)
![imagen](https://github.com/INF225-2023-2-P201/04-not-scrum-master-team/assets/74474110/38a796ef-b8a3-4358-b3ee-2783de17b923)
![WhatsApp_Image_2023-10-08_at_4 30 44_PM](https://github.com/INF225-2023-2-P201/04-not-scrum-master-team/assets/135288936/dc7d39da-6a2e-49a6-8cc4-7cc473dcf380)
![WhatsApp_Image_2023-10-08_at_4 30 24_PM](https://github.com/INF225-2023-2-P201/04-not-scrum-master-team/assets/135288936/03f86361-3778-4a72-81c5-4754dd5c2db6)
![image](https://github.com/INF225-2023-2-P201/04-not-scrum-master-team/assets/135288936/78ccfdcd-3803-4470-8d61-79e58712d797)
![firewall](https://github.com/INF225-2023-2-P201/04-not-scrum-master-team/assets/135288936/ad61bf0f-a3fd-4b4e-a0b2-fcd5f39eee8f)
![router](https://github.com/INF225-2023-2-P201/04-not-scrum-master-team/assets/135288936/08310048-d16b-48ce-b74b-0aecbdd9937b)


## Resultados Sprint Backlog 2

# Instalación de spaCy

Este tutorial te guiará a través del proceso de instalación de la librería spaCy en tu sistema. spaCy es una poderosa librería de procesamiento de lenguaje natural (NLP) que te permitirá realizar tareas de procesamiento de texto de manera eficiente.

## Prerrequisitos

Antes de comenzar con la instalación de spaCy, asegúrate de tener instalado Python en tu sistema. Puedes descargar Python desde [python.org](https://www.python.org/downloads/) e instalarlo siguiendo las instrucciones adecuadas para tu sistema operativo.

## Pasos para la instalación

Sigue estos pasos para instalar spaCy en tu entorno de desarrollo:

1. **Creación de un entorno virtual (opcional pero recomendado):** Se recomienda crear un entorno virtual para mantener las dependencias del proyecto aisladas de otras instalaciones de Python. Utiliza el siguiente comando para crear un entorno virtual:

   ```bash
   python -m venv myenv
   ```

   Donde `myenv` es el nombre que desees darle a tu entorno virtual.

2. **Activación del entorno virtual (opcional):** Si has creado un entorno virtual en el paso anterior, actívalo usando el comando adecuado para tu sistema operativo:

   - En Windows:

     ```bash
     myenv\Scripts\activate
     ```

   - En macOS y Linux:

     ```bash
     source myenv/bin/activate
     ```

3. **Instalación de spaCy:** Ahora puedes instalar spaCy usando pip. Ejecuta el siguiente comando:

   ```bash
   pip install spacy
   ```

4. **Descarga de modelos de idioma (opcional pero recomendado):** spaCy proporciona modelos preentrenados para varios idiomas. Puedes descargar un modelo de idioma utilizando el siguiente comando, reemplazando `idioma` con el idioma que necesites (por ejemplo, `es` para español):

   ```bash
   python -m spacy download idioma
   ```

   Por ejemplo, para descargar el modelo de idioma español (que es el necesario para el buen uso del software), ejecuta:

   ```bash
   python -m spacy download es
   ```

## Verificación de la instalación

Para verificar que spaCy se ha instalado correctamente, puedes ejecutar el código fuente.

## Versión 1 del código
Para esta versión de nuestro código se definieron las instrucciones para permitir o denegar el paso de información de un nodo a otro. El código correspondiente a esta entrega puede ser visto a través de este [link](https://github.com/INF225-2023-2-P201/04-not-scrum-master-team/blob/main/LengNaturalEspV1.py)

## Sintaxis del código
Para el correcto funcionamiento del código se necesita seguir una sintaxis al realizar la petición de lenguaje natural la cual es la siguiente.
* Se necesita que el mensaje contenga como verbo principal permitir/acceder para permitir el paso de información o denegar/bloquear para denegar el paso información.
* Se necesita un adjetivo el cual puede ser "saliente" o "entrante", esto para señalar si se bloquea o permite la informacion saliente o entrante de los nodos.
* Se necesitan señalar los 2 nodos que van a ser afectados por la instrucción, la forma de señalarlos puede ser a través de la ip correspondiente a los nodos o a través del nombre de este nodos, también puede ser una combinación de estos 2(señalando primero la ip de un nodo y después el nombre del otro nodo)

Un ejemplo de instrucción puede ser el siguiente: denegar todo el tráfico entrante del nodo Usuario a google


## Resultados Sprint Backlog 3
* Desarrollo de diccionario que ayuda a traducir el lenguaje natural a lenguaje cisco de manera automática y precisa.
![Captura de pantalla 2023-10-29 212107](https://github.com/INF225-2023-2-P201/04-not-scrum-master-team/assets/74377697/a89a80f1-ec2f-4fc8-a2c8-4c9647581454)

* Ejemplo del uso de diccionario.
https://youtu.be/z0Wbh-7ArfM

## Versión 2 del código
Para esta versión de nuestro código se definieron las instrucciones de edición de vlan y cambio de ip de dispositivos. El código correspondiente a esta entrega puede ser visto a través de este [link](https://github.com/INF225-2023-2-P201/04-not-scrum-master-team/blob/main/LengNaturalEspV2.py)

## Sintaxis del código 
* Para la edición de vlan, se debe ingresar la intención de la siguiente manera
"crear una VLAN llamada VLAN1 y agregarla a las interfaces FastEthernet0/1 y FastEthernet0/2"

Recordar que al ingresar el nombre de vlan, debe ser tal que "VLAN<nro de vlan>" y las interfaces deben ser las asociadas a la red que se mostró en el hito 1.

* Para el cambio de ip, se debe ingresar la inteción de la siguiente manera
"cambiar ip de <Numero IP/Nombre host> a <IP a designar>" 

Se debe tener cuidado con el nombre del host, debe ser exacto al de la red.

## Resultados Sprint Backlog 4
* Desarrollo de una interfaz que recibe peticiones y además da acceso a ellas para poder visualizarlas.
![Captura de pantalla 2023-10-29 212704](https://github.com/INF225-2023-2-P201/04-not-scrum-master-team/assets/74377697/62b23b6a-79e0-4f63-868f-97f95c35a365)
![Captura de pantalla 2023-10-29 212518](https://github.com/INF225-2023-2-P201/04-not-scrum-master-team/assets/74377697/de6f987f-ae79-4416-9d11-c14bf1ea388e)

* Ejemplo del funcionamiento de la interfaz y el historial de peticiones
https://youtu.be/oC7CeJSXW9Y

* Repositorio del proyecto en django para la interfaz y base de datos
https://github.com/paein27/ProyectoIngesoft

## Resultados Sprint Backlog 5
Se puedo completar las tareas impuestas en el sprint backlog, como resultado se pudo hacer la integración de todos los elementos a través de Django: interfaz; base de datos; SW de traducción. La página registra y almacena las peticiones en esta actualización, no las intenciones como se había hecho anteriormente, y se visualizan las configuraciones en la red:
![image](https://github.com/INF225-2023-2-P201/04-not-scrum-master-team/assets/104530048/9c444fd4-ef19-4601-9e36-63c5c1ef5047)
![image](https://github.com/INF225-2023-2-P201/04-not-scrum-master-team/assets/104530048/6019d2ac-7a5c-4eb1-aad3-4eee8df3f430)
![image](https://github.com/INF225-2023-2-P201/04-not-scrum-master-team/assets/104530048/94ab308f-fcd2-4586-b689-01cbaa833f4a)
![image](https://github.com/INF225-2023-2-P201/04-not-scrum-master-team/assets/104530048/95a65977-e27c-4def-9a42-6d14dfe93725)
![image](https://github.com/INF225-2023-2-P201/04-not-scrum-master-team/assets/104530048/fb033e17-e54a-4029-a65e-d9f9ad6ff612)
![image](https://github.com/INF225-2023-2-P201/04-not-scrum-master-team/assets/104530048/b26510b2-08d8-4a93-b069-bc1b2197a8bc)




