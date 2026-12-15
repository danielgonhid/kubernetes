# 5. Deployments

En este tema se trabaja con el **Deployment**, el recurso que se usa realmente para desplegar aplicaciones en Kubernetes: gestiona los ReplicaSets por debajo y permite actualizar la aplicación y volver a una versión anterior.

> Entorno: el clúster de Minikube montado en el [tema 2](2-Instalacion.md).

---

## 5.1. ¿Qué es un Deployment?

Es la unidad de más alto nivel de las vistas hasta ahora. Cada recurso gestiona al siguiente:

```
Deployment  →  ReplicaSet  →  Pods
```

Al crear un Deployment se crea un ReplicaSet, que a su vez crea los Pods. Si después se cambia la versión de la imagen, el Deployment crea **otro ReplicaSet** con la versión nueva y conserva el antiguo a 0 réplicas. Ese historial es lo que permite volver atrás.

Funciones que aporta:

- Control de réplicas y escalabilidad (a través del ReplicaSet).
- Actualizaciones continuas, sin cortar el servicio.
- **Rollback** a versiones anteriores.

### Un Deployment por servicio

Si una aplicación necesita varios servicios (por ejemplo, una web y una base de datos) o está hecha con microservicios, se crea **un Deployment para cada uno**. Así cada parte se escala y se actualiza por separado. Es lo que se hace en la [tarea 5.4](#511-tarea-54-despliegue-de-guestbook-obligatoria).

## 5.2. Definición del Deployment

Se puede crear de forma imperativa con `kubectl create deployment nginx --image nginx`, pero lo habitual es usar un fichero.

Fichero [`yaml/nginx-deployment.yaml`](../yaml/nginx-deployment.yaml):

```bash
cat yaml/nginx-deployment.yaml
```

![Fichero YAML del Deployment](../img/5-Deployments/01-yaml-deploy.png)

Los campos `replicas`, `selector` y `template` son los mismos que en el ReplicaSet. Los nuevos son:

| Campo | Significado |
|-------|-------------|
| `kind: Deployment` | Tipo de recurso. |
| `revisionHistoryLimit` | Cuántos ReplicaSets antiguos se conservan para poder hacer rollback. Por defecto, 10. |
| `strategy.type` | Cómo se sustituyen los Pods al actualizar (tabla siguiente). |
| `ports` | Puerto que expone el contenedor (`containerPort`), con un nombre. |

| Estrategia | Funcionamiento |
|------------|----------------|
| **`RollingUpdate`** (por defecto) | Crea Pods nuevos, comprueba que funcionan y va eliminando los antiguos. No hay corte de servicio. |
| **`Recreate`** | Elimina todos los Pods antiguos y después crea los nuevos. Hay un corte durante el cambio. |

## 5.3. Creación del Deployment

```bash
kubectl apply -f yaml/nginx-deployment.yaml
kubectl get rs,pods
```

![Creación del Deployment](../img/5-Deployments/02-apply-deploy.png)

No se ha definido ningún ReplicaSet, pero el Deployment ha creado uno (`deployment-nginx-55d5f8847c`) con sus 2 Pods. Los nombres muestran la jerarquía: `deployment` + identificador del ReplicaSet + sufijo del Pod.

> Con `kubectl get deploy,rs,pods` se ven los tres niveles, y con `kubectl get all` también los *Services*.

## 5.4. Escalado

```bash
kubectl scale deployment deployment-nginx --replicas=4
kubectl get rs,pods
```

![Escalado a 4 réplicas](../img/5-Deployments/03-escalar.png)

Se escala el ReplicaSet que está activo: es el mismo de antes (`55d5f8847c`), que pasa a 4 réplicas con 2 Pods nuevos (`AGE 3s`).

## 5.5. Información detallada, acceso y logs

### Información detallada

```bash
kubectl describe deployment deployment-nginx
```

![Detalles del Deployment](../img/5-Deployments/04-describe.png)

Se ven las réplicas (`4 desired`, `4 available`), la estrategia `RollingUpdate` y la anotación `revision: 1`, que es el número de versión del despliegue.

### Acceso con port-forward

```bash
kubectl port-forward deployment/deployment-nginx 8080:80
```

![Acceso a nginx con port-forward](../img/5-Deployments/05-port-forward.png)

> ⚠️ Aunque haya varios Pods, `port-forward` conecta con **uno solo**: no hay balanceo de carga. Sirve para hacer pruebas.

### Logs

```bash
kubectl logs deployment/deployment-nginx
```

![Logs del Deployment](../img/5-Deployments/06-logs.png)

También se muestran los de un solo Pod, como indica la primera línea: `Found 4 pods, using pod/deployment-nginx-55d5f8847c-9nk6l`. Para ver los de todos se filtra por etiqueta: `kubectl logs -l app=nginx --prefix`.

## 5.6. Eliminar el Deployment

```bash
kubectl delete deployment deployment-nginx
kubectl get all
```

![Borrado del Deployment](../img/5-Deployments/07-delete.png)

Se borran también su ReplicaSet y sus Pods. Solo queda `service/kubernetes`, que es del propio clúster.

## 5.7. Actualización de un Deployment

Como ejemplo se despliega **MediaWiki 1.38.5** y después se actualiza a la **1.39.1**. Fichero [`yaml/mediawiki-deployment.yaml`](../yaml/mediawiki-deployment.yaml).

### Primera versión

```bash
kubectl apply -f yaml/mediawiki-deployment.yaml
kubectl annotate deployment/mediawiki kubernetes.io/change-cause="Primer despliegue. Version 1.38.5"
kubectl rollout status deployment/mediawiki
kubectl get all
```

![Despliegue de MediaWiki 1.38.5](../img/5-Deployments/08-mediawiki-apply.png)

- `annotate` guarda el **motivo del cambio**, que luego aparece en el historial.
- `rollout status` espera a que el despliegue termine.

```bash
kubectl port-forward deployment/mediawiki 8080:80
```

![MediaWiki 1.38.5 en el navegador](../img/5-Deployments/09-mediawiki-v1.png)

### Actualización a la 1.39.1

Hay dos formas de cambiar la imagen: modificar el YAML y volver a hacer `kubectl apply`, o usar `kubectl set image` indicando `contenedor=imagen`:

```bash
kubectl set image deployment/mediawiki contenedor-mediawiki=mediawiki:1.39.1
kubectl annotate deployment/mediawiki kubernetes.io/change-cause="Segundo despliegue. Actualizamos a la versión 1.39.1"
kubectl get all
kubectl rollout history deployment/mediawiki
```

![Actualización a la 1.39.1](../img/5-Deployments/10-mediawiki-update.png)

- Hay **dos ReplicaSets**: el nuevo (`67fb5fddb7`) con 1 Pod y el antiguo (`b5b4f6796`) a 0, guardado por si hay que volver.
- El historial tiene dos revisiones, cada una con su anotación.

> El `port-forward` está unido a un Pod concreto. Tras actualizar, ese Pod desaparece y hay que volver a lanzarlo.

![MediaWiki 1.39.1 en el navegador](../img/5-Deployments/11-mediawiki-v2.png)

## 5.8. Rollback

### Una actualización que falla

Se actualiza a `mediawiki:2`, una imagen que **no existe**:

```bash
kubectl set image deployment/mediawiki contenedor-mediawiki=mediawiki:2
kubectl annotate deployment/mediawiki kubernetes.io/change-cause="Tercer despliegue. Actualizamos a la version 2"
kubectl get all
kubectl rollout history deployment/mediawiki
```

![Error al descargar la imagen](../img/5-Deployments/12-mediawiki-error.png)

El Pod nuevo se queda en `ImagePullBackOff` porque no puede descargar la imagen, pero el de la 1.39.1 (`522l7`) **sigue en `Running`**. Es la ventaja de `RollingUpdate`: no elimina el Pod antiguo hasta que el nuevo funciona. Con `Recreate`, la aplicación se habría quedado caída.

### Volver a la versión anterior

```bash
kubectl rollout undo deployment/mediawiki
kubectl get all
kubectl rollout history deployment/mediawiki
```

![Rollback del Deployment](../img/5-Deployments/13-mediawiki-rollback.png)

- El ReplicaSet erróneo (`574ff644c9`) pasa a 0 y el Pod `522l7` es el mismo de antes: no ha dejado de funcionar.
- En el historial quedan las revisiones **1, 3 y 4**. La 2 ha desaparecido porque, al reactivarla, se convierte en la más reciente (la 4).

> Para volver a una revisión concreta: `kubectl rollout undo deployment/mediawiki --to-revision=1`.

## 5.9. Tarea 5.2: Trabajando con Deployments (obligatoria)

**Enunciado:** crear un Deployment de **2 réplicas** con la imagen `iesgn/test_web:latest`, con nombres distintos para el Deployment y el contenedor, y una etiqueta que coincida con el selector. Después: comprobar los recursos, ver la información detallada, acceder con `port-forward`, revisar los logs y eliminarlo.

### Fichero YAML

Fichero [`yaml/tarea5.2-deployment.yaml`](../yaml/tarea5.2-deployment.yaml): el Deployment se llama `deploy-testweb`, el contenedor `contenedor-testweb` y la etiqueta es `app: testweb`.

```bash
cat yaml/tarea5.2-deployment.yaml
```

![Fichero YAML de la tarea](../img/5-Deployments/tarea5.2/pantallazo1.png)

### Creación

```bash
kubectl apply -f yaml/tarea5.2-deployment.yaml
kubectl get deploy,rs,pods
```

![Recursos creados](../img/5-Deployments/tarea5.2/pantallazo2.png)

El Deployment está `2/2`, con un ReplicaSet y 2 Pods en `Running`.

### Información detallada

```bash
kubectl describe deployment deploy-testweb
```

![Información detallada del Deployment](../img/5-Deployments/tarea5.2/pantallazo3.png)

No se indicó ninguna estrategia en el YAML y aparece `RollingUpdate`, el valor por defecto. En los eventos se ve cómo el Deployment escala su ReplicaSet de 0 a 2.

### Acceso desde el navegador

```bash
kubectl port-forward deployment/deploy-testweb 8888:80
```

![Aplicación en el navegador](../img/5-Deployments/tarea5.2/pantallazo4.png)

### Logs

```bash
kubectl logs deployment/deploy-testweb
```

![Logs del acceso](../img/5-Deployments/tarea5.2/pantallazo5.png)

El acceso aparece como `GET /` con código `200`. El `404` de `favicon.ico` es normal: el navegador pide un icono que la página no tiene.

### Eliminación

```bash
kubectl delete -f yaml/tarea5.2-deployment.yaml
kubectl get all
```

Se borran el Deployment, el ReplicaSet y los Pods.

## 5.10. Tarea 5.3: Actualización y desactualización (obligatoria)

**Enunciado:** desplegar la versión 1 de una aplicación (`iesgn/test_web:version1`), actualizarla a la 2 y a la 3, comprobar que la 3 tiene un fallo en la hoja de estilos y volver a la anterior, anotando el motivo de cada cambio.

Fichero [`yaml/tarea5.3-deployment.yaml`](../yaml/tarea5.3-deployment.yaml).

### Versión 1

```bash
kubectl apply -f yaml/tarea5.3-deployment.yaml
kubectl annotate deployment/deploy-versiones kubernetes.io/change-cause="Primer despliegue. Version 1"
kubectl port-forward deployment/deploy-versiones 8888:80
```

![Versión 1 de la aplicación](../img/5-Deployments/tarea5.3/pantallazo1.png)

### Versión 2

```bash
kubectl set image deployment/deploy-versiones contenedor-web=iesgn/test_web:version2
kubectl annotate deployment/deploy-versiones kubernetes.io/change-cause="Segundo despliegue. Actualizamos a la version 2"
kubectl port-forward deployment/deploy-versiones 8888:80
```

![Versión 2 de la aplicación](../img/5-Deployments/tarea5.3/pantallazo2.png)

```bash
kubectl get deploy,rs,pods
kubectl rollout history deployment/deploy-versiones
```

![Historial tras actualizar a la versión 2](../img/5-Deployments/tarea5.3/pantallazo3.png)

El ReplicaSet de la versión 1 (`687499fbd6`) está a 0 y el de la versión 2 (`7c4584b46c`) tiene los 2 Pods.

### Versión 3

```bash
kubectl set image deployment/deploy-versiones contenedor-web=iesgn/test_web:version3
kubectl annotate deployment/deploy-versiones kubernetes.io/change-cause="Tercer despliegue. Actualizando a la version 3"
kubectl port-forward deployment/deploy-versiones 8888:80
```

![Versión 3 con la hoja de estilos rota](../img/5-Deployments/tarea5.3/pantallazo4.png)

La página se ve sin estilos. A diferencia del ejemplo de MediaWiki, aquí los Pods arrancan bien: **Kubernetes no detecta el fallo**, porque está en la propia aplicación. Hay que darse cuenta y hacer el rollback a mano.

### Rollback a la versión 2

```bash
kubectl rollout undo deployment/deploy-versiones
kubectl rollout history deployment/deploy-versiones
```

![Historial tras el rollback](../img/5-Deployments/tarea5.3/pantallazo5.png)

La revisión 2 pasa a ser la 4, y la aplicación vuelve a verse bien:

![Versión 2 tras el rollback](../img/5-Deployments/tarea5.3/pantallazo6.png)

## 5.11. Tarea 5.4: Despliegue de GuestBook (obligatoria)

**Enunciado:** desplegar una aplicación que necesita dos servicios, cada uno con su Deployment, y acceder a ella con `port-forward`.

| Servicio | Imagen | Puerto | Réplicas | Fichero |
|----------|--------|--------|----------|---------|
| Aplicación web (Python) | `iesgn/guestbook` | 5000 | 3 | [`tarea5.4-guestbook-deployment.yaml`](../yaml/tarea5.4-guestbook-deployment.yaml) |
| Base de datos | `redis` | 6379 | 1 | [`tarea5.4-redis-deployment.yaml`](../yaml/tarea5.4-redis-deployment.yaml) |

Además de `app`, llevan la etiqueta `tier` (`frontend` o `backend`) para distinguir la capa de cada uno.

### Creación

```bash
kubectl apply -f yaml/tarea5.4-redis-deployment.yaml -f yaml/tarea5.4-guestbook-deployment.yaml
kubectl get deploy,rs,pods
```

![Recursos de GuestBook](../img/5-Deployments/tarea5.4/pantallazo1.png)

Hay 2 Deployments, 2 ReplicaSets y 4 Pods: 3 de la web y 1 de redis.

### Acceso desde el navegador

```bash
kubectl port-forward deployment/guestbook 5000:5000
```

![GuestBook sin conexión a la base de datos](../img/5-Deployments/tarea5.4/pantallazo2.png)

Aparece **`Waiting for database connection...`**, que es el resultado esperado. Conclusiones:

- Todos los Pods están en `Running`, pero la web **no encuentra a redis**: falta un recurso que los conecte.
- `port-forward` no es la forma normal de acceder a una aplicación, solo sirve para pruebas.

Las dos cosas se resuelven con los **Services**, que se ven en el tema siguiente.

## 5.12. Resumen de comandos

| Comando | Para qué sirve |
|---------|----------------|
| `kubectl apply -f <fichero>.yaml` | Crear o actualizar el Deployment. |
| `kubectl get deploy,rs,pods` | Listar Deployments, ReplicaSets y Pods. |
| `kubectl describe deployment <nombre>` | Ver detalles y eventos. |
| `kubectl scale deployment <nombre> --replicas=N` | Cambiar el número de réplicas. |
| `kubectl port-forward deployment/<nombre> <local>:<pod>` | Acceder a uno de sus Pods. |
| `kubectl logs deployment/<nombre>` | Ver los logs de uno de sus Pods. |
| `kubectl set image deployment/<nombre> <contenedor>=<imagen>` | Actualizar la imagen. |
| `kubectl annotate deployment/<nombre> kubernetes.io/change-cause="..."` | Anotar el motivo del cambio. |
| `kubectl rollout status deployment/<nombre>` | Esperar a que termine el despliegue. |
| `kubectl rollout history deployment/<nombre>` | Ver el historial de revisiones. |
| `kubectl rollout undo deployment/<nombre>` | Volver a la versión anterior. |
| `kubectl delete deployment <nombre>` | Borrar el Deployment, su ReplicaSet y sus Pods. |

---

⬅️ [4. ReplicaSets](4-ReplicaSets.md) · [Índice](../README.md)
