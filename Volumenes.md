Los volumenes en K8s nos permite mantener la persistencia en los contenedores, por ende la informacion que se guarde en estos no muere con el contenedor sino que persiste.
Tipos de volumenes
1) EmptyDir: persiste a nivel del pod
   <img width="188" alt="image" src="https://github.com/jovares/K8s/assets/20861008/255bd363-7ce4-4e5e-a3f1-69c2fdc4fcc9">

2) HostPath: este se crea en los host o Worker, y los contenedores hosteados en estos pueden hacer uso de dichos volumenes.
3) Cloud Volumen: 

Persistent Volumen

PV:
PVC: es la reclamacion de un PV

si se elimina un PVC
1) Retain
2) Recycle: elimina la Data con el fin de reutilizar el PV y el recurso de Data en Nube
3) Delete: al borrar el PVC se borra el PV y el recurso de Data en Nube