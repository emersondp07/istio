# Istio Service Mesh — conceitos e recursos usados neste lab

## O que é um service mesh

Uma camada de infraestrutura dedicada à comunicação serviço-a-serviço, que
tira do código da aplicação responsabilidades de rede: roteamento, retries,
timeouts, circuit breaking, balanceamento de carga, mTLS e observabilidade
(métricas, tracing, logs).

No Istio isso é feito com um proxy sidecar (**Envoy**) injetado em cada pod.
Todo tráfego de entrada e saída do pod passa pelo Envoy, não direto pelo
container da aplicação — por isso dá pra aplicar essas políticas sem tocar
no código.

- **Control plane (`istiod`)**: distribui configuração pros sidecars, faz
  gestão de certificados (mTLS) e service discovery.
- **Data plane (sidecars Envoy)**: aplicam de fato o roteamento/políticas em
  cada request.
- **Injeção automática**: habilitada neste lab via
  `kubectl label namespace default istio-injection=enabled` — todo pod criado
  no namespace `default` ganha o sidecar automaticamente.

## Recursos usados

### 1. VirtualService

Define **como** as requisições são roteadas dentro do mesh (roteamento HTTP,
L7). Aponta para um host (o nome do Service do Kubernetes) e descreve regras
de match e destino. Cada regra de destino pode apontar pra um **subset**
definido no `DestinationRule` correspondente.

Neste lab, [vs.yaml](vs.yaml) faz um *canary release* (90/10) entre duas
versões do `nginx-service`:

```yaml
http:
  - route:
      - destination:
          host: nginx-service
          subset: v1
        weight: 90
      - destination:
          host: nginx-service
          subset: v2
        weight: 10
```

### 2. DestinationRule

Define políticas aplicadas **depois** que o `VirtualService` já decidiu o
destino. Dois usos principais:

- **`subsets`**: agrupam os pods de um Service por label (aqui, `version: A`
  e `version: B`), pra que o `VirtualService` possa rotear pra cada grupo
  separadamente.
- **`trafficPolicy`**: configura balanceamento de carga, connection pooling,
  circuit breaking, TLS/mTLS, por Service inteiro ou por subset.

Neste lab, [dr.yaml](dr.yaml) usa `ROUND_ROBIN` como padrão e sobrescreve
pra `LEAST_CONN` só no subset `v1`:

```yaml
trafficPolicy:
  loadBalancer:
    simple: ROUND_ROBIN
subsets:
  - name: v1
    labels:
      version: A
    trafficPolicy:
      loadBalancer:
        simple: LEAST_CONN
  - name: v2
    labels:
      version: B
```

### 3. Consistent Hash (load balancing)

Um dos algoritmos possíveis em `trafficPolicy.loadBalancer`, além de
`ROUND_ROBIN`/`LEAST_CONN`/`RANDOM`. Em vez de distribuir requests de forma
rotativa, o Envoy calcula um hash de um atributo da requisição (header,
cookie ou IP de origem) e sempre manda o mesmo valor de hash pro **mesmo
pod** — útil pra *sticky sessions* sem precisar de um cookie de sessão
gerenciado pela aplicação.

Usado dentro de [fault-injection.yaml](fault-injection.yaml):

```yaml
trafficPolicy:
  loadBalancer:
    consistentHash:
      httpHeaderName: "x-user"
```

Todo request com o mesmo valor no header `x-user` cai sempre no mesmo pod
backend (enquanto esse pod continuar de pé — se ele morrer, o hash ring é
recalculado e a sessão migra pra outro).

### 4. Fault Injection

Injeta falhas artificiais no tráfego do mesh pra testar a resiliência do
cliente (retries, timeouts, circuit breakers, fallback) sem precisar
quebrar o serviço de verdade. Fica dentro do campo `fault` do `HTTPRoute` —
**irmão** de `route`, não aninhado dentro dele:

```yaml
http:
  - fault:
      abort:            # ou delay
        httpStatus: 500
        percentage:
          value: 50
    route:
      - destination:
          host: nginx-service
          subset: all
```

Dois tipos, que podem ser combinados:

- **`delay`** (`fixedDelay` + `percentage`): atrasa X% das requisições em Y
  segundos, sem alterar a resposta.
- **`abort`** (`httpStatus` + `percentage`): retorna um erro HTTP em X% das
  requisições, sem sequer chamar o backend.

`percentage.value` aceita `0` ou um valor entre `0.0001` e `100.0` — o
admission webhook do Istio rejeita a aplicação (`error when applying
patch`) se estiver fora desse intervalo.

**Diferença importante ao observar no Kiali:** `abort` gera um erro HTTP
real, então o Kiali marca a aresta como *Degraded*/*Failure* conforme a taxa
de erro. `delay` sozinho não é um erro — a métrica do servidor continua
100% de sucesso, mesmo que o *cliente* (ex: Fortio, timeout padrão de 3s)
desista antes da resposta atrasada chegar e registre isso como falha do
lado dele.

## Sobre os arquivos deste repo

- **`vs.yaml` + `dr.yaml`**: exercício de *weighted routing* (canary 90/10
  entre versões A/B).
- **`fault-injection.yaml`**: exercício separado — cria **seu próprio**
  `VirtualService`/`DestinationRule`, ambos chamados `nginx-vs`/`nginx-dr`
  (mesmo nome dos dois arquivos acima), combinando `abort` fault com
  `consistentHash`. Como o nome é igual, aplicar esse arquivo
  **sobrescreve** o `VirtualService`/`DestinationRule` do outro cenário —
  os dois não coexistem.

Pra alternar entre os dois cenários:

```bash
# cenário 1: weighted routing (canary)
kubectl apply -f dr.yaml -f vs.yaml

# cenário 2: fault injection + consistent hash
kubectl apply -f fault-injection.yaml
```

## Comandos úteis de debug

```bash
kubectl get virtualservice,destinationrule
istioctl analyze                          # valida a configuração aplicada
istioctl proxy-config routes <pod>        # rotas que o Envoy do pod conhece
```
