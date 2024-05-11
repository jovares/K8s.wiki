## Crear un deploy.
Command.
 kubectl run httpd --image= <image> --requests=cpu=100m --limits=cpu=200m --expose --port=80
## Ver un deploy en formato Yaml
kubectl get -o yaml <deployment>
## Correr un comando cada 2 segundo
Watch <Comand>
<img width="248" alt="image" src="https://github.com/jovares/K8s/assets/20861008/559291de-1ac8-497c-a6cb-834162ffeb89">
## Estresar la cpu de los pods
kubectl run apache-bench -i --tty --rm --image=httpd -- ab -n 500000 -c 1000 http://httpd.default.svc.cluster.local/
-n: numero de request que se va hacer
-c: numero de request concurrentes.
## Editar un POD
kubectl edit <POD , hpa, etc>
<img width="250" alt="image" src="https://github.com/jovares/K8s/assets/20861008/83d146d3-7fe5-4fde-b17c-0720d6a9a8f1">
## Ver todos los objectos en K8s
kubectl get all
<img width="362" alt="image" src="https://github.com/jovares/K8s/assets/20861008/74443a76-2792-49b7-80c6-61bfaa474700">

## Actualiza Objectos
*  `kubeclt edit deployments nginx`
*  `kubeclt replace -f naginx.yaml`
*  `kubeclt replace --force -f naginx.yaml`

## Escarla pods
  *  `kubeclt scale deployment neginx --replicas=5`

## Generar un manifiesto de POD
 * `kubectl run nginx --image=nginx --dry-run=client -o yaml`

## Generar un manifiesto de Services
* `kubectl expose pod redis --port=6379 --name redis-service --dry-run=client -o yaml`

## crear un pod y exponerlo 
* `kubectl run httpd --image=<images> --port=<port> --expose=true`

## Ver los pod por Labels
* `kubectl get pods --selector env=dev`
* `kubectl get pods --selector env=dev --no-headers`

## Extraer el yaml de un pod.
* `kubectl get pod <pod> -o yaml > <pod>.yaml`

## Reemplazar un pod con un Yaml
* `k replace --force -f <file.yml>`

## Deployar un .yaml en un namespace
* 'kubectl apply -f <file.yaml> --namespace <name-namespace>'
 
