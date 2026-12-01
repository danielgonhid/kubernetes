# 3. Pods

En este tema se trabaja con la unidad mínima de Kubernetes, el **Pod**: cómo crearlo (de forma imperativa y declarativa), inspeccionarlo, acceder a su servicio web, ver sus logs, entrar dentro y eliminarlo.

> Entorno: el clúster de Minikube montado en el [tema 2](2-Instalacion.md).

---

## 3.1. ¿Qué es un Pod?

- En Kubernetes **no se ejecutan contenedores sueltos**: siempre van dentro de un **Pod**.
- Un Pod es un "envoltorio" para uno o varios contenedores que **comparten red** (una misma IP) y **almacenamiento**.
- Lo habitual es **1 Pod = 1 contenedor**.
- Cada Pod recibe una **IP interna** del clúster, que no es accesible desde fuera por defecto.
- Los Pods son **efímeros**: se crean, se paran y se destruyen, y muchas veces se sustituyen por Pods nuevos. Esto facilita los cambios en producción, pero implica que **los datos guardados dentro del Pod se pierden** con él; si la información tiene que sobrevivir, hace falta un mecanismo de almacenamiento adicional. Para mantener los Pods vivos y replicados se usan ReplicaSets y Deployments (temas 4 y 5).

### ¿Por qué una capa más por encima del contenedor?

- **Abstracción del motor de contenedores**: Kubernetes puede trabajar con distintos *runtimes* (Docker, containerd, CRI-O...). El Pod permite usarlo siempre igual, sea cual sea el motor que haya por debajo.
- **Información extra que necesita Kubernetes**: políticas de reinicio y comprobaciones de salud, como la *readiness probe* (¿la aplicación ya está lista para recibir tráfico?) o la *liveness probe* (¿sigue funcionando correctamente?).

### Pod de un contenedor y Pod multicontenedor

- **Un solo contenedor** (lo habitual): siguiendo el principio de *un proceso por contenedor*, el Pod ejecuta un único proceso y vive mientras viva ese proceso. Ejemplos: un servidor web, un servidor de aplicaciones Java, un servidor DNS o una tarea programada.
- **Multicontenedor**: para procesos **fuertemente acoplados** que necesitan comunicarse como si estuvieran en la misma máquina. Cada proceso va en su propio contenedor, pero comparten la IP y, si hace falta, un almacenamiento común. Ejemplo típico: **nginx + PHP-FPM** en el mismo Pod, cada uno en su contenedor.

> En estos apuntes se trabaja siempre con Pods de un solo contenedor.

## 3.2. Creación imperativa

El modo **imperativo** consiste en dar una orden directa por terminal, sin ficheros. Es útil para pruebas rápidas.

```bash
kubectl run pod-nginx --image=nginx
kubectl get all
```

Kubernetes descarga la imagen oficial de `nginx` y arranca un Pod llamado `pod-nginx`. Como no se indica versión, se usa `nginx:latest`. El resto de parámetros del Pod quedan con sus valores por defecto.

![Creación imperativa del Pod](../img/3-PODS/01-run-pod.png)

- `READY 1/1`: el Pod tiene 1 contenedor y está listo.
- `STATUS Running`: el contenedor está en ejecución.
- `service/kubernetes`: servicio interno del propio clúster (siempre aparece).

## 3.3. Eliminar el Pod

Se borra para volver a crearlo después de forma declarativa con el mismo nombre:

```bash
kubectl delete pod/pod-nginx
kubectl get all
```

![Borrado del Pod](../img/3-PODS/02-delete-pod.png)

Ya solo queda el servicio `kubernetes`.

## 3.4. Creación declarativa (YAML)

El modo **declarativo** es el que se usa en la práctica: se describe el recurso en un fichero YAML y se aplica. Así la configuración queda guardada y versionada (*Infraestructura como Código*).

Fichero [`yaml/pod.yaml`](../yaml/pod.yaml):

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-nginx
  labels:
    app: nginx
    service: web
spec:
  containers:
    - image: nginx:1.16
      name: contenedor-nginx
      imagePullPolicy: Always
```

| Campo | Significado |
|-------|-------------|
| `apiVersion` | Versión de la API de Kubernetes para este tipo de recurso (`v1` para Pods). |
| `kind` | Tipo de recurso que se crea: `Pod`. |
| `metadata` | Datos identificativos: nombre del Pod y etiquetas (`labels`) para clasificarlo y seleccionarlo. |
| `spec` | Especificación: los contenedores que lleva, con su imagen (versión fija `nginx:1.16`) y nombre. |
| `imagePullPolicy: Always` | Descarga la imagen siempre desde el registro externo (Docker Hub), aunque ya exista en el nodo. El valor por defecto es `IfNotPresent`, que solo la descarga si no está ya en local. |

> Los campos `apiVersion`, `kind`, `metadata` (con `name`) y `spec` son **obligatorios**.

Se aplica con:

```bash
kubectl apply -f yaml/pod.yaml
kubectl get all
```

> También existe `kubectl create -f pod.yaml`. La diferencia: `create` solo crea el recurso y da error si ya existe, mientras que `apply` lo crea o lo actualiza con los cambios del fichero.

![Creación declarativa con YAML](../img/3-PODS/03-apply-yaml.png)

> ⚠️ **Error típico:** en la captura se ve que el primer intento falló con `apiVersion not set`, porque la primera línea estaba escrita como `api version:`. En YAML las claves **distinguen mayúsculas y minúsculas y no llevan espacios**: tiene que ser exactamente `apiVersion`. Tras corregirlo con `nano`, el Pod se crea sin problema.

## 3.5. Inspeccionar el Pod

`kubectl describe` muestra toda la información del Pod (es el equivalente al `docker inspect`). Es el primer comando que hay que usar cuando algo no arranca.

```bash
kubectl describe pod/pod-nginx
```

![Detalles del Pod con describe](../img/3-PODS/04-describe-pod.png)

Datos importantes:

- **Node**: `minikube/192.168.49.2`, el nodo donde se ejecuta.
- **Labels**: `app=nginx` y `service=web`, las definidas en el YAML.
- **IP**: `10.244.0.4`, la IP interna del Pod dentro del clúster.
- **Containers**: el contenedor `contenedor-nginx` con la imagen `nginx:1.16`, ejecutado por `containerd`, en estado `Running` y `Ready: True`.
- Al final de la salida está la sección **Events**, con el historial de arranque: `Scheduled` (asignado a un nodo), `Pulling`/`Pulled` (descarga de la imagen), `Created` y `Started`.

> Existe también `kubectl edit pod pod-nginx`, que abre en un editor la definición completa del Pod (con todos los valores que Kubernetes rellena automáticamente) y permite modificar algunos. No se recomienda a estas alturas: más adelante se ve una forma más correcta de actualizar objetos.

## 3.6. Acceder a la web con port-forward

La IP del Pod solo es accesible dentro del clúster. Para probarlo desde el equipo local se crea un túnel temporal:

```bash
kubectl port-forward pod/pod-nginx 8088:80
```

Conecta el puerto `8088` del equipo con el puerto `80` del Pod. El comando se queda en primer plano mientras dure el túnel (se cierra con `Ctrl+C`).

![Túnel con port-forward](../img/3-PODS/05-port-forward.png)

Con el túnel abierto, en el navegador se accede a `http://localhost:8088`:

![Página de bienvenida de nginx](../img/3-PODS/06-browser-nginx.png)

> ⚠️ **Importante:**
> - `port-forward` **no** es la forma de dar acceso a una aplicación en Kubernetes; solo sirve para pruebas rápidas. Para el acceso real se usa un recurso llamado **Service**.
> - No es igual que la redirección de puertos de Docker (`-p`): aquí la redirección se hace en **el equipo que ejecuta `kubectl`**, no en el nodo donde corren los Pods.

## 3.7. Ver los logs

Normalmente no se entra en un Pod con una shell, pero sí se consultan sus logs (lo que el contenedor escribe por su salida estándar), igual que con `docker logs`:

```bash
kubectl logs pod/pod-nginx
```

![Logs del Pod](../img/3-PODS/07-logs-pod.png)

- `GET / HTTP/1.1" 200`: la visita a la página desde Firefox, respondida correctamente.
- `GET /favicon.ico HTTP/1.1" 404`: el navegador pide el icono de la web y no existe, por eso aparece también la línea de `[error]`.

## 3.8. Entrar al contenedor

Se abre una shell interactiva dentro del contenedor, de forma parecida a conectarse por SSH:

```bash
kubectl exec -it pod/pod-nginx -- /bin/bash
```

- `-i`: modo interactivo (mantiene la entrada abierta).
- `-t`: asigna una terminal.
- `--`: separa las opciones de `kubectl` del comando que se ejecuta dentro.

Dentro del contenedor:

```bash
cat /etc/os-release
uname -a
ls
exit
```

![Shell dentro del contenedor](../img/3-PODS/08-exec-bash.png)

- El prompt cambia a `root@pod-nginx:/#`.
- La imagen `nginx:1.16` está basada en **Debian 10 (buster)**.
- `uname -a` muestra el **kernel del equipo anfitrión** (`7.0.0-44-generic`, Ubuntu): los contenedores no tienen kernel propio, comparten el del host.
- Tiene su propio sistema de ficheros aislado (`/bin`, `/etc`, `/var`...).

## 3.9. Estado final

```bash
kubectl get pods -o wide
kubectl get all
```

![Estado final del Pod](../img/3-PODS/09-get-all-status.png)

Con `-o wide` se ve además la IP (`10.244.0.4`) y el nodo (`minikube`). Tras todas las pruebas, el Pod sigue en `Running` con `0` reinicios.

> En `kubectl get`, `pods`, `pod` y `po` son equivalentes.

## 3.10. Etiquetas (labels)

Las **etiquetas** son pares `clave=valor` que se asignan a los recursos para clasificarlos y seleccionarlos. En un clúster puede haber cientos o miles de objetos, y las etiquetas permiten filtrarlos. Además, son la base de cómo los ReplicaSets, Deployments y Services encuentran "sus" Pods (temas 4 y 5).

### Ver las etiquetas

Se vuelve a crear el Pod (se había borrado en la limpieza anterior) y se muestran sus etiquetas:

```bash
kubectl apply -f yaml/pod.yaml
kubectl get pods --show-labels
```

![Ver etiquetas del Pod](../img/3-PODS/10-show-labels.png)

La columna `LABELS` muestra `app=nginx,service=web`, las definidas en la sección `metadata` del YAML.

### Añadir etiquetas y filtrar

Las etiquetas también se pueden añadir a un Pod ya creado:

```bash
kubectl label pods pod-nginx entorno=pruebas
kubectl get pods --show-labels
```

Y se pueden usar para filtrar con `-l` (*selector*):

```bash
kubectl get pods -l service=web
kubectl get pods -l service=otro
```

![Añadir etiqueta y filtrar](../img/3-PODS/11-label-filtro.png)

- El Pod ahora tiene tres etiquetas: `app=nginx,entorno=pruebas,service=web`.
- Con `-l service=web` aparece el Pod; con `-l service=otro` no hay ninguno (`No resources found`).

### Modificar etiquetas y mostrarlas como columnas

Si la etiqueta ya existe, hay que añadir `--overwrite=true` para cambiar su valor (si no, `kubectl` da error). Con `-L` se muestran los valores de las etiquetas indicadas como columnas:

```bash
kubectl label pods pod-nginx service=backend --overwrite=true
kubectl get pods -Lservice,entorno
```

![Modificar etiqueta y mostrarla como columna](../img/3-PODS/12-label-columna.png)

La etiqueta `service` ha pasado de `web` a `backend`, y aparecen las columnas `SERVICE` y `ENTORNO` con sus valores.

## 3.11. Limpieza

Un Pod creado desde un YAML también se puede borrar indicando el mismo fichero:

```bash
kubectl delete -f yaml/pod.yaml
kubectl get pods
```

![Borrado del Pod con el YAML](../img/3-PODS/13-delete-yaml.png)

El clúster queda limpio: `No resources found in default namespace`.

## 3.12. Tarea 3.2: Trabajando con Pods (obligatoria)

**Enunciado:** desplegar un Pod con la imagen `iesgn/test_web:latest` (un servidor web Apache con una página estática), con nombres distintos para el Pod y el contenedor y al menos una etiqueta. Después: comprobar que corre, ver su información detallada, revisar el *DocumentRoot*, acceder con `port-forward` por el puerto `8888`, ver los logs de acceso y eliminarlo.

### Fichero YAML

Fichero [`yaml/tarea3.2-pod.yaml`](../yaml/tarea3.2-pod.yaml): el Pod se llama `pod-testweb`, el contenedor `contenedor-apache` y lleva las etiquetas `app=testweb` y `autor=daniel`.

```bash
minikube status
cat yaml/tarea3.2-pod.yaml
```

![Fichero YAML de la tarea](../img/3-PODS/tarea3.2/pantallazo1.png)

### Creación del Pod

```bash
kubectl apply -f yaml/tarea3.2-pod.yaml
kubectl get pods -o wide
```

![Pod creado y en ejecución](../img/3-PODS/tarea3.2/pantallazo2.png)

El Pod está en `Running` en el nodo `minikube` con la IP `10.244.0.6`.

### Información detallada

```bash
kubectl describe pod pod-testweb
```

![Información detallada del Pod](../img/3-PODS/tarea3.2/pantallazo3.png)

Se ven las dos etiquetas, el contenedor `contenedor-apache` con la imagen `iesgn/test_web:latest` en estado `Running` y `Ready: True`.

### DocumentRoot

En esta imagen (Apache) el *DocumentRoot* está en `/usr/local/apache2/htdocs/`, no en `/usr/share/nginx/html` como en nginx:

```bash
kubectl exec -it pod-testweb -- /bin/bash
ls -l /usr/local/apache2/htdocs/
cat /usr/local/apache2/htdocs/index.html
exit
```

![Contenido del DocumentRoot](../img/3-PODS/tarea3.2/pantallazo4.png)

Contiene un único `index.html` (una página hecha con Bootstrap con el título *Curso K8S*).

### Acceso desde el navegador

```bash
kubectl port-forward pod/pod-testweb 8888:80
```

Con el túnel abierto se accede a `http://localhost:8888`:

![Aplicación en el navegador](../img/3-PODS/tarea3.2/pantallazo5.png)

### Logs de acceso

```bash
kubectl logs pod-testweb
```

![Logs de acceso del Pod](../img/3-PODS/tarea3.2/pantallazo6.png)

- Las primeras líneas son el arranque de Apache (`Apache/2.4.46 ... resuming normal operations`). El aviso `AH00558` solo indica que no tiene configurado un `ServerName` y no afecta al funcionamiento.
- Después aparecen los accesos desde el navegador: `GET / ... 200` (página servida), `GET /favicon.ico ... 404` (no existe el icono) y `GET / ... 304` (*Not Modified*: al recargar, el navegador ya tenía la página en caché).

### Eliminación

```bash
kubectl delete -f yaml/tarea3.2-pod.yaml
kubectl get pods
```

## 3.13. Resumen de comandos

| Comando | Para qué sirve |
|---------|----------------|
| `kubectl run <nombre> --image=<imagen>` | Crear un Pod de forma imperativa. |
| `kubectl create -f <fichero>.yaml` | Crear recursos desde un YAML (error si ya existen). |
| `kubectl apply -f <fichero>.yaml` | Crear o actualizar recursos desde un YAML. |
| `kubectl get all` | Listar los recursos del namespace actual. |
| `kubectl get pods -o wide` | Listar Pods con IP y nodo. |
| `kubectl describe pod/<nombre>` | Ver todos los detalles y eventos de un Pod. |
| `kubectl edit pod <nombre>` | Editar la definición de un Pod en vivo. |
| `kubectl get pods --show-labels` | Ver las etiquetas de los Pods. |
| `kubectl label pods <nombre> clave=valor --overwrite=true` | Añadir o cambiar una etiqueta. |
| `kubectl get pods -l clave=valor` | Filtrar Pods por etiqueta. |
| `kubectl get pods -L<clave>` | Mostrar una etiqueta como columna. |
| `kubectl port-forward pod/<nombre> <local>:<pod>` | Redirigir un puerto local al Pod. |
| `kubectl logs pod/<nombre>` | Ver los logs del contenedor. |
| `kubectl exec -it pod/<nombre> -- /bin/bash` | Abrir una shell dentro del contenedor. |
| `kubectl delete pod/<nombre>` | Eliminar un Pod por nombre. |
| `kubectl delete -f <fichero>.yaml` | Eliminar los recursos definidos en un YAML. |

---

⬅️ [2. Instalación](2-Instalacion.md) · [Índice](../README.md) · [4. ReplicaSets](4-ReplicaSets.md) ➡️
