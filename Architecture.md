이 페이지는 Retoday 차트 아키텍처에 대해 다룹니다.

## Overview

```mermaid
flowchart LR
    GitHub["Retoday Chart"]
    Application["Application Chart<br/> <div style="font-size:13px">API, MySQL, Redis, etc.</div>"]
    Global["Global Chart<br/> <div style="font-size:13px">Ingress Nginx Controller, Prometheus, Grafana, etc.</div>"]
    ArgoCD["ArgoCD Chart<br/> <div style="font-size:13px">ArgoCD, etc.</div>"]

    GitHub --> Application
    GitHub --> Global
    GitHub --> ArgoCD
```

Retoday 차트는 애플리케이션 워크로드(Application), 클러스터 공통 인프라(Global), GitOps 인프라(ArgoCD)로 하위 차트를 분리한 구조를 가집니다.

## Directory Structure

```text
retoday-chart
├── application
│   ├── Chart.yaml
│   ├── values-dev.yaml # 개발 환경 설정값
│   ├── values-prod.yaml # 프로덕션 환경 설정값
│   └── templates
│
├── global
│   ├── Chart.yaml
│   ├── values.yaml
│   ├── templates
│   └── resources # 정적 리소스
│
└── argo-cd
    ├── Chart.yaml
    ├── values.yaml
    ├── templates
    └── resources
```

ArgoCD는 디렉토리 경로를 기반으로 하위 차트들을 구별하고 독립적인 `Application`으로 배포합니다.

## Deployment Flow

```mermaid
sequenceDiagram
    participant Developer
    participant GitHub
    participant ArgoCD
    participant Helm
    participant Kubernetes

    Developer->>GitHub: Merge chart change
    ArgoCD->>GitHub: Detect revision
    ArgoCD->>Helm: Render chart
    Helm-->>ArgoCD: Manifests
    ArgoCD->>Kubernetes: Apply desired state
    Kubernetes-->>ArgoCD: Resource status
    ArgoCD-->>Developer: Sync / health status notification
```
