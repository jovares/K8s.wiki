## Ques es?
Es una propiedad en los nodes que repele a colocacion de uno Pods en un Node.


## Comando
* `kubectl taint nodes node-name key=value:taint-effect`

un pod sin toleracia a un nodo que hara
1. NoSchedule
1. PreferNoSchedule
1. NoExecute

Ejemplo:
* `kubectl taint nodes node1 key=blue:NoSchedule`

<img width="208" alt="image" src="https://github.com/jovares/K8s/assets/20861008/d7a63be0-65c7-4967-b69d-5a20c39da243">
