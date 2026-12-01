# 1. Introducción

En este tema se explica qué problema resuelve Kubernetes, qué es exactamente y cómo está organizado un clúster por dentro.

---

## 1.1. El problema: los contenedores no bastan

Las aplicaciones actuales tienen que estar disponibles 24/7 y actualizarse con frecuencia. Los contenedores (Docker) ayudan mucho porque empaquetan la aplicación con todo lo que necesita y se despliegan igual en cualquier máquina.

Pero un contenedor, por sí solo, tiene limitaciones en producción:

- **No escala solo**: si llega más tráfico, nadie arranca más copias automáticamente.
- **No se recupera ante fallos**: si el contenedor o la máquina se cae, se queda caído.
- **No reparte la carga**: no hay nada que distribuya las peticiones entre varias copias.
- **Gestión manual**: con decenas o cientos de contenedores en varias máquinas, controlarlos a mano es inviable.

## 1.2. La solución: Kubernetes

**Kubernetes** (abreviado **K8s**) es un **orquestador de contenedores**: no sustituye a los contenedores, sino que los gestiona de forma automática.

Nosotros le indicamos el **estado deseado** (por ejemplo, *"quiero 3 copias de esta aplicación con nginx"*) y Kubernetes se encarga de conseguirlo y de mantenerlo:

- **Autorreparación**: si un contenedor falla, lo vuelve a crear.
- **Escalado**: aumenta o reduce el número de copias según se necesite.
- **Balanceo de carga**: reparte el tráfico entre las copias.
- **Actualizaciones progresivas y rollbacks**: cambia de versión sin cortar el servicio y permite volver atrás.

Es un proyecto de código abierto creado originalmente por Google y mantenido hoy por la CNCF (*Cloud Native Computing Foundation*).

## 1.3. Arquitectura de un clúster

Un **clúster** de Kubernetes es un conjunto de máquinas (**nodos**) que trabajan juntas. Hay dos tipos de nodos:

```
                    ┌──────────────── CLÚSTER ────────────────┐
                    │                                          │
   kubectl ───────► │  CONTROL PLANE                           │
                    │  ┌────────────┐ ┌───────────┐ ┌──────┐   │
                    │  │ API Server │ │ Scheduler │ │ etcd │   │
                    │  └────────────┘ └───────────┘ └──────┘   │
                    │  ┌────────────────────┐                  │
                    │  │ Controller Manager │                  │
                    │  └────────────────────┘                  │
                    │            │                             │
                    │   ┌────────┴─────────┐                   │
                    │   ▼                  ▼                   │
                    │  WORKER 1           WORKER 2             │
                    │  ┌───────────────┐  ┌───────────────┐    │
                    │  │ kubelet       │  │ kubelet       │    │
                    │  │ containerd    │  │ containerd    │    │
                    │  │ [Pod] [Pod]   │  │ [Pod]         │    │
                    │  └───────────────┘  └───────────────┘    │
                    └──────────────────────────────────────────┘
```

### Plano de control (*Control Plane*)

Es el "cerebro" del clúster: toma las decisiones y vigila que todo esté como se ha pedido.

| Componente | Función |
|------------|---------|
| **API Server** | Punto de entrada al clúster. Todas las órdenes (por ejemplo, las de `kubectl`) pasan por él. |
| **Scheduler** | Decide en qué nodo worker se ejecuta cada Pod nuevo, según los recursos disponibles. |
| **etcd** | Base de datos clave-valor donde se guarda todo el estado y la configuración del clúster. |
| **Controller Manager** | Compara continuamente el estado real con el deseado y corrige las diferencias (por ejemplo, recrea un Pod caído). |

### Nodos de trabajo (*Worker Nodes*)

Son las máquinas donde se ejecutan realmente las aplicaciones.

| Componente | Función |
|------------|---------|
| **kubelet** | Agente que corre en cada nodo. Recibe órdenes del plano de control y vigila que los Pods estén sanos. |
| **Container runtime** (containerd) | Motor que descarga las imágenes y ejecuta los contenedores. |
| **kube-proxy** | Gestiona las reglas de red del nodo para que los Pods y servicios sean accesibles. |
| **Pod** | Unidad mínima de Kubernetes: uno o varios contenedores que comparten red y almacenamiento. Se ve en detalle en el tema 3. |

> En Minikube (tema 2) todo esto se ejecuta en **un único nodo**, que hace a la vez de plano de control y de worker.

## 1.4. Resumen

- Los contenedores empaquetan aplicaciones, pero no se gestionan solos.
- Kubernetes orquesta contenedores: los despliega, los escala, los repara y reparte la carga.
- Funciona de forma **declarativa**: se describe el estado deseado y Kubernetes lo mantiene.
- Un clúster tiene un **plano de control** (decide) y **nodos worker** (ejecutan los Pods).

---

[Índice](../README.md) · [2. Instalación](2-Instalacion.md) ➡️
