# Uruchomienie usługi LLM (`llamafile`) w jednowęzłowym klastrze k3s

## 1. Opis środowiska i architektury
* Jednowęzłowy klaster `k3s` uruchomiony na maszynie wirtualnej z interfejsem host-only `192.168.56.101` (`enp0s8`).
* Usługa uruchamia model językowy `Qwen3.5-0.8B-Q8_0.gguf` z obrazu `docker.io/patinara/llamafile-service:1.0` (zaktualizowanego podczas testów do `:1.1`).
* Kontener działa jako użytkownik nie-root (`runAsNonRoot: true`, `runAsUser: 1000`) z katalogiem roboczym i wolumenem `emptyDir` w `/tmp`.
* Parametry uruchomienia (w tym `HOST`, `PORT` oraz liczba wątków `THREADS`) są przekazywane z `ConfigMap` (`llm-config`).
* Ruch zewnętrzny jest kierowany przez `Service` (`llm-service`) na porcie `8080` na adresie `externalIPs: 192.168.56.101`.

## 2. Manifesty Kubernetes (`k8s/`)

### `k8s/configmap.yaml`
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: llm-config
data:
  HOST: "0.0.0.0"
  PORT: "8080"
  THREADS: "4"
```

### `k8s/service.yaml`
```yaml
apiVersion: v1
kind: Service
metadata:
  name: llm-service
spec:
  selector:
    app: llm
  ports:
    - protocol: TCP
      port: 8080
      targetPort: 8080
  externalIPs:
    - 192.168.56.101
```

### `k8s/deployment.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: llm
spec:
  replicas: 1
  selector:
    matchLabels:
      app: llm
  template:
    metadata:
      labels:
        app: llm
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
      containers:
        - name: llm
          image: docker.io/patinara/llamafile-service:1.0
          imagePullPolicy: IfNotPresent
          workingDir: /tmp
          env:
            - name: TMPDIR
              value: /tmp
          envFrom:
            - configMapRef:
                name: llm-config
          ports:
            - containerPort: 8080
          resources:
            requests:
              cpu: "1"
              memory: "2Gi"
            limits:
              cpu: "4"
              memory: "6Gi"
          startupProbe:
            httpGet:
              path: /v1/models
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
            failureThreshold: 24
          volumeMounts:
            - name: tmp-dir
              mountPath: /tmp
      volumes:
        - name: tmp-dir
          emptyDir: {}
```

## 3. Przykładowe zapytanie curl i odpowiedź modelu
Zapytanie `POST /v1/chat/completions`:
```bash
curl -sS -X POST [http://192.168.56.101:8080/v1/chat/completions](http://192.168.56.101:8080/v1/chat/completions) \
  -H "Content-Type: application/json" \
  -d '{"model":"/zip/Qwen3.5-0.8B-Q8_0.gguf","messages":[{"role":"user","content":"Napisz krotko: dziala"}],"max_tokens":20,"stream":false}'
```

Odpowiedź modelu:
```bash
{
  "choices": [
    {
      "finish_reason": "stop",
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "Działa."
      }
    }
  ],
  "created": 1796410745,
  "model": "/zip/Qwen3.5-0.8B-Q8_0.gguf",
  "system_fingerprint": "b1789468725-0177dcc73",
  "object": "chat.completion",
  "usage": {
    "completion_tokens": 4,
    "prompt_tokens": 22,
    "total_tokens": 26,
    "prompt_tokens_details": {
      "cached_tokens": 18
    }
  },
  "id": "chatcmpl-nKvzyoEb0vj9CIgmUf559C2yF9y0hwoR"
}
```
## 4. Przebieg aktualizacji, błędu i wycofania wdrożenia
1. **Aktualizacja do nowego znacznika (`:1.1`) podczas pętli `curl`:** podczas trwającej pętli zapytań `HTTP` do `/v1/models` wykonano `kubectl set image deployment/llm llm=docker.io/patinara/llamafile-service:1.1` oraz `kubectl rollout status deployment/llm`. Wszystkie zapytania zakończyły się kodem `HTTP 200` (brak przerwy w działaniu).
2. **Wdrożenie nieistniejącego znacznika obrazu:** ustawienie nieistniejącego tagu spowodowało status `ImagePullBackOff` na nowym Podzie, podczas gdy dotychczasowy Pod nadal obsługiwał zapytania bez przerwy.
3. **Wycofanie zmian (`rollout undo`):** polecenie `kubectl rollout undo deployment/llm` przywróciło działającą wersję wdrożenia, a usunięcie Poda poleceniem `kubectl delete pod` potwierdziło samoczynne odtworzenie Poda.

## 5. Porównanie: Docker Compose vs k3s

| Kryterium | Docker Compose | k3s (jednowęzłowy klaster) |
| :--- | :--- | :--- |
| Zużycie pamięci przez usługę | Zbliżone zużycie pamięci RAM przez sam proces modelu/kontenera (zależne od modelu i kontekstu) | Zbliżone zużycie pamięci RAM przez sam kontener z modelem, kontrolowane przez `resources.requests` i `resources.limits` |
| Zużycie pamięci przez system zarządzający | Niskie — lekki demon Docker / Compose bez pełnego panelu sterowania Kubernetes | Wyższe — dodatkowy narzut pamięciowy komponentów `k3s` (API server, kontrolery, runtime kontenerów) |
| Czas od uruchomienia do pierwszej odpowiedzi | Szybszy — bezpośredni start kontenera bez narzutu harmonogramowania i sond klastra | Dłuższy — obejmuje uruchomienie obiektów k3s, przejście `startupProbe` (sprawdzającej `/v1/models`) oraz załadowanie modelu |
| Liczba kroków do uruchomienia na nowej maszynie | Mniejsza — instalacja Docker/Compose, zatrzymanie ewentualnej usługi i uruchomienie jednym poleceniem `docker compose up -d` | Większa — instalacja `k3s`, weryfikacja węzła, import obrazu z oznaczoną wersją, zatrzymanie poprzedniej usługi i `kubectl apply -f k8s/` |

## 6. Instrukcja odtworzenia zadania na nowej maszynie
1. Przygotuj maszynę wirtualną z interfejsem host-only (`192.168.56.101`) i zatrzymaj poprzednią usługę zajmującą zasoby lub port.
2. Zainstaluj jednowęzłowy klaster `k3s` i sprawdź poleceniem `kubectl get nodes -o wide`, że węzeł ma status `Ready` oraz adres interfejsu host-only.
3. Zaimportuj obraz usługi z konkretnym tagiem (np. `1.0`) do klastra (`k3s ctr images import ...`).
4. Sklonuj repozytorium i umieść manifesty `configmap.yaml`, `service.yaml` oraz `deployment.yaml` w katalogu `k8s/`.
5. Uruchom usługę poleceniem `kubectl apply -f k8s/` i poczekaj, aż `startupProbe` zakończy się sukcesem, a Pod osiągnie stan `1/1 Running`.
6. Zweryfikuj REST API na adresie host-only (`http://192.168.56.101:8080/v1/models` oraz `POST /v1/chat/completions`) oraz brak dostępu na innych adresach (np. `127.0.0.1:8080`).
7. Przetestuj aktualizację do nowego tagu podczas pętli `curl`, wdrożenie nieistniejącego tagu, `kubectl rollout undo`, usunięcie Poda (`kubectl delete pod`) oraz restart maszyny wirtualnej.

## 7. Wynik `kubectl get all`
```text
```NAME                      READY   STATUS    RESTARTS   AGE
pod/llm-684886798-lcpqj   1/1     Running   0          24m

NAME                  TYPE        CLUSTER-IP     EXTERNAL-IP      PORT(S)    AGE
service/kubernetes    ClusterIP   10.43.0.1      <none>           443/TCP    94m
service/llm-service   ClusterIP   10.43.20.216   192.168.56.101   8080/TCP   49m

NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/llm   1/1     1            1           49m

NAME                             DESIRED   CURRENT   READY   AGE
replicaset.apps/llm-684886798    1         1         1       24m
replicaset.apps/llm-686f6f7d9f   0         0         0       41m
replicaset.apps/llm-6b75d999b4   0         0         0       35m
replicaset.apps/llm-75f4cb47c5   0         0         0       43m
replicaset.apps/llm-7887ccb49    0         0         0       26m
replicaset.apps/llm-9b99b8dc7    0         0         0       49m


## 8. Wynik `kubectl describe pod`
```text
Name:             llm-684886798-lcpqj
Namespace:        default
Priority:         0
Service Account:  default
Node:             patrycja-virtualbox/192.168.56.101
Start Time:       Fri, 04 Dec 2026 20:00:08 +0100
Labels:           app=llm
                  pod-template-hash=684886798
Annotations:      <none>
Status:           Running
IP:               10.42.0.16
IPs:
  IP:           10.42.0.16
Controlled By:  ReplicaSet/llm-684886798
Containers:
  llm:
    Container ID:   containerd://18c3784184d61ebdcf6c4bff46395dadb5081d992c1c06f68cede133d8b94bba
    Image:          docker.io/patinara/llamafile-service:1.1
    Image ID:       sha256:253770d2580992b3745a77dbe4e94607c55eed6fc522cf43af2746e67f6e6dbe
    Port:           8080/TCP
    Host Port:      0/TCP
    State:          Running
      Started:      Fri, 04 Dec 2026 20:04:37 +0100
    Ready:          True
    Restart Count:  0
    Limits:
      cpu:     4
      memory:  6Gi
    Requests:
      cpu:     1
      memory:  2Gi
    Startup:   http-get http://:8080/v1/models delay=5s timeout=1s period=5s successThreshold=1 failureThreshold=24
    Environment Variables from:
      llm-config  ConfigMap  Optional: false
    Environment:
      TMPDIR:  /tmp
    Mounts:
      /tmp from tmp-dir (rw)
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-5dltz (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True 
  Initialized                 True 
  Ready                       True 
  ContainersReady             True 
  PodScheduled                True 
Volumes:
  tmp-dir:
    Type:       EmptyDir (a temporary directory that shares a pod's lifetime)
    Medium:     
    SizeLimit:  <unset>
  kube-api-access-5dltz:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    Optional:                false
    DownwardAPI:             true
QoS Class:                   Burstable
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type     Reason     Age                 From               Message
  ----     ------     ----                ----               -------
  Normal   Scheduled  24m                 default-scheduler  Successfully assigned default/llm-684886798-lcpqj to patrycja-virtualbox
  Normal   Pulling    21m (x5 over 24m)   kubelet            spec.containers{llm}: Pulling image "docker.io/patinara/llamafile-service:1.1"
  Warning  Failed     21m (x5 over 24m)   kubelet            spec.containers{llm}: Failed to pull image "docker.io/patinara/llamafile-service:1.1": rpc error: code = NotFound desc = failed to pull and unpack image "docker.io/patinara/llamafile-service:1.1": failed to resolve reference "docker.io/patinara/llamafile-service:1.1": docker.io/patinara/llamafile-service:1.1: not found
  Warning  Failed     21m (x5 over 24m)   kubelet            spec.containers{llm}: Error: ErrImagePull
  Warning  Failed     20m (x15 over 24m)  kubelet            spec.containers{llm}: Error: ImagePullBackOff
  Normal   BackOff    20m (x16 over 24m)  kubelet            spec.containers{llm}: Back-off pulling image "docker.io/patinara/llamafile-service:1.1"
  Normal   Pulled     20m                 kubelet            spec.containers{llm}: Container image "docker.io/patinara/llamafile-service:1.1" already present on machine and can be accessed by the pod
  Normal   Created    20m                 kubelet            spec.containers{llm}: Container created
  Normal   Started    20m                 kubelet            spec.containers{llm}: Container started

```
