## Que es un Secret
Es un objecto en K8s que nos permite proteger la data sensible.

estos se pueden ver desde un pods usando variables de entornos o montandolo como un volumen.
los secretos se encodean en Base64

Puede usar un secreto de tres maneras diferentes:

* Se puede montar como archivos en un volumen en contenedores dentro de un pod o una implementación.
* Se le puede hacer referencia como una variable de entorno en la especificación del pod o la implementación.
* Lo puede usar el Kubelet al extraer imágenes de registros privados a través de la clave imagePullSecret de la especificación del pod.