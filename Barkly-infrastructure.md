Welcome to the barkly wiki!
# Barkly Kubernetes

Ten dokument opisuje podstawową konfigurację Kubernetes dla aplikacji Barkly oraz odpowiedzialność poszczególnych zasobów.

## Architektura

Aplikacja składa się z trzech głównych komponentów:

```text
Browser
   |
   v
Traefik / Ingress
   |
   +--------------------+
   |                    |
   v                    v
barkly-web Service   barkly-api Service
   |                    |
   v                    v
Web Pod             API Pods (2–5)
                        |
                        v
                 barkly-postgres Service
                        |
                        v
                 barkly-postgres-0
                        |
                        v
                       PVC
```

Wszystkie zasoby aplikacji znajdują się w namespace:

```text
barkly
```

---

# Namespace

Plik:

```text
namespace.yml
```

Namespace tworzy logiczną przestrzeń dla zasobów Barkly.

Dzięki temu zamiast mieszać wszystkie zasoby klastra:

```text
postgres
api
web
inne-aplikacje
```

możemy pracować tylko na zasobach Barkly:

```bash
kubectl get pods -n barkly
```

---

# Frontend

Frontend Angular działa w kontenerze nginx.

## Deployment

`barkly-web` Deployment odpowiada za utrzymanie wymaganej liczby Podów frontendu.

Aktualnie:

```text
1 Pod
```

Deployment zawiera szablon Poda:

```text
Deployment
    |
    v
Pod
    |
    v
nginx + Angular
```

Jeżeli Pod zostanie usunięty lub ulegnie awarii, Deployment utworzy nowy.

## Service

Service:

```text
barkly-web
```

udostępnia stabilny adres przed Podem frontendu.

Ingress nie komunikuje się bezpośrednio z Podem.

Komunikacja wygląda tak:

```text
Ingress
   |
   v
barkly-web Service
   |
   v
Web Pod
```

Dzięki temu Pod może zostać usunięty, otrzymać inne IP itd., a Ingress nadal korzysta z tego samego Service.

---

# Backend API

Backend Spring Boot działa jako Deployment:

```text
barkly-api
```

## Deployment

Deployment utrzymuje Pody API.

Nie zarządzamy Podami ręcznie.

Deklarujemy jedynie oczekiwany stan:

```text
chcę N działających Podów API
```

Deployment wraz z ReplicaSetem pilnuje, aby taki stan był utrzymany.

Jeżeli Pod zostanie usunięty:

```bash
kubectl delete pod <api-pod> -n barkly
```

Kubernetes zauważy brakującą replikę i utworzy nową.

## Service

Service:

```text
barkly-api
```

jest stabilnym punktem dostępu do backendu.

Przykład:

```text
barkly-api:8080
```

Service wyszukuje Pody po label:

```text
app=barkly-api
```

Nie interesują go:

* nazwy Podów,
* ich IP,
* node, na którym działają.

Jeżeli mamy kilka Podów:

```text
barkly-api Service
      |
      +---- API Pod 1
      |
      +---- API Pod 2
      |
      +---- API Pod 3
```

Service rozdziela ruch pomiędzy dostępne repliki.

---

# PostgreSQL

PostgreSQL różni się od API i frontendu, ponieważ przechowuje stan.

Dlatego używamy:

```text
StatefulSet
```

zamiast zwykłego Deploymentu.

## StatefulSet

StatefulSet:

```text
barkly-postgres
```

tworzy Pod o stabilnej nazwie:

```text
barkly-postgres-0
```

W przeciwieństwie do Deploymentu, gdzie nazwa wygląda np.:

```text
barkly-api-5b89897f9c-hv9bb
```

StatefulSet zapewnia stabilną tożsamość instancji.

Jeżeli usuniemy:

```bash
kubectl delete pod barkly-postgres-0 -n barkly
```

StatefulSet ponownie utworzy:

```text
barkly-postgres-0
```

## PersistentVolumeClaim

Postgres korzysta z:

```text
barkly-postgres-pvc
```

PVC odpowiada za trwałe przechowywanie danych.

```text
Postgres Pod
     |
     v
PVC
     |
     v
Persistent Volume
```

Pod można usunąć.

StatefulSet może go utworzyć ponownie.

Dane pozostają na wolumenie.

To właśnie dlatego dane nie powinny być przechowywane wyłącznie wewnątrz kontenera.

## Service bazy

Service:

```text
barkly-postgres
```

udostępnia bazę wewnątrz klastra.

API korzysta z adresu:

```text
jdbc:postgresql://barkly-postgres:5432/barkly
```

Nie używamy IP Poda.

Kubernetes DNS tłumaczy:

```text
barkly-postgres
```

na odpowiedni Service.

---

# ConfigMap

ConfigMap:

```text
barkly-api-config
```

przechowuje zwykłą konfigurację aplikacji.

Przykład:

```text
SPRING_DATASOURCE_URL
```

Deployment API pobiera ją przez:

```yaml
envFrom:
  - configMapRef:
      name: barkly-api-config
```

Dzięki temu konfiguracja środowiska nie musi znajdować się bezpośrednio w obrazie Dockera.

---

# Secret

Secret:

```text
barkly-api-secret
```

przechowuje dane, których nie chcemy umieszczać bezpośrednio w Deploymencie.

Obecnie:

```text
SPRING_DATASOURCE_USERNAME
SPRING_DATASOURCE_PASSWORD
```

API pobiera je przez:

```yaml
envFrom:
  - secretRef:
      name: barkly-api-secret
```

Warto pamiętać, że Kubernetes Secret nie jest automatycznie bezpiecznym sejfem na hasła — sposób przechowywania sekretów w produkcji wymaga dodatkowych decyzji.

---

# Ingress

Ruch HTTP do aplikacji obsługuje Traefik działający jako Ingress Controller.

Ingress Barkly posiada reguły:

```text
/
    -> barkly-web

/api
    -> barkly-api
```

Flow dla Angulara:

```text
Browser
   |
   | GET /
   v
Traefik
   |
   v
Ingress rule "/"
   |
   v
barkly-web Service
   |
   v
Web Pod
```

Flow dla backendu:

```text
Browser
   |
   | POST /api/auth/register
   v
Traefik
   |
   v
Ingress rule "/api"
   |
   v
barkly-api Service
   |
   v
jeden z API Podów
```

Frontend i API są dzięki temu dostępne pod jedną domeną.

Lokalnie używaliśmy:

```text
barkly.local
```

---

# Probes

Backend posiada trzy rodzaje probe.

## Startup Probe

Odpowiada na pytanie:

> Czy aplikacja już wystartowała?

Podczas startu Spring Boot może potrzebować czasu na:

* uruchomienie kontekstu,
* połączenie z bazą,
* migracje Flyway.

Dopóki `startupProbe` nie przejdzie, Kubernetes nie ocenia aplikacji za pomocą pozostałych probe.

---

## Readiness Probe

Odpowiada na pytanie:

> Czy ten Pod może obecnie przyjmować ruch?

Jeżeli readiness nie przechodzi:

```text
API Pod 1   READY
API Pod 2   NOT READY
API Pod 3   READY
```

Service przestaje wysyłać ruch do API Pod 2.

Pod nadal istnieje.

Może się naprawić i ponownie wrócić do ruchu.

---

## Liveness Probe

Odpowiada na pytanie:

> Czy proces nadal działa poprawnie?

Jeżeli liveness przez odpowiednio długi czas nie przechodzi, Kubernetes restartuje kontener.

W Barkly probes korzystają z Spring Boot Actuator:

```text
/actuator/health/liveness
/actuator/health/readiness
```

Endpointy te muszą być dostępne bez uwierzytelniania.

---

# Requests i Limits

Każdy kontener może deklarować wymagania dotyczące CPU i pamięci.

## Requests

Przykład:

```yaml
requests:
  cpu: 200m
  memory: 512Mi
```

Request mówi schedulerowi:

> Aby uruchomić ten Pod potrzebuję przynajmniej takich zasobów.

Scheduler wykorzystuje tę informację przy wyborze noda.

Jeżeli Pod wymaga:

```text
32 GiB RAM
```

a żaden node nie dysponuje odpowiednimi zasobami, Pod pozostanie:

```text
Pending
```

---

## Limits

Przykład:

```yaml
limits:
  cpu: "1"
  memory: 1Gi
```

Limit określa maksymalną ilość zasobów.

Przekroczenie CPU może powodować throttling.

Przekroczenie limitu RAM może zakończyć się:

```text
OOMKilled
```

---

# HPA – Horizontal Pod Autoscaler

API posiada HorizontalPodAutoscaler.

Zakres:

```text
minimum: 2 Pody
maximum: 5 Podów
```

HPA obserwuje użycie CPU.

Przykładowo cel:

```text
70%
```

Jeżeli obciążenie rośnie:

```text
2 Pody
   |
   v
3 Pody
   |
   v
4 Pody
   |
   v
5 Podów
```

Po spadku obciążenia HPA po pewnym czasie skaluje aplikację ponownie w dół:

```text
5
↓
4
↓
3
↓
2
```

Skalowanie w dół nie odbywa się natychmiast, aby zapobiegać ciągłemu tworzeniu i usuwaniu Podów przy chwilowych zmianach obciążenia.

Minimalne dwie repliki oznaczają również, że awaria pojedynczego Poda nie powinna powodować całkowitej niedostępności API.

---

# PodDisruptionBudget

API posiada:

```text
PodDisruptionBudget
```

z:

```text
minAvailable: 1
```

Oznacza to:

> podczas kontrolowanych operacji Kubernetes powinien pozostawić przynajmniej jedną dostępną replikę API.

PDB dotyczy głównie dobrowolnych zakłóceń, takich jak prace administracyjne czy drain noda.

Nie chroni przed każdą awarią sprzętu lub procesu.

---

# Co dzieje się podczas requestu?

Przykład:

```text
GET /api/trainings
```

Pełny flow:

```text
Browser
   |
   v
Traefik
   |
   v
Ingress
   |
   | path=/api
   v
barkly-api Service
   |
   v
jeden z READY API Pods
   |
   v
Spring Boot
   |
   v
barkly-postgres Service
   |
   v
barkly-postgres-0
   |
   v
PostgreSQL
   |
   v
PVC
```

Odpowiedź wraca tą samą drogą:

```text
PostgreSQL
   ↓
API
   ↓
Service
   ↓
Traefik
   ↓
Browser
```

---

# Co dzieje się, gdy API Pod padnie?

Załóżmy:

```text
API Pod 1
API Pod 2
```

Pod 1 przestaje działać.

Service może nadal wysyłać ruch do:

```text
API Pod 2
```

Deployment zauważa:

```text
desired replicas = 2
actual replicas = 1
```

i tworzy nowego Poda.

Po przejściu:

```text
startupProbe
readinessProbe
```

nowy Pod zostaje włączony do ruchu.

---

# Co dzieje się podczas wdrażania nowej wersji?

Deployment wykonuje rolling update.

Nie usuwa wszystkich Podów naraz.

W uproszczeniu:

```text
API v1
API v1

↓

API v1
API v1
API v2 starting

↓

API v2 READY

↓

API v1
API v2

↓

API v2
API v2
```

Readiness Probe powoduje, że Service zaczyna kierować ruch do nowego Poda dopiero wtedy, gdy aplikacja faktycznie jest gotowa.

---

# Najważniejszy model mentalny

Najlepiej zapamiętać Kubernetes w taki sposób:

```text
Deployment / StatefulSet
        |
        | tworzy i utrzymuje
        v
       Pods

Service
        |
        | znajduje Pody po labelach
        v
       Pods

Ingress
        |
        | kieruje ruch HTTP
        v
     Services
```

Dodatkowo:

```text
ConfigMap -> konfiguracja

Secret -> dane wrażliwe

PVC -> trwałe dane

Probes -> stan aplikacji

Resources -> CPU/RAM

HPA -> liczba Podów

PDB -> minimalna dostępność przy kontrolowanych operacjach
```

Najważniejsza idea Kubernetes nie polega na ręcznym zarządzaniu Podami.

Deklarujemy oczekiwany stan:

```text
Chcę minimum 2 działające API.
Chcę jednego Postgresa.
Chcę trwałego dysku.
Chcę routing /api do backendu.
```

Kubernetes stale próbuje utrzymać rzeczywisty stan klastra zgodny z tą deklaracją.
