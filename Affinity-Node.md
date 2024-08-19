## Que es

## Agregar un Label
Comando:
* ` kubectl label nodes <your-node-name> <Labels>`
<img width="551" alt="image" src="https://github.com/user-attachments/assets/73eaf36a-869f-44f1-ac77-055976106c69">

kubectl taint nodes nodol key=value: efecto-t

NoSchedule
Un nuevo pod no va a caer en este nodo

PreferNoSchedule
Soft

NoExecute
Saca el pod si está en el nodo

validar el Taint de un nodo.
node-role. kubernetes. io/master: NoSchedule
kubectl describe node kubemaster | grep Taint

Taints:

Ejemplo:

kubectl taint nodes nodol miapp=azul:NoSchedule

apiVersion:
kind: Pod
metadata:
name: miapp-pod
spec:
containers:
- name: nginx-container
image: nginx
tolerations:
- key: "miapp"
operator: "Equal"
value: "azul"
effect: "NoSchedule"

<img width="500" alt="image" src="https://github.com/jovares/K8s/assets/20861008/3532ca12-a10f-486d-aa39-195a5eb1c691">

![image](https://github.com/jovares/K8s/assets/20861008/f50f5a30-d620-4a3e-b990-3fa3f90efe0b)

![image](https://github.com/jovares/K8s/assets/20861008/21fe6db6-f962-4b31-97be-5dd32a1cc9d1)


