# Entorno de OCP

## Obtener el entorno

Para obtener el entorno, debe remitirse al siguiente [enlace](https://quicklab.upshift.redhat.com/), en el cual debe loguearse usando sus credenciales. Es importante notar que solo puede acceder a este sitio por medio de la red corporativa o de la VPN.

![login-quicklab](/img/entorno-ocp/login_inicial.png)

Una vez que se encuentre dentro del entorno logueado, deberá realizar los siguientes pasos:

1. Seleccionar el menú `Shared Clusters`
2. Seleccionar la versión de OpenShift con la que quiera realizar la demostración

![seleccionar-el-entorno-de-trabajo](/img/entorno-ocp/shared-clusters.drawio.png)

Debe esperar un momento a que cargue la información del ambiente, ya que usualmente toma tiempo, y puede mostrarle un mensaje de error o de que no ha encontrado los recursos, antes de que se hagan visibles en la pantalla. En la información que verá, encontrará los siguientes datos:

![Información del cluster](/info-cluster.drawio.png)

De acá es importante obtener las credenciales de Administrador que se resaltaron en la imagen anterior, y que se use el enlace de la consola de OpenShift para poder acceder al cluster. En el login debe acceder por medio de la opción de `kube:admin`, usando las credenciales que obtuvo del paso anterior.

![login-cluster](/img/entorno-ocp/login-cluster.png)

Si todo ha ido bien, ya debería estar dentro de la consola de OCP, y debería estar listo para realizar los primeros pasos de esta demo.

![consola-ocp](/img/entorno-ocp/consola-ocp.drawio.png)

