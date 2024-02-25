Los volumenes en K8s nos permite mantener la persistencia en los contenedores, por ende la informacion que se guarde en estos no muere con el contenedor sino que persiste.
Tipos de volumenes
1) EmptyDir: persiste a nivel del pod
2) HostPath: este se crea en los host o Worker, y los contenedores hosteados en estos pueden hacer uso de dichos volumenes.
