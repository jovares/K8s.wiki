## Crear un deploy.
Command.
 kubectl run httpd --image= <image> --requests=cpu=100m --limits=cpu=200m --expose --port=80
## Ver un deploy en formato Yaml
kubectl get -o yaml <deployment>
 
