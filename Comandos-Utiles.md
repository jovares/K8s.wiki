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


 
 
