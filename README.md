# Reto Técnico DevSecOps - Mibanco 2026

Repositorio para el reto técnico de liderazgo DevSecOps sobre Azure (`AKS` y `ACR`) y GitHub Actions con autenticación federada OIDC y controles automatizados de seguridad[cite: 14, 32].

## Arquitectura y Decisiones de Diseño (Trade-offs)

1. **Infraestructura como Código (Terraform):** Aprovisiona el Resource Group (`rg-mbco-reto-uks`), el clúster `aks-mbco-reto` y el Azure Container Registry (`acrmbcoreto`) de forma declarativa[cite: 14, 27, 29]. Para el reto se utiliza SKU `Basic` en ACR y un pool estándar en AKS; en un entorno bancario productivo se añadiría backend remoto de estado, red privada/VNet segmentada y políticas de red más estrictas[cite: 14, 27].
2. **Autenticación OIDC:** Se utiliza `azure/login@v2` con `id-token: write` en lugar de contraseñas o secretos estáticos de larga duración[cite: 14, 21].
3. **Contenedor Java 21 Multi-Stage:** Compila con Maven (`3.9.6`) y JDK 21 Temurin, y ejecuta sobre `eclipse-temurin:21-jre-alpine` con usuario no privilegiado (`appuser`) y `securityContext` en Kubernetes[cite: 14, 17].
4. **Resiliencia y Autoscaling:** Incluye `livenessProbe` y `readinessProbe` sobre `/actuator/health/*`, `requests`/`limits` de CPU y memoria, `Ingress` con `ingress-nginx` y `HorizontalPodAutoscaler` de `1` a `3` réplicas basado en CPU (`70%`)[cite: 14, 22, 23, 24].
5. **Security Gates:** Ejecuta Gitleaks (secretos), Checkov (Terraform y manifiestos Kubernetes), CodeQL (SAST), Maven (SCA) y Trivy (vulnerabilidades `CRITICAL` y `HIGH` con subida SARIF)[cite: 14, 19].

## Estructura del Repositorio

- `infra/`: `main.tf`, `variables.tf` y `outputs.tf` para aprovisionar RG, AKS y ACR[cite: 14, 27, 28, 29].
- `deploy/`: `namespace.yaml`, `deployment.yaml`, `service.yaml`, `ingress.yaml` y `hpa.yaml`[cite: 14, 22, 23, 24, 25, 26].
- `.github/workflows/`: `infra.yml`, `build-scan-push.yml` y `deploy-validate.yml`[cite: 14, 19, 20, 21].
- `src/`: Código fuente Java 21 (`com.mibanco.challenge.HelloController`) y configuración de aplicación[cite: 14, 30].
- `.checkov.yaml`, `Dockerfile`, `pom.xml`, `.gitignore` y `.dockerignore`[cite: 14, 15, 16, 17, 31].

## Cómo Ejecutar los Workflows

1. Configura las credenciales federadas OIDC en Azure (`AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`), la variable `ACR_LOGIN_SERVER` y el GitHub Environment `production` con *required reviewers*[cite: 14, 19, 20, 21].
2. Ejecuta `infra.yml` para validar/planificar Terraform, aprobar y aplicar la infraestructura, verificar `kubectl get nodes`, crear `mbco-reto-ns` e instalar `ingress-nginx`[cite: 14, 21, 32].
3. Ejecuta `build-scan-push.yml` para correr los controles de seguridad, compilar el `.jar`, escanear la imagen con Trivy y publicarla en ACR etiquetada con `${{ github.sha }}` y `latest`[cite: 14, 19, 32].
4. Al completarse correctamente `build-scan-push.yml`, `deploy-validate.yml` despliega en `mbco-reto-ns` con la imagen del SHA del commit, espera el rollout y valida con `curl` que responda `"Hola Mibanco Challenge"`[cite: 14, 20, 32].