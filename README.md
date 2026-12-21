# jac-platform-k8s

Kubernetes manifests for running the whole **JAC Platform** (auth, user, order, payment and gateway services plus PostgreSQL, Redis, MongoDB and Kafka) in a local Minikube cluster.

## Layout

| File | Resources |
| --- | --- |
| `00-namespace.yaml` | Namespace `jac-platform` |
| `02-configmap.yaml` | Shared environment (`platform-config`): `SPRING_PROFILES_ACTIVE=docker`, `JWK_SET_URI`, service URLs, Kafka topic |
| `10-infrastructure.yaml` | PostgreSQL (`user-db`, `auth-db`, `order-db`), Redis, MongoDB (`payment-mongo`), Kafka (KRaft) |
| `20-auth-service.yaml` | `auth-service` Deployment + Service (8082) |
| `21-user-service.yaml` | `user-service` Deployment + Service (8081) |
| `22-order-service.yaml` | `order-service` Deployment + Service (8083) |
| `23-payment-service.yaml` | `payment-service` Deployment + Service (8084) |
| `24-api-gateway.yaml` | `api-gateway` Deployment + Service (8080) |
| `30-ingress.yaml` | Ingress `jac-platform.local` → `api-gateway:8080` |
| `secrets.example.yaml` | Template for the `platform-secrets` Secret (not applied by Kustomize) |
| `kustomization.yaml` | Kustomize entry point: renders every resource and lets you override image tags |

## Prerequisites

- Docker Desktop (or another Docker daemon)
- `kubectl`
- `minikube`

## 1. Start the cluster and enable Ingress

```bash
minikube start --cpus=4 --memory=6144
minikube addons enable ingress
```

## 2. Build application images inside Minikube

The Deployments run `jac-platform/<service>:latest` with `imagePullPolicy: IfNotPresent`. The images are not published to a registry, so build them into Minikube's Docker daemon (the service repositories are expected to be sibling directories of this repository):

```bash
minikube image build -t jac-platform/auth-service:latest    ../auth-service
minikube image build -t jac-platform/user-service:latest    ../user-service
minikube image build -t jac-platform/order-service:latest   ../order-service
minikube image build -t jac-platform/payment-service:latest ../payment-service
minikube image build -t jac-platform/api-gateway:latest     ../api-gateway
```

Alternative: `eval $(minikube docker-env)` and then `docker build -t jac-platform/<service>:latest ../<service>`.

## 3. Create the Secret

Secrets are never committed. Create `platform-secrets` from the example values (change the passwords):

```bash
kubectl apply -f 00-namespace.yaml

kubectl -n jac-platform create secret generic platform-secrets \
  --from-literal=DB_USERNAME=postgres \
  --from-literal=DB_PASSWORD=postgres \
  --from-literal=ADMIN_LOGIN=admin \
  --from-literal=ADMIN_PASSWORD=adminPassword \
  --from-literal=JWT_PRIVATE_KEY="" \
  --from-literal=JWT_PUBLIC_KEY="" \
  --from-literal=JWT_KEY_ID="" \
  --dry-run=client -o yaml | kubectl apply -f -
```

By default `JWT_PRIVATE_KEY`/`JWT_PUBLIC_KEY` are empty and `auth-service` generates an ephemeral RSA key pair on startup. That works for a single pod, but all access tokens are invalidated on every `auth-service` restart.

For a persistent RS256 key pair, generate PEM keys and pass them as files:

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out private.pem
openssl rsa -in private.pem -pubout -out public.pem

kubectl -n jac-platform create secret generic platform-secrets \
  --from-literal=DB_USERNAME=postgres \
  --from-literal=DB_PASSWORD=postgres \
  --from-literal=ADMIN_LOGIN=admin \
  --from-literal=ADMIN_PASSWORD=adminPassword \
  --from-file=JWT_PRIVATE_KEY=private.pem \
  --from-file=JWT_PUBLIC_KEY=public.pem \
  --from-literal=JWT_KEY_ID=main \
  --dry-run=client -o yaml | kubectl apply -f -
```

`*.pem` is ignored by git.

## 4. Deploy

```bash
kubectl apply -k .
kubectl -n jac-platform get pods -w
```

Wait until every pod is `Running` and `1/1 Ready` (infrastructure first, then applications).

To preview the rendered manifests without applying them:

```bash
kubectl kustomize .
```

## 5. Access the gateway through Ingress

Map the Ingress host to the Minikube IP:

```bash
minikube ip
# <minikube-ip> jac-platform.local
```

Add that line to `C:\Windows\System32\drivers\etc\hosts` on Windows or `/etc/hosts` on Linux/macOS. On Linux the Minikube ingress addon may need `minikube tunnel` in a separate terminal so the ingress controller receives an external IP.

Then use the gateway exactly as with Docker Compose:

```bash
# JWKS endpoint exposed by auth-service
curl http://jac-platform.local/.well-known/jwks.json

# Log in as the bootstrap administrator
curl http://jac-platform.local/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"login":"admin","password":"adminPassword"}'

# Register a user through the gateway
curl -X POST http://jac-platform.local/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"ivan@example.com","password":"password123","firstName":"Ivan","lastName":"Petrov"}'
```

Tokens are validated by every service through the cluster-internal JWKS URI `http://auth-service:8082/.well-known/jwks.json` from `platform-config`. To inspect it from outside the cluster:

```bash
kubectl -n jac-platform port-forward svc/auth-service 8082:8082
curl http://localhost:8082/.well-known/jwks.json
```

## Useful commands

```bash
kubectl -n jac-platform get all
kubectl -n jac-platform get ingress
kubectl -n jac-platform logs deployment/api-gateway -f
kubectl -n jac-platform logs deployment/payment-service -f
kubectl -n jac-platform port-forward svc/api-gateway 8080:8080
kubectl delete -k .
```

## Overriding image tags

`kustomization.yaml` lists every application image, so a tag can be changed without editing the Deployments:

```bash
kustomize edit set image jac-platform/payment-service=ghcr.io/<owner>/payment-service:<sha>
kubectl apply -k .
```

This is the hook for a registry-based or GitOps workflow: CI builds and pushes an image tagged with the commit SHA, then a commit updates the tag in `kustomization.yaml` (directly, or via ArgoCD/Flux image automation). Avoid mutable `:latest` in shared clusters because it is unclear which build is running.

## Validation

Every push and pull request runs `.github/workflows/validate.yml`:

1. `kubectl kustomize .` renders the kustomization (catches structural and patch errors).
2. `kubeconform -strict -summary` validates the rendered resources against Kubernetes 1.31 schemas.

Run the same checks locally if `kubeconform` is installed:

```bash
kubectl kustomize . | kubeconform -strict -summary -kubernetes-version 1.31.0
```

## Notes

- All stateful dependencies use `ReadWriteOnce` PVCs backed by Minikube's default `standard` StorageClass.
- Actuator HTTP probes are used for readiness/liveness. `auth-service` and `payment-service` expose `/actuator/health/readiness` and `/actuator/health/liveness`; the other services use `/actuator/health`.
- `api-gateway` is the only service exposed through Ingress.
- Never commit real secrets. Keep `platform-secrets` out of git — create it with `kubectl` or use Sealed Secrets / External Secrets in a real cluster.
