Taller: Configuración de SSH

Introducción
Este laboratorio tiene como objetivo principal la implementación de una infraestructura segura mediante el protocolo SSH. Se busca establecer una conexión cifrada entre un cliente y un servidor para realizar tareas de administración y consumo de servicios internos de forma protegida.

Objetivos del Laboratorio
Generar y gestionar pares de llaves criptográficas (RSA/Ed25519).
Configurar un servidor remoto para permitir acceso mediante llaves públicas.

Paso 1: Criptografía Asimétrica 
Se generó el par de llaves para evitar el uso de contraseñas inseguras:
<img width="405" height="42" alt="image" src="https://github.com/user-attachments/assets/be86dec7-b54c-4c88-a2b4-e412cf0dbdc6" />

Paso 2: Creación del Túnel Seguro
Para conectar el servicio remoto con el entorno local, se diseñó el siguiente túnel:

<img width="431" height="30" alt="image" src="https://github.com/user-attachments/assets/5687b715-68ec-48de-b070-d4c63ac9dd91" />

Paso 3: Script de Validación

<img width="498" height="283" alt="image" src="https://github.com/user-attachments/assets/5a15db08-317e-4833-ae11-974fad1294ff" />

Durante la realización del taller, se presentaron limitaciones técnicas relacionadas con la virtualización de hardware (BIOS/WSL2) en el equipo local. No obstante, se validó la lógica de red y la configuración de seguridad mediante la simulación de servicios en la interfaz de loopback, cumpliendo con los requerimientos conceptuales de la asignatura.
