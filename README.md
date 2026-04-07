#  Laboratorio: Despliegue de Aplicaciones en Kubernetes

**Asignatura:** Infraestructura III  
**Tema:** Orquestación de contenedores con Kubernetes  
**Entorno:** Clúster kubeadm sobre VirtualBox (Bastion + Master + Worker)  
**Modalidad:** Individual  

---

##  Descripción

En este laboratorio se despliega una aplicación web sobre un clúster Kubernetes real construido manualmente con `kubeadm`. Se utilizan los siguientes recursos de Kubernetes:

- **Deployment:** Gestiona los Pods y garantiza el número deseado de réplicas en ejecución.
- **ReplicaSet:** Asegura que siempre haya un número específico de réplicas de Pod activas.
- **Service:** Expone la aplicación al tráfico externo y proporciona balanceo de carga.
- **Secrets:** Almacena datos sensibles como credenciales de forma segura.
- **ConfigMap:** Almacena configuración no sensible de la aplicación.

---

##  Arquitectura del Entorno

| Máquina  | Rol           | Descripción                                      |
|----------|---------------|--------------------------------------------------|
| Bastion  | Acceso seguro | Punto de entrada SSH al clúster                 |
| Master   | Control Plane | Nodo maestro con `kubeadm`, `kubectl`, `etcd`   |
| Worker   | Nodo de trabajo | Ejecuta los Pods de la aplicación             |

---

##  Estructura del Repositorio Guía

```
K8S-apps/
├── K8S_files/
│   ├── webapp-deployment.yaml
│   ├── webapp-replicaset.yaml
│   ├── webapp-service.yaml
│   ├── webapp-configmap.yaml
│   ├── webapp-dhsecret.yaml
│   └── webapp-dbsecret.yaml
├── app/
│   └── (código fuente de la aplicación)
├── Dockerfile
└── README.md
```

---

##  Prerrequisitos

- `kubectl` configurado y apuntando al clúster
- `Docker` instalado en la máquina Bastion/local
- `Git` instalado
- Clúster Kubernetes funcional (`kubeadm` + VirtualBox)
- Cuenta en Docker Hub

---

##  Pasos del Laboratorio

### Fase 1 — Preparación del Entorno

Se inicia la máquina Bastion, se establece la conexión SSH hacia el nodo Master y se instala Git para poder trabajar con el repositorio.

```bash
# Conexión SSH desde Bastion al Master
ssh usuario@<IP-MASTER>

# Instalación de Git
sudo apt update && sudo apt install git -y
git --version
```

![PREPARACIÓN10](https://github.com/user-attachments/assets/2e2b5e43-0cbd-4aa4-8956-e108e9efb4a9)

![PREPARACIÓN2](https://github.com/user-attachments/assets/d5877f12-8884-419a-bbab-f1f7cf18e5fe)


---

### Fase 2 — Clonar el Repositorio

Se clona el repositorio con los manifiestos YAML y se navega a la carpeta del proyecto.

```bash
git clone https://github.com/mariocr73/K8S-apps.git
cd K8S-apps
```

![CLONARREPO](https://github.com/user-attachments/assets/ad9bff05-04ee-475d-9bea-9c53ee84f8c4)


---

### Fase 3 — Revisión de Archivos del Repositorio

Se inspeccionan los archivos YAML disponibles para identificar los recursos definidos.

```bash
ls -la
ls K8S_files/
cat K8S_files/webapp-deployment.yaml
cat K8S_files/webapp-service.yaml
```

Los recursos identificados son:

| Archivo                   | Tipo de Recurso |
|---------------------------|-----------------|
| `webapp-deployment.yaml`  | Deployment      |
| `webapp-replicaset.yaml`  | ReplicaSet      |
| `webapp-service.yaml`     | Service         |
| `webapp-configmap.yaml`   | ConfigMap       |
| `webapp-dhsecret.yaml`    | Secret          |
| `webapp-dbsecret.yaml`    | Secret          |

> ** Pregunta obligatoria:** ¿Por qué en Kubernetes se recomienda usar Deployment en lugar de crear Pods directamente?
>
> **Respuesta:** Un Deployment proporciona capacidades que un Pod aislado no tiene: gestiona automáticamente el ciclo de vida de los Pods, garantiza el número deseado de réplicas en todo momento (self-healing), permite actualizaciones rolling sin downtime y facilita el rollback a versiones anteriores. Un Pod creado directamente, si falla, simplemente desaparece sin que nadie lo recree.


![REVISARARCHIVOS](https://github.com/user-attachments/assets/76160537-f169-4d43-a426-99d2e001af8e)


---

### Fase 4 — Instalación de Docker

Se instala Docker en el entorno para poder construir y publicar la imagen de la aplicación.

```bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
docker --version
```

<!-- CAPTURA: Salida de docker --version confirmando la instalación exitosa -->

![Instalación de Docker](./screenshots/04-instalacion-docker.png)

---

### Fase 5 — Construcción de la Imagen Docker

Se construye la imagen de la aplicación a partir del `Dockerfile` incluido en el repositorio.

```bash
# Construir la imagen
docker build -t webapp .

# Etiquetar para Docker Hub
docker tag webapp:latest <tu-usuario-dockerhub>/webapp:v1

# Verificar imagen creada
docker images
```


![INSTALACIONDOCKER](https://github.com/user-attachments/assets/dff7c822-190e-4bf2-abfd-50adb0b88991)

![DOCKERSTATUS](https://github.com/user-attachments/assets/46151ef0-b7c2-4664-b4a8-99bdcd274d3c)


---![BUILD](https://github.com/user-attachments/assets/ea889d84-69b2-40c8-aae3-f254f5ba8917)


### Fase 6 — Docker Push

Se sube la imagen al repositorio de Docker Hub para que los nodos del clúster puedan descargarla.

```bash
# Iniciar sesión en Docker Hub
docker login

# Publicar la imagen
docker push <tu-usuario-dockerhub>/webapp:v1
```


![PUSH](https://github.com/user-attachments/assets/5f55a175-ce5e-47c9-b707-06b0fcc9eb0a)

![HUB](https://github.com/user-attachments/assets/133cfa81-e597-45ca-9c7a-1fdf6f393b3f)


---

### Fase 7 — Configuración de los Archivos YAML

Se actualizan los manifiestos con la imagen publicada en Docker Hub antes de aplicarlos al clúster.

```bash
# Editar el deployment con el usuario y tag correctos
nano K8S_files/webapp-deployment.yaml
# Reemplazar <nombre_de_usuario_en_docker_hub>, <nombre_del_repositorio> y <tag>

nano K8S_files/webapp-replicaset.yaml
# Aplicar los mismos cambios
```


![EDIT1](https://github.com/user-attachments/assets/270e4f87-1418-49c9-8ee1-74ccd56bb3fe)


![EDIT2](https://github.com/user-attachments/assets/25a2964b-b93f-42d6-9a95-088bbab1154e)


![IMPORTANTE](https://github.com/user-attachments/assets/b836709b-6707-4740-bb6b-39a0dc6889b5)

![pods](https://github.com/user-attachments/assets/62e41add-4d42-4c28-901d-da89fac8bd27)

---

### Fase 8 — Despliegue: Nodes y Deployment

Se valida el estado del clúster y se aplican todos los manifiestos al clúster Kubernetes.

```bash
# Verificar estado del clúster
kubectl get nodes

# Aplicar manifiestos
kubectl apply -f K8S_files/webapp-configmap.yaml
kubectl apply -f K8S_files/webapp-dhsecret.yaml
kubectl apply -f K8S_files/webapp-dbsecret.yaml
kubectl apply -f K8S_files/webapp-deployment.yaml
kubectl apply -f K8S_files/webapp-replicaset.yaml
kubectl apply -f K8S_files/webapp-service.yaml

# Verificar recursos creados
kubectl get pods
kubectl get deployments
kubectl get services
```

>  **Resultado esperado:** Todos los nodos en estado `Ready` y los Pods en estado `Running`.

![DEPLOYMENTS](https://github.com/user-attachments/assets/f0267e5a-cd05-4bd0-a009-f3bfd212532d)

![SERVICES](https://github.com/user-attachments/assets/186d8779-78c2-4249-9024-37538a0b4f65)

---

### Fase 9 — Exposición del Servicio (Describe SVC)

Se inspecciona el servicio para obtener la información de acceso a la aplicación.

```bash
kubectl describe svc webapp-service

# Si se requiere port-forward (entornos sin IP externa)
kubectl port-forward svc/webapp-service 8080:80
```

Una vez obtenida la IP externa o el puerto, se accede a la aplicación desde el navegador:

```
http://<EXTERNAL_IP>:30001
```

![svc](https://github.com/user-attachments/assets/df466a31-4acf-487b-82fd-d8ff274271f2)


---

### Fase 10 — Escalamiento

Se escala el Deployment a 3 réplicas para demostrar la capacidad de escalamiento horizontal.

```bash
kubectl scale deployment webapp-deployment --replicas=3

# Verificar los pods creados
kubectl get pods
```

>  **Resultado esperado:** 3 Pods en estado `Running` asociados al Deployment.


![SCALA1](https://github.com/user-attachments/assets/325586d0-d194-40e7-bced-63742aa89f77)


![SCALA2](https://github.com/user-attachments/assets/fc6e0c0a-14f0-426f-8a1c-2df8cb5a782c)

---

### Fase 11 — Self-Healing (Prueba de Resiliencia)

Se elimina un Pod manualmente para observar el comportamiento de auto-recuperación de Kubernetes.

```bash
# Obtener el nombre de un pod
kubectl get pods

# Eliminar un pod manualmente
kubectl delete pod <nombre-pod>

# Observar la recreación automática
kubectl get pods -w
```

> **¿Qué ocurre automáticamente?**  
> El **ReplicaSet** detecta que el número actual de Pods es menor al deseado y crea un nuevo Pod de forma inmediata para restaurar el estado declarado.
>
> **¿Quién recrea el pod?**  
> El **ReplicaSet Controller**, que es parte del Control Plane de Kubernetes, es el responsable de monitorear continuamente el estado y garantizar que siempre haya el número correcto de réplicas activas.


![ter](https://github.com/user-attachments/assets/4d119d16-4796-4f83-9682-1cd359ae2ff8)

---

### Fase 12 — Limpieza de Recursos (Destroy)

Se eliminan todos los recursos creados durante el laboratorio.

```bash
kubectl delete deployment webapp-deployment
kubectl delete replicaset webapp-replicaset
kubectl delete service webapp-service
kubectl delete configmap webapp-configmap
kubectl delete secret webapp-dhsecret webapp-dbsecret

# Verificar que no queden recursos
kubectl get all
```


---

##  Objetivos Opcionales (Retos Adicionales)

### Cambiar la imagen del Deployment

```bash
kubectl set image deployment/webapp-deployment webapp=<nueva-imagen>:<tag>
kubectl rollout status deployment/webapp-deployment
```

### Implementar Variables de Entorno

```yaml
env:
  - name: APP_ENV
    value: "produccion"
  - name: DB_HOST
    valueFrom:
      configMapKeyRef:
        name: webapp-configmap
        key: db_host
```

### Crear un Service tipo NodePort

```yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp-nodeport
spec:
  type: NodePort
  selector:
    app: webapp
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

### Analizar Logs de un Pod

```bash
kubectl logs <nombre-pod>
kubectl logs <nombre-pod> --previous   # logs del pod anterior (útil tras crash)
kubectl logs <nombre-pod> -f           # modo seguimiento en tiempo real
```


![OP1](https://github.com/user-attachments/assets/557e4a50-595d-410e-9e1b-0e01206fd70a)


![OP2](https://github.com/user-attachments/assets/2aafa147-b2df-4d9d-8778-b7569f0f3e36)



![op3](https://github.com/user-attachments/assets/30268e17-22a5-4f4c-b77d-10c051b10065)

![OP4](https://github.com/user-attachments/assets/f20edff7-d2a3-4312-8431-1002acd6ee23)

---

##  Resultados Obtenidos

| Criterio                              | Estado |
|---------------------------------------|--------|
| Clúster funcional y operativo         | ✅     |
| Aplicación desplegada correctamente   | ✅     |
| Servicio accesible                    | ✅     |
| Escalamiento exitoso (mínimo 3 pods)  | ✅     |
| Evidencia clara de self-healing       | ✅     |

---

Este laboratorio permitió simular un escenario real de infraestructura donde se desplegó y validó una aplicación contenerizada sobre un clúster Kubernetes construido manualmente con `kubeadm`. A lo largo de las fases se comprendió no solo el *cómo* ejecutar los comandos, sino el *por qué* de cada componente: desde el rol del Deployment como controlador de estado declarativo, hasta el comportamiento de auto-recuperación gestionado por el ReplicaSet Controller, diferenciando claramente este entorno de soluciones gestionadas como EKS o GKE.
