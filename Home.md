# ocp-demo-app-php

El objetivo de esta demo, es mostrar las principales cualidades de OpenShift, para usuarios nuevos. En esta demo se realizará un despliegue de un microservicio desarrollado en PHP que expone una página sencilla que se usará para mostrar los siguientes aspectos de OpenShift:

- Creación de proyectos
- Creación de un proyecto usando S2I
- Conceptos de:
  - Registry
  - Image
  - Container
- Escalamiento manual de un POD
- Demostrar como funciona el balanceo de carga del proyecto
- Ver las metricas de consumo de un POD determinado
- Re-establecer manualmente una versión preliminar de un POD determinado

## Requisitos

Antes de comenzar a realizar la demo, se deben contar con lo siguiente:

- [Entorno de OCP](/entorno-de-ocp).
- Acceso al repo (preferiblemente uno alterno).
- Acceso a la VPN en caso de que la demo se haga de forma remota, o acceso a la red corporativa en caso de que se haga en las instalaciones de Red Hat.
- Acceso a una terminal en la que funcione el comando `curl`.
- Editor de texto plano

