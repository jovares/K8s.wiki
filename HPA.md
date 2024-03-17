Horizontal Pod Autoscaler
es un componente que va a escalar pods basados en metricas.
Solo escala por CPU.

## Crear un HPA
kubectl autoscale deployment/http --cpu-percent=50 --min=1 --max=10

## Metric Server
Es un agregador de datos de uso de recursos en su clúster y no se implementa de forma predeterminada en los clústeres de Amazon EKS.





