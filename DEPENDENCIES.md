# Zależności plików konfiguracyjnych SynergyChat

## Struktura aplikacji

Aplikacja SynergyChat składa się z trzech głównych komponentów:
- **Web** - interfejs użytkownika (frontend)
- **API** - backend obsługujący logikę biznesową
- **Crawler** - serwis pobierający dane

## Mapa zależności

### 1. Web Application

#### `web-deployment.yaml`
**Zależy od:**
- `web-configmap.yaml` - pobiera zmienne środowiskowe (`API_URL`, `WEB_PORT`)

**Związane pliki:**
- `web-service.yaml` - eksponuje pody web
- `web-httproute.yaml` - routing ruchu do serwisu

**Funkcja:** Definiuje 10 replik aplikacji webowej

#### `web-configmap.yaml`
**Używany przez:**
- `web-deployment.yaml` - jako źródło zmiennych środowiskowych

**Kluczowe wartości:**
```yaml
API_URL: "http://synchatapi.internal"  # URL do API (przez Gateway)
WEB_PORT: "8080"                       # Port aplikacji webowej
```

#### `web-service.yaml`
**Zależy od:**
- `web-deployment.yaml` - selector `app: synergychat-web`

**Używany przez:**
- `web-httproute.yaml` - jako backend dla routingu

**Funkcja:** ClusterIP Service wystawiający port 80, przekierowujący na port 8080 podów

#### `web-httproute.yaml`
**Zależy od:**
- `web-service.yaml` - jako backendRef
- `app-gateway.yaml` - jako parentRef

**Funkcja:** Routing DNS `synchat.internal` → `web-service:80`

---

### 2. API Application

#### `api-deployment.yaml`
**Zależy od:**
- `api-configmap.yaml` - pobiera zmienną `API_PORT`

**Związane pliki:**
- `api-service.yaml` - eksponuje pody API
- `api-httproute.yaml` - routing ruchu do serwisu

**Funkcja:** Definiuje 1 replikę backendu API

#### `api-configmap.yaml`
**Używany przez:**
- `api-deployment.yaml` - jako źródło zmiennej środowiskowej

**Kluczowe wartości:**
```yaml
API_PORT: "8080"  # Port nasłuchiwania API
```

#### `api-service.yaml`
**Zależy od:**
- `api-deployment.yaml` - selector `app: synergychat-api`

**Używany przez:**
- `api-httproute.yaml` - jako backend dla routingu
- `web-deployment.yaml` - pośrednio, przez Gateway routing

**Funkcja:** ClusterIP Service wystawiający port 80, przekierowujący na port 8080 podów

#### `api-httproute.yaml`
**Zależy od:**
- `api-service.yaml` - jako backendRef
- `app-gateway.yaml` - jako parentRef

**Funkcja:** Routing DNS `synchatapi.internal` → `api-service:80`

---

### 3. Crawler Application

#### `crawler-deployment.yaml`
**Zależy od:**
- `crawler-configmap.yaml` - pobiera zmienne środowiskowe

**Związane pliki:**
- `crawler-service.yaml` - eksponuje pody crawler

**Funkcja:** Definiuje crawler do pobierania danych

#### `crawler-configmap.yaml`
**Używany przez:**
- `crawler-deployment.yaml` - jako źródło zmiennych środowiskowych

#### `crawler-service.yaml`
**Zależy od:**
- `crawler-deployment.yaml` - selector dla podów crawler

**Funkcja:** ClusterIP Service dla crawler (jeśli wymagana komunikacja z nim)

---

### 4. Gateway Infrastructure

#### `app-gatewayclass.yaml`
**Używany przez:**
- `app-gateway.yaml` - definiuje klasę Gateway

**Funkcja:** Definiuje typ Gateway (np. istio, nginx, envoy)

#### `app-gateway.yaml`
**Zależy od:**
- `app-gatewayclass.yaml` - jako gatewayClassName

**Używany przez:**
- `web-httproute.yaml` - jako parentRef
- `api-httproute.yaml` - jako parentRef

**Funkcja:** Centralny punkt wejścia dla całej aplikacji, zarządza routingiem HTTP

---

## Graf zależności

```mermaid
graph TD
    %% Gateway Infrastructure
    GWClass[app-gatewayclass.yaml<br/>GatewayClass]
    GW[app-gateway.yaml<br/>Gateway]
    
    %% Web Components
    WebCM[web-configmap.yaml<br/>ConfigMap]
    WebDep[web-deployment.yaml<br/>Deployment<br/>10 replicas]
    WebSvc[web-service.yaml<br/>Service ClusterIP<br/>Port 80→8080]
    WebRoute[web-httproute.yaml<br/>HTTPRoute<br/>synchat.internal]
    
    %% API Components
    ApiCM[api-configmap.yaml<br/>ConfigMap]
    ApiDep[api-deployment.yaml<br/>Deployment<br/>1 replica]
    ApiSvc[api-service.yaml<br/>Service ClusterIP<br/>Port 80→8080]
    ApiRoute[api-httproute.yaml<br/>HTTPRoute<br/>synchatapi.internal]
    
    %% Crawler Components
    CrawlerCM[crawler-configmap.yaml<br/>ConfigMap]
    CrawlerDep[crawler-deployment.yaml<br/>Deployment]
    CrawlerSvc[crawler-service.yaml<br/>Service]
    
    %% Gateway Dependencies
    GWClass --> GW
    GW --> WebRoute
    GW --> ApiRoute
    
    %% Web Dependencies
    WebCM --> WebDep
    WebDep --> WebSvc
    WebSvc --> WebRoute
    
    %% API Dependencies
    ApiCM --> ApiDep
    ApiDep --> ApiSvc
    ApiSvc --> ApiRoute
    
    %% Crawler Dependencies
    CrawlerCM --> CrawlerDep
    CrawlerDep --> CrawlerSvc
    
    %% Cross-component communication
    WebDep -.->|"HTTP Request<br/>synchatapi.internal"| GW
    GW -.->|routes to| ApiSvc
    
    %% Styling
    classDef gateway fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    classDef web fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    classDef api fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef crawler fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef config fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    
    class GWClass,GW gateway
    class WebRoute,WebSvc,WebDep web
    class ApiRoute,ApiSvc,ApiDep api
    class CrawlerSvc,CrawlerDep crawler
    class WebCM,ApiCM,CrawlerCM config
```

## Przepływ ruchu

### Ruch zewnętrzny → Web UI
```mermaid
sequenceDiagram
    participant User
    participant Gateway as app-gateway
    participant HTTPRoute as web-httproute
    participant Service as web-service
    participant Pods as web-deployment pods

    User->>Gateway: GET http://synchat.internal
    Gateway->>HTTPRoute: Match hostname?
    HTTPRoute->>Service: Route to web-service:80
    Service->>Pods: Load balance to pod:8080
    Pods-->>Service: Response
    Service-->>HTTPRoute: Response
    HTTPRoute-->>Gateway: Response
    Gateway-->>User: Response
```

### Komunikacja Web → API
```mermaid
sequenceDiagram
    participant WebPod as web-deployment pod
    participant Gateway as app-gateway
    participant APIRoute as api-httproute
    participant APISvc as api-service
    participant APIPod as api-deployment pod

    WebPod->>Gateway: fetch('http://synchatapi.internal/api/messages')
    Gateway->>APIRoute: Match hostname 'synchatapi.internal'
    APIRoute->>APISvc: Route to api-service:80
    APISvc->>APIPod: Forward to pod:8080
    APIPod-->>APISvc: JSON response
    APISvc-->>APIRoute: Response
    APIRoute-->>Gateway: Response
    Gateway-->>WebPod: Response
```

### Dlaczego przez Gateway?
Web używa `http://synchatapi.internal`, które jest hostname'em zdefiniowanym w `api-httproute.yaml`. Ten routing działa tylko przez Gateway API, nie przez natywny DNS Kubernetes.

**Alternatywa:** Gdyby web używał `http://api-service:80`, łączyłby się bezpośrednio przez Kubernetes Service DNS, omijając Gateway.

## Kolejność aplikowania plików

1. **Infrastructure** (Gateway):
   ```bash
   kubectl apply -f app-gatewayclass.yaml
   kubectl apply -f app-gateway.yaml
   ```

2. **ConfigMaps** (konfiguracja):
   ```bash
   kubectl apply -f web-configmap.yaml
   kubectl apply -f api-configmap.yaml
   kubectl apply -f crawler-configmap.yaml
   ```

3. **Deployments** (aplikacje):
   ```bash
   kubectl apply -f api-deployment.yaml
   kubectl apply -f web-deployment.yaml
   kubectl apply -f crawler-deployment.yaml
   ```

4. **Services** (networking):
   ```bash
   kubectl apply -f api-service.yaml
   kubectl apply -f web-service.yaml
   kubectl apply -f crawler-service.yaml
   ```

5. **HTTPRoutes** (routing):
   ```bash
   kubectl apply -f api-httproute.yaml
   kubectl apply -f web-httproute.yaml
   ```

## Kluczowe powiązania

| Komponent | Wymaga | Używany przez |
|-----------|--------|---------------|
| ConfigMap | - | Deployment (env vars) |
| Deployment | ConfigMap | Service (selector), HTTPRoute (pośrednio) |
| Service | Deployment | HTTPRoute (backend) |
| HTTPRoute | Service, Gateway | Zewnętrzny/wewnętrzny routing |
| Gateway | GatewayClass | HTTPRoute |
| GatewayClass | - | Gateway |
