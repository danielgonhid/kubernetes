# 4. ReplicaSets

En este tema se trabaja con el **ReplicaSet**, el recurso que se encarga de que siempre haya un número concreto de copias (réplicas) de un Pod funcionando.

> Entorno: el clúster de Minikube montado en el [tema 2](2-Instalacion.md).

---

## 4.1. ¿Qué es un ReplicaSet?

En el tema 3 se gestionaron Pods directamente, pero en la práctica **no se trabaja con Pods sueltos**: si un Pod se cae, nadie lo vuelve a levantar. Un ReplicaSet controla un conjunto de Pods y aporta dos características:

- **Tolerancia a fallos**: si un Pod se para o se borra, el ReplicaSet crea otro inmediatamente para mantener el número indicado. Si se apaga un nodo entero, recrea sus Pods en otro nodo.
- **Escalabilidad dinámica**: permite aumentar o reducir el número de réplicas en cualquier momento.

Las réplicas se reparten entre los distintos nodos del clúster. En Minikube, al ser un clúster de un solo nodo, todas se ejecutan en la misma máquina.

> En la práctica tampoco se suele trabajar directamente con ReplicaSets, sino con **Deployments**, que los crean y gestionan por debajo (tema 5).

## 4.2. Definición del ReplicaSet

Fichero [`yaml/nginx-rs.yaml`](../yaml/nginx-rs.yaml):

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: replicaset-nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - image: nginx
          name: contenedor-nginx
```

```bash
cat yaml/nginx-rs.yaml
```

![Fichero YAML del ReplicaSet](../img/4-ReplicaSets/01-yaml-rs.png)

Campos nuevos respecto al Pod:

| Campo | Significado |
|-------|-------------|
| `apiVersion: apps/v1` | Los ReplicaSets pertenecen al grupo de API `apps`, no al núcleo (`v1`) como los Pods. |
| `replicas` | Número de Pods que deben estar siempre en ejecución. |
| `selector.matchLabels` | Qué Pods controla el ReplicaSet, **por sus etiquetas**: en este caso, los que tengan `app=nginx`. |
| `template` | La plantilla del Pod que creará el ReplicaSet (es la misma estructura que un Pod: `metadata` + `spec`). |

> ⚠️ Las etiquetas de `template.metadata.labels` **tienen que coincidir** con el `selector`. Si no, el ReplicaSet no reconocería como suyos los Pods que crea, y Kubernetes rechaza el fichero.

## 4.3. Imperativo vs declarativo: `create` o `apply`

| Tipo | Comandos | Funcionamiento |
|------|----------|----------------|
| **Configuración imperativa** | `kubectl create -f`, `kubectl delete -f` | Se ejecuta una acción concreta. Si después cambia el fichero, no se puede actualizar el objeto: hay que borrarlo y crearlo de nuevo. |
| **Configuración declarativa** | `kubectl apply -f` | Se indica el **estado deseado** y Kubernetes se encarga de llegar a él. Si el fichero cambia, se vuelve a aplicar y el objeto se actualiza. **Recomendado en producción.** |

## 4.4. Creación del ReplicaSet

```bash
kubectl apply -f yaml/nginx-rs.yaml
kubectl get rs,pods
```

![Creación del ReplicaSet](../img/4-ReplicaSets/02-apply-rs.png)

- El ReplicaSet muestra `DESIRED 2`, `CURRENT 2` y `READY 2`: se pidieron 2 réplicas y las 2 están listas.
- Los Pods se llaman como el ReplicaSet más un sufijo aleatorio (`replicaset-nginx-qvnf4`, `replicaset-nginx-r68js`).
- `rs` es la abreviatura de `replicasets`, y con `rs,pods` se listan los dos tipos de recurso a la vez.

## 4.5. Información detallada

```bash
kubectl describe rs replicaset-nginx
```

![Detalles del ReplicaSet](../img/4-ReplicaSets/03-describe-rs.png)

- **Selector**: `app=nginx`.
- **Replicas**: `2 current / 2 desired`.
- **Pods Status**: `2 Running`.
- **Pod Template**: la plantilla con la etiqueta y el contenedor `contenedor-nginx`.
- **Events**: el `replicaset-controller` ha creado los dos Pods (`SuccessfulCreate`).

## 4.6. El ReplicaSet y las etiquetas

```bash
kubectl get pods --show-labels
```

![Etiquetas de los Pods del ReplicaSet](../img/4-ReplicaSets/04-labels-rs.png)

Los dos Pods tienen la etiqueta `app=nginx` definida en la plantilla. Es precisamente esa etiqueta la que usa el ReplicaSet (con su `selector`) para saber qué Pods son suyos y cuántos hay en marcha.

## 4.7. Tolerancia a fallos

Se borra uno de los Pods para simular un fallo:

```bash
kubectl get pods
kubectl delete pod replicaset-nginx-qvnf4
kubectl get pods
```

![Tolerancia a fallos](../img/4-ReplicaSets/05-tolerancia-fallos.png)

El Pod `qvnf4` desaparece, pero inmediatamente aparece uno nuevo (`replicaset-nginx-khvnf`, con `AGE 5s`). El ReplicaSet detecta que hay menos réplicas de las deseadas y crea otra para volver a tener 2.

## 4.8. Escalabilidad

### Escalar hacia arriba

```bash
kubectl scale rs replicaset-nginx --replicas=5
kubectl get rs,pods
```

![Escalado a 5 réplicas](../img/4-ReplicaSets/06-escalar-arriba.png)

Ahora hay 5 Pods: los 2 que ya estaban y 3 nuevos (`AGE 7s`).

### Escalar hacia abajo

```bash
kubectl scale rs replicaset-nginx --replicas=1
kubectl get rs,pods
```

![Escalado a 1 réplica](../img/4-ReplicaSets/07-escalar-abajo.png)

El ReplicaSet elimina los Pods sobrantes y deja solo uno.

> Otra forma de escalar es cambiar el valor de `replicas` en el YAML y volver a ejecutar `kubectl apply -f yaml/nginx-rs.yaml`. Es la forma **declarativa** y tiene la ventaja de que el fichero refleja siempre el estado real.

## 4.9. Eliminar el ReplicaSet

Al borrar un ReplicaSet se borran **también todos sus Pods**:

```bash
kubectl delete -f yaml/nginx-rs.yaml
kubectl get rs,pods
```

![Borrado del ReplicaSet](../img/4-ReplicaSets/08-delete-rs.png)

También se puede borrar por nombre: `kubectl delete rs replicaset-nginx`.

## 4.10. Tarea 4.2: Trabajando con ReplicaSet (obligatoria)

**Enunciado:** crear un ReplicaSet de **3 réplicas** con la imagen `iesgn/test_web:latest`, con nombres distintos para el ReplicaSet y el contenedor, y una etiqueta en el Pod que coincida con el selector. Después: comprobar la creación, ver su información detallada, probar la tolerancia a fallos, escalar a **6 Pods** y eliminarlo.

### Fichero YAML

Fichero [`yaml/tarea4.2-rs.yaml`](../yaml/tarea4.2-rs.yaml): el ReplicaSet se llama `rs-testweb`, el contenedor `contenedor-apache`, y la etiqueta `app: testweb` de la plantilla coincide con el selector.

```bash
cat yaml/tarea4.2-rs.yaml
```

![Fichero YAML de la tarea](../img/4-ReplicaSets/tarea4.2/pantallazo1.png)

### Creación

```bash
kubectl apply -f yaml/tarea4.2-rs.yaml
kubectl get rs,pods
```

![ReplicaSet y 3 Pods creados](../img/4-ReplicaSets/tarea4.2/pantallazo2.png)

El ReplicaSet `rs-testweb` tiene `3/3/3` y hay 3 Pods en `Running`.

### Información detallada

```bash
kubectl describe rs rs-testweb
```

![Información detallada del ReplicaSet](../img/4-ReplicaSets/tarea4.2/pantallazo3.png)

Selector `app=testweb`, `3 current / 3 desired`, la imagen `iesgn/test_web:latest` en la plantilla y tres eventos `SuccessfulCreate`.

### Tolerancia a fallos

```bash
kubectl get pods
kubectl delete pod rs-testweb-c9qp6
kubectl get pods
```

![Tolerancia a fallos](../img/4-ReplicaSets/tarea4.2/pantallazo4.png)

Tras borrar `rs-testweb-c9qp6` aparece inmediatamente `rs-testweb-m6nrw` (`AGE 4s`) y se mantienen las 3 réplicas.

### Escalado a 6

```bash
kubectl scale rs rs-testweb --replicas=6
kubectl get rs,pods
```

![Escalado a 6 Pods](../img/4-ReplicaSets/tarea4.2/pantallazo5.png)

El ReplicaSet pasa a `6/6/6`: los 3 Pods anteriores más 3 nuevos (`AGE 8s`).

### Eliminación

```bash
kubectl delete rs rs-testweb
kubectl get rs,pods
```

Al eliminar el ReplicaSet se borran sus 6 Pods y queda `No resources found`.

## 4.11. Resumen de comandos

| Comando | Para qué sirve |
|---------|----------------|
| `kubectl apply -f <fichero>.yaml` | Crear o actualizar el ReplicaSet (declarativo). |
| `kubectl get rs` | Listar ReplicaSets (réplicas deseadas, actuales y listas). |
| `kubectl get rs,pods` | Listar ReplicaSets y Pods a la vez. |
| `kubectl describe rs <nombre>` | Ver detalles y eventos del ReplicaSet. |
| `kubectl delete pod <nombre>` | Borrar un Pod (el ReplicaSet lo recrea). |
| `kubectl scale rs <nombre> --replicas=N` | Cambiar el número de réplicas. |
| `kubectl delete rs <nombre>` | Borrar el ReplicaSet y todos sus Pods. |
| `kubectl delete -f <fichero>.yaml` | Borrar el ReplicaSet usando su YAML. |

---

⬅️ [3. Pods](3-PODS.md) · [Índice](../README.md) · [5. Deployments](5-Deployement.md) ➡️
