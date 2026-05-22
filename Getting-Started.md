이 페이지는 Retoday 차트를 배포하는 방법에 대해 다룹니다. 

## Command Line Interface

우선 기본적인 CLI 도구인 `kubectl`과 `helm`이 필요합니다.  
`kubectl`은 Kubernetes API Server를 통해 클러스터 리소스를 조회하거나 조작하는 데 사용하며, `helm`은 차트 의존성을 관리하고 차트를 렌더링하거나 수동 배포를 수행하는 데 사용합니다.

Homebrew를 통해 CLI 도구를 설치할 수 있습니다.

```
brew install kubectl helm
```

추가로 `kubectl`이 클러스터에 접근할 수 있도록 Kubeconfig가 필요합니다.  
현재 사용하는 클라우드 서비스인 Gabia에서는 아래 경로로 Kubeconfig을 다운로드 할 수 있습니다.

```text
콘솔 > 컨테이너 > 쿠버네티스 서비스 > 클러스터 선택 > 네트워크 > Kubeconfig 다운로드
```

## ArgoCD

ArgoCD 차트는 GitOps를 위한 ArgoCD 관련 리소스들을 가지고 있습니다.  
해당 차트는 ArgoCD가 관리하지 않기 때문에 사전에 수동으로 배포가 필요합니다.  
참고로 ArgoCD 차트엔 애플리케이션(개발 및 프로덕션 환경) 차트와 글로벌 차트에 대한 `Application` 리소스들이 미리 정의되어 있으므로, 다른 차트는 ArgoCD에 의해 자동으로 배포됩니다.

다음 커맨드를 통해 ArgoCD와 관련 리소스들을 배포할 수 있습니다.

```
helm install argo-cd ./argo-cd -n argo-cd --create-namespace --dependency-update 
```

`argo-cd` 차트엔 애플리케이션(개발 및 프로덕션 환경)과 글로벌 차트에 대한 `Application`들이 미리 정의되어 있으므로, 다른 차트는 ArgoCD에 의해 자동으로 배포됩니다.

## Custom Resource Definition

일부 의존성 차트에서는 CRD(Custom Resource Definition)를 가지고 있습니다.  
물론 [Helm 공식 문서](https://helm.sh/docs/v3/chart_best_practices/custom_resource_definitions)에 따르면, Helm은 차트 내의 `crds/`가 있는 경우, 해당 디렉토리 내의 `CustomResourceDefinition` 리소스들을 `templates/` 내 리소스들보다 먼저 설치합니다.  
그래서 일반적으로 의존성 차트들은 `crds/` 내에 필요한 CRD들을 가지고 있으나, 이러한 컨벤션을 지키지 않는 의존성 차트(`templates` 내에 CRD를 정의하는 등)는 사전에 수동으로 CRD릂 설치해야 합니다.

현재는 `cert-manager` 의존성만이 이러한 경우에 속하며, 다음 커맨드를 통해 해당 의존성에 CRD들을 설치할 수 있습니다.

```
kubectl apply -f <CRD URI>
```

다음은 CRD 수동 설치가 필요한 의존성 및 해당 의존성에 대한 CRD URI를 정리한 테이블입니다.

| Dependency | CRD URI    |
|--------------------|---------------|
| `cert-manager`      | `https://github.com/cert-manager/cert-manager/releases/download/<version>/cert-manager.crds.yaml` |


## Environment Variable

Retoday 차트에서는 환경 변수를 일반적으로 `Secret` 리소스로 관리합니다.
그래서 환경 변수 설정을 위해서 내부적으로 공유된 `Secret` 매니페스트를 수동으로 배포해야만 합니다.

다음 커맨드를 통해 `Secret` 매니페스트를 배포할 수 있습니다.

```
kubectl apply -f <secret-file>
```
