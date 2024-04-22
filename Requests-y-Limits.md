## Request
nos permite reserva una cierta cantidad de recursos en los nodos.

## Limits
nos permite limitar el consumo de RAM y/o CPU para los PODS en los nodos.

## LimitRange
Podemos definir limits y request por defecto a nivel de NS


![image](https://github.com/jovares/K8s/assets/20861008/75d7cb79-b159-4387-9066-53bcbf072bc3)

## Comandos

## Ver todos los limitrange configurados
* `kubectl get limitrange -A`


* `kubectl delete limitrange container-limits -n <Namespaces>`

## Ver mas informacion

* `kubectl describe limitrange container-limits -n <Namespaces>`

![image](https://github.com/jovares/K8s/assets/20861008/20de1d02-4485-4d74-bb7c-d1b66f66f9a7)


* `kubectl get resourcequota -A`
* `kubectl describe resourcequota nuvalab-resource-quota -n <Namespaces>`
* `kubectl delete resourcequota  nuvalab-resource-quota -n <Namespaces>`


