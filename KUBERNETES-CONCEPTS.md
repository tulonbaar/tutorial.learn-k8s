# Przewodnik po komponentach Kubernetes

## Spis treści
1. [Pod](#pod)
2. [Deployment](#deployment)
3. [Service](#service)
4. [ConfigMap](#configmap)
5. [Gateway & HTTPRoute](#gateway--httproute)
6. [Porównanie typów Service](#porównanie-typów-service)

---

## Pod

### Czym jest?
**Pod** to najmniejsza jednostka w Kubernetes - kontener lub grupa kontenerów działających razem.

### Charakterystyka
- **Efemeryczny** - może być usunięty i odtworzony w każdej chwili
- **Własny IP** - każdy pod ma unikalny IP (wewnętrzny w klastrze)
- **Współdzielone zasoby** - kontenery w jednym podzie współdzielą:
  - Sieć (localhost)
  - Storage (volumes)
  - Namespace (IPC, UTS)

### Kiedy używać?
Zazwyczaj **NIE tworzymy podów bezpośrednio**. Używamy Deployment, StatefulSet lub Job.

### Przykład
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: moj-pod
spec:
  containers:
  - name: nginx
    image: nginx:latest
```

### Problemy
- ❌ Brak automatycznego restartowania
- ❌ Brak skalowania
- ❌ Brak zarządzania aktualizacjami
- ❌ Po usunięciu - znika na zawsze

---

## Deployment

### Czym jest?
**Deployment** to kontroler zarządzający zestawem identycznych podów (replik).

### Charakterystyka
- **Deklaratywny** - opisujesz pożądany stan, Kubernetes go utrzymuje
- **Skalowanie** - łatwo zmieniasz liczbę replik
- **Rolling updates** - stopniowa aktualizacja bez przestojów
- **Rollback** - możliwość cofnięcia do poprzedniej wersji
- **Self-healing** - automatyczne odtwarzanie usuniętych podów

### Kluczowe funkcje

#### 1. Replicas (liczba kopii)
```yaml
spec:
  replicas: 10  # 10 identycznych podów
```

#### 2. Selector (jak znaleźć pody)
```yaml
spec:
  selector:
    matchLabels:
      app: synergychat-web
```

#### 3. Template (wzorzec poda)
```yaml
spec:
  template:
    metadata:
      labels:
        app: synergychat-web
    spec:
      containers:
      - name: web
        image: synergychat-web:latest
```

### Przykład z naszej aplikacji
```yaml
# web-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: synergychat-web
spec:
  replicas: 10                    # ← 10 instancji web
  selector:
    matchLabels:
      app: synergychat-web        # ← Jak znaleźć pody
  template:
    metadata:
      labels:
        app: synergychat-web      # ← Label dla podów
    spec:
      containers:
      - name: synergychat-web
        image: bootdotdev/synergychat-web:latest
        env:
        - name: API_URL
          valueFrom:
            configMapKeyRef:      # ← Pobiera z ConfigMap
              name: synergychat-web-configmap
              key: API_URL
```

### Co się dzieje po usunięciu poda?
```bash
kubectl delete pod synergychat-web-xxxxx
```
Deployment **natychmiast tworzy nowy pod**, aby utrzymać 10 replik.

---

## Service

### Czym jest?
**Service** to stały punkt dostępu do zestawu podów. Rozwiązuje problem dynamicznych IP podów.

### Problem, który rozwiązuje
```
Pod 1: IP 10.1.2.3  ← zostaje usunięty
Pod 1: IP 10.1.2.7  ← nowy pod, NOWY IP!
```
**Service** daje jeden stały adres dla wszystkich podów.

### Jak działa?
1. Service ma **selector** - znajduje pody po labelach
2. Kubernetes tworzy **Endpoints** - listę IP wszystkich pasujących podów
3. Service **load-balancuje** ruch między pody

### Typy Service (szczegóły niżej)
- **ClusterIP** - dostęp tylko z klastra (domyślny)
- **NodePort** - dostęp przez port na każdym node
- **LoadBalancer** - zewnętrzny load balancer (cloud)
- **ExternalName** - alias DNS

### Przykład z naszej aplikacji
```yaml
# api-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: api-service              # ← Nazwa DNS: api-service
spec:
  type: ClusterIP               # ← Dostęp tylko wewnętrzny
  selector:
    app: synergychat-api        # ← Znajduje pody z tym labelem
  ports:
  - port: 80                    # ← Port Service
    targetPort: 8080            # ← Port w podzie
```

### DNS w Kubernetes
Po stworzeniu Service, Kubernetes tworzy wpis DNS:
```
api-service                      # w tym samym namespace
api-service.default             # z nazwą namespace
api-service.default.svc.cluster.local  # pełna nazwa
```

---

## ConfigMap

### Czym jest?
**ConfigMap** to obiekt przechowujący konfigurację (klucz-wartość).

### Dlaczego?
Oddziela konfigurację od kodu aplikacji:
- ✅ Jedna aplikacja, różne środowiska (dev, prod)
- ✅ Zmiana konfiguracji bez rebuildowania obrazu
- ✅ Wspólna konfiguracja dla wielu podów

### Sposoby użycia

#### 1. Zmienne środowiskowe (nasze rozwiązanie)
```yaml
# web-configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: synergychat-web-configmap
data:
  API_URL: "http://synchatapi.internal"
  WEB_PORT: "8080"
```

```yaml
# web-deployment.yaml
env:
- name: API_URL
  valueFrom:
    configMapKeyRef:
      name: synergychat-web-configmap
      key: API_URL
```

#### 2. Plik w volume
```yaml
volumes:
- name: config
  configMap:
    name: app-config
```

#### 3. Argumenty wiersza poleceń
```yaml
command: ["./app"]
args:
- "--config=$(CONFIG_FILE)"
```

### Ważne
- ❗ **Nie szyfrowany** - nie przechowuj haseł (użyj Secret)
- ❗ Limit **1 MB** danych
- ❗ Zmiana ConfigMap nie restartuje podów automatycznie

---

## Gateway & HTTPRoute

### Gateway API (nowy standard)
Następca Ingress - bardziej elastyczny routing HTTP/HTTPS.

### Architektura

#### 1. GatewayClass (typ)
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: istio  # lub nginx, envoy, traefik
spec:
  controllerName: istio.io/gateway-controller
```
**Analogia:** "marka samochodu" - definiuje implementację

#### 2. Gateway (instancja)
```yaml
# app-gateway.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: app-gateway
spec:
  gatewayClassName: istio        # ← Używa GatewayClass
  listeners:
  - name: http
    protocol: HTTP
    port: 80
```
**Analogia:** "konkretny samochód" - punkt wejścia dla ruchu

#### 3. HTTPRoute (reguły routingu)
```yaml
# api-httproute.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: api-httproute
spec:
  parentRefs:
  - name: app-gateway           # ← Przypisany do Gateway
  hostnames:
  - "synchatapi.internal"       # ← Domena
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: api-service         # ← Service backend
      port: 80
```

### Przepływ ruchu
```mermaid
graph LR
    subgraph Internet
        Client[Client/Browser]
    end
    
    subgraph "Gateway Layer"
        GW[app-gateway<br/>Port 80]
        Route[HTTPRoute<br/>synchatapi.internal]
    end
    
    subgraph "Service Layer"
        Svc[api-service<br/>ClusterIP<br/>Port 80]
    end
    
    subgraph "Pod Layer"
        Pod1[api-pod-1<br/>10.1.2.3:8080]
        Pod2[api-pod-2<br/>10.1.2.7:8080]
        Pod3[api-pod-3<br/>10.1.2.9:8080]
    end
    
    Client -->|HTTP Request| GW
    GW -->|Check hostname| Route
    Route -->|Forward| Svc
    Svc -->|Load Balance| Pod1
    Svc -->|Load Balance| Pod2
    Svc -->|Load Balance| Pod3
    
    classDef gateway fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    classDef service fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    classDef pod fill:#fff3e0,stroke:#e65100,stroke-width:2px
    
    class GW,Route gateway
    class Svc service
    class Pod1,Pod2,Pod3 pod
```

### DNS w Gateway API
Gateway tworzy **własny DNS resolver** dla hostname'ów:
- `synchatapi.internal` → api-service
- `synchat.internal` → web-service

**Ważne:** To NIE jest natywny DNS Kubernetes!

---

## Porównanie typów Service

### 1. ClusterIP (domyślny)

#### Czym jest?
Service dostępny **tylko wewnątrz klastra**.

#### Kiedy używać?
- Komunikacja między serwisami w klastrze
- Backend API niedostępne z zewnątrz
- Bazy danych

#### Przykład
```yaml
apiVersion: v1
kind: Service
metadata:
  name: api-service
spec:
  type: ClusterIP              # lub pomiń (to domyślne)
  selector:
    app: synergychat-api
  ports:
  - port: 80
    targetPort: 8080
```

#### Dostęp
```bash
# Z innego poda w klastrze:
curl http://api-service:80

# Z zewnątrz klastra:
❌ BRAK DOSTĘPU
```

#### IP
```bash
kubectl get svc api-service
# NAME          TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)
# api-service   ClusterIP   10.100.95.68   <none>        80/TCP
```
`10.100.95.68` - wirtualne IP wewnątrz klastra

---

### 2. NodePort

#### Czym jest?
Service wystawiający port na **każdym node w klastrze** (30000-32767).

#### Kiedy używać?
- Testowanie lokalne
- Małe środowiska bez load balancera
- Dostęp bezpośredni do node

#### Przykład
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: NodePort
  selector:
    app: synergychat-web
  ports:
  - port: 80           # Port Service (wewnętrzny)
    targetPort: 8080   # Port w podzie
    nodePort: 30080    # Port na każdym node (opcjonalne)
```

#### Dostęp
```bash
# Z innego poda:
curl http://web-service:80

# Z zewnątrz (z dowolnego node):
curl http://<NODE_IP>:30080
curl http://192.168.1.10:30080
```

#### Schemat
```mermaid
graph TD
    Internet[Internet/Localhost]
    
    subgraph "Node Layer"
        N1[Node 1<br/>IP:30080]
        N2[Node 2<br/>IP:30080]
        N3[Node 3<br/>IP:30080]
    end
    
    Svc[Service web-service<br/>Port 80]
    
    subgraph Pods
        P1[Pod:8080]
        P2[Pod:8080]
        P3[Pod:8080]
    end
    
    Internet --> N1
    Internet --> N2
    Internet --> N3
    N1 --> Svc
    N2 --> Svc
    N3 --> Svc
    Svc --> P1
    Svc --> P2
    Svc --> P3
    
    classDef node fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    classDef service fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    classDef pod fill:#fff3e0,stroke:#e65100,stroke-width:2px
    
    class N1,N2,N3 node
    class Svc service
    class P1,P2,P3 pod
```

#### Wady
- ❌ Musisz znać IP node
- ❌ Port w wysokim zakresie (30000+)
- ❌ Brak prawdziwego load balancingu między nodes

---

### 3. LoadBalancer

#### Czym jest?
Service tworzący **zewnętrzny load balancer** (AWS ELB, GCP LB, Azure LB).

#### Kiedy używać?
- Produkcja w chmurze
- Potrzeba prawdziwego load balancingu
- Jeden publiczny IP dla aplikacji

#### Przykład
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: LoadBalancer
  selector:
    app: synergychat-web
  ports:
  - port: 80
    targetPort: 8080
```

#### Dostęp
```bash
kubectl get svc web-service
# NAME          TYPE           CLUSTER-IP     EXTERNAL-IP      PORT(S)
# web-service   LoadBalancer   10.97.23.11    35.123.45.67     80:31234/TCP

# Z internetu:
curl http://35.123.45.67
```

#### Schemat
```mermaid
graph TD
    Internet[Internet]
    
    LB[Cloud Load Balancer<br/>35.123.45.67<br/>Health Checks]
    
    subgraph "Kubernetes Cluster"
        N1[Node 1]
        N2[Node 2]
        N3[Node 3]
        
        Svc[Service web-service<br/>ClusterIP]
        
        subgraph "Pods (10 replicas)"
            P1[Pod 1:8080]
            P2[Pod 2:8080]
            P3[Pod 3:8080]
            P4[Pod ...10:8080]
        end
    end
    
    Internet --> LB
    LB --> N1
    LB --> N2
    LB --> N3
    N1 --> Svc
    N2 --> Svc
    N3 --> Svc
    Svc --> P1
    Svc --> P2
    Svc --> P3
    Svc --> P4
    
    classDef lb fill:#ffebee,stroke:#c62828,stroke-width:3px
    classDef node fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    classDef service fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    classDef pod fill:#fff3e0,stroke:#e65100,stroke-width:2px
    
    class LB lb
    class N1,N2,N3 node
    class Svc service
    class P1,P2,P3,P4 pod
```

#### Uwagi
- ✅ Automatyczny health checks
- ✅ Rozproszenie ruchu między nodes
- ✅ Jeden publiczny IP
- ❌ **Kosztuje** (płatny w chmurze)
- ❌ Nie działa lokalnie (Minikube tworzy tunel)

---

### 4. ExternalName

#### Czym jest?
Alias DNS - przekierowanie na zewnętrzny serwis.

#### Kiedy używać?
- Integracja z zewnętrzną bazą danych
- Migracja (stary serwis poza klastrem)

#### Przykład
```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-db
spec:
  type: ExternalName
  externalName: mysql.example.com
```

#### Dostęp
```bash
# Z poda:
curl http://external-db
# Rozwiązuje się do: mysql.example.com
```

---

## Porównanie typów - tabela

| Typ | Dostęp z klastra | Dostęp z zewnątrz | Use case | Koszt |
|-----|-----------------|-------------------|----------|-------|
| **ClusterIP** | ✅ | ❌ | Backend, bazy danych | Darmowy |
| **NodePort** | ✅ | ✅ (Node IP:Port) | Testing, małe env | Darmowy |
| **LoadBalancer** | ✅ | ✅ (External IP) | Produkcja cloud | Płatny |
| **ExternalName** | ✅ (DNS alias) | N/A | Zewnętrzne serwisy | Darmowy |

---

## Gateway vs Service - kiedy co?

### Service (ClusterIP/NodePort/LB)
**Warstwa 4** (TCP/UDP) - prosta dystrybucja ruchu

```mermaid
graph LR
    Traffic[Ruch TCP/UDP] --> Service[Service<br/>Load Balancing]
    Service --> P1[Pod 1]
    Service --> P2[Pod 2]
    Service --> P3[Pod 3]
    
    classDef service fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    classDef pod fill:#fff3e0,stroke:#e65100,stroke-width:2px
    
    class Service service
    class P1,P2,P3 pod
```

### Gateway + HTTPRoute
**Warstwa 7** (HTTP/HTTPS) - inteligentny routing

```mermaid
graph TD
    Request[HTTP Request<br/>synchatapi.internal/api/users]
    
    GW[Gateway<br/>Inspects: hostname, path, headers]
    Route[HTTPRoute<br/>Routing Rules]
    
    S1[Service: users-api]
    S2[Service: messages-api]
    
    P1[Pod users-1]
    P2[Pod users-2]
    P3[Pod messages-1]
    P4[Pod messages-2]
    
    Request --> GW
    GW --> Route
    Route -->|/api/users| S1
    Route -->|/api/messages| S2
    S1 --> P1
    S1 --> P2
    S2 --> P3
    S2 --> P4
    
    classDef gateway fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    classDef service fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    classDef pod fill:#fff3e0,stroke:#e65100,stroke-width:2px
    
    class GW,Route gateway
    class S1,S2 service
    class P1,P2,P3,P4 pod
```

### Kiedy Gateway?
- ✅ HTTP/HTTPS routing
- ✅ Path-based routing (`/api/*` → API, `/web/*` → Web)
- ✅ Hostname routing (wiele domen)
- ✅ SSL termination
- ✅ Header-based routing
- ✅ Canary deployments (% ruchu)

### Kiedy Service?
- ✅ Prosta komunikacja TCP/UDP
- ✅ Wewnętrzna komunikacja (ClusterIP)
- ✅ Bazy danych, message queues
- ✅ Prosty load balancing

---

## Podsumowanie hierarchii

```mermaid
graph TB
    subgraph "Routing Layer"
        GW[Gateway<br/>punkt wejścia HTTP]
        HTTPRoute[HTTPRoute<br/>reguły routingu]
    end
    
    subgraph "Networking Layer"
        Svc[Service<br/>stabilny endpoint<br/>DNS: api-service<br/>Load balancing]
    end
    
    subgraph "Application Layer"
        Deploy[Deployment<br/>zarządzanie podami<br/>Scaling, Updates<br/>Self-healing]
    end
    
    subgraph "Runtime Layer"
        Pod[Pod<br/>kontener<br/>Efemeryczny<br/>Własny IP]
    end
    
    subgraph "Configuration"
        CM[ConfigMap<br/>Env variables<br/>Config files]
    end
    
    GW --> HTTPRoute
    HTTPRoute --> Svc
    Svc --> Deploy
    Deploy --> Pod
    CM -.->|provides config| Pod
    
    classDef routing fill:#e1f5ff,stroke:#01579b,stroke-width:3px
    classDef network fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px
    classDef app fill:#fff3e0,stroke:#e65100,stroke-width:3px
    classDef runtime fill:#f3e5f5,stroke:#4a148c,stroke-width:3px
    classDef config fill:#fce4ec,stroke:#880e4f,stroke-width:2px,stroke-dasharray: 5 5
    
    class GW,HTTPRoute routing
    class Svc network
    class Deploy app
    class Pod runtime
    class CM config
```

---

## Praktyczne pytania

### Jak aplikacja web znajduje API?

**Krok po kroku:**

```mermaid
sequenceDiagram
    autonumber
    participant Deploy as web-deployment<br/>(env: API_URL)
    participant App as Web Application
    participant DNS as Cluster DNS
    participant GW as app-gateway
    participant Route as api-httproute
    participant Svc as api-service
    participant Pod as api-pod

    Deploy->>App: Inject API_URL=http://synchatapi.internal
    App->>DNS: Resolve 'synchatapi.internal'
    DNS->>GW: Points to Gateway
    App->>GW: GET /api/messages
    GW->>Route: Match hostname 'synchatapi.internal'
    Route->>Svc: Forward to api-service:80
    Svc->>Pod: Load balance to pod:8080
    Pod-->>Svc: JSON response
    Svc-->>Route: Response
    Route-->>GW: Response
    GW-->>App: Response with data
```

1. **Deployment `web`** ma zmienną środowiskową:
   ```yaml
   env:
   - name: API_URL
     value: "http://synchatapi.internal"
   ```

2. **Aplikacja** robi request:
   ```javascript
   fetch('http://synchatapi.internal/api/messages')
   ```

3. **DNS w klastrze** rozwiązuje `synchatapi.internal`:
   - To NIE jest Service DNS (api-service)
   - To hostname z `api-httproute.yaml`

4. **Gateway** (`app-gateway`) przechwytuje request:
   ```yaml
   hostnames:
   - "synchatapi.internal"
   ```

5. **HTTPRoute** (`api-httproute`) routuje do:
   ```yaml
   backendRefs:
   - name: api-service
     port: 80
   ```

6. **Service** (`api-service`) load-balancuje do podów:
   ```yaml
   selector:
     app: synergychat-api
   ```

7. **Pod** API odpowiada na porcie 8080 (targetPort)

### Co się stanie po usunięciu poda API?

```mermaid
sequenceDiagram
    participant Admin
    participant Deploy as api-deployment
    participant Svc as api-service
    participant OldPod as Old Pod<br/>(memory: 100 messages)
    participant NewPod as New Pod<br/>(memory: empty)

    Admin->>OldPod: kubectl delete pod
    OldPod--xAdmin: Pod terminated
    Note over OldPod: ❌ Messages in RAM lost
    
    Deploy->>Deploy: Detect: 0/1 replicas
    Deploy->>NewPod: Create new pod
    NewPod->>Deploy: ✅ Ready
    
    NewPod->>Svc: Register in Endpoints
    Svc->>Svc: Update: Old IP → New IP
    
    Note over Svc: ✅ Service DNS still works
    Note over NewPod: ❌ Data lost (fresh memory)
```

**Wynik:**
1. ✅ **Deployment** tworzy nowy pod (self-healing)
2. ✅ **Service** aktualizuje Endpoints automatycznie
3. ✅ **Routing** działa dalej (Service ma stały DNS)
4. ❌ **Dane w pamięci** - ZNIKAJĄ (nowy pod = czysta pamięć)

### Dlaczego dane znikają?

Aplikacja API przechowuje wiadomości **w pamięci** (RAM):
```javascript
let messages = [];  // ← To znika z usuniętym podem
```

**Rozwiązanie:** Użyj bazy danych (PostgreSQL, MongoDB) w osobnym Deployment z PersistentVolume.

---

## Najlepsze praktyki

### 1. Używaj Deployment, nie Pod
❌ Nie:
```bash
kubectl run my-app --image=app:latest
```

✅ Tak:
```yaml
apiVersion: apps/v1
kind: Deployment
# ...
```

### 2. Service dla każdego Deployment
Zawsze twórz Service, nawet jeśli masz 1 pod.

### 3. ConfigMap dla konfiguracji
❌ Hardcoded w obrazie:
```dockerfile
ENV API_URL=http://api:8080
```

✅ ConfigMap:
```yaml
env:
- name: API_URL
  valueFrom:
    configMapKeyRef: ...
```

### 4. Labels konsekwentnie
```yaml
labels:
  app: synergychat-api
  version: v1
  environment: production
```

### 5. Resource limits
```yaml
resources:
  requests:
    memory: "64Mi"
    cpu: "250m"
  limits:
    memory: "128Mi"
    cpu: "500m"
```

---

## Dalsze zasoby

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Gateway API](https://gateway-api.sigs.k8s.io/)
- [Service Types](https://kubernetes.io/docs/concepts/services-networking/service/#publishing-services-service-types)
