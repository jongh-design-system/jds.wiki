- 직접적으로 실행되는 CI/CD 과정은 `.github/workflows` 폴더에 명시되어 있습니다
- 각 workflow에서는 composite actions를 활용합니다. 이는 .github/actions 폴더에 명시되어 있습니다

## CI (Continuous Integration)
CI 파이프라인은 코드 변경 사항을 자동으로 통합하고 테스트하여 코드의 안정성을 유지하는 것을 목표로 합니다. 주요 과정은 다음과 같습니다.

1. 소스 코드 가져오기 (Checkout)
- 저장소의 최신 코드를 가져옵니다
2. 개발 환경 설정 (Setup)
- Composite Action(actions/setup)을 실행하여 PNPM 환경을 설정합니다.
- 해당 composite actions에서는 PNPM 캐시를 활용하는 과정이 포함되어 있습니다
3. Playwright 설정 (Playwright Setup)
- Vitest 브라우저 모드 사용에 필요한 Playwright를 설치하고 관련 바이너리를 다운로드합니다 (npx playwright install).
- 바이너리 설치 시 소요되는 시간(약 1분)을 단축하기 위해 캐시를 활용합니다

4. 통합 작업 실행 (pnpm run ci)

- turbo run lint check-type test 명령을 실행하여 다음 작업들을 수행합니다:
lint: 코드 스타일 및 문법 오류 검사
check-type: 타입스크립트 타입 검사
test: 유닛 테스트 및 통합 테스트 실행

5. 아티팩트 업로드 (Artifact Upload)
- 이후 병렬로 실행될 배포 과정에서 현재 빌드된 결과물을 전달하기 위해 artifact를 활용합니다
- 현재 artifact name은 ui-artifact/docs-artifact로 `${타겟 패키지}-artifact` 네이밍을 사용하고 있습니다

## CD (Continuous Deployment/Delivery)
CD 파이프라인은 CI를 통과한 코드 변경 사항을 실제 운영 환경 또는 스테이징 환경에 자동으로 배포하는 것을 목표로 합니다. 현재 docs와 ui 패키지를 빌드하여 각 대상 플랫폼에 배포합니다.

jobs: 
- build
- deploy-ui
- deploy-docs

- build
 1. 소스 코드 가져오기 및 개발 환경 설정 (Checkout & Setup)
 - CI 파이프라인의 1, 2번 단계와 동일하게 actions/setup을 활용합니다
 2. 전체 패키지 빌드 (PNPM Turbo Build)
 - pnpm turbo build 명령을 사용하여 프로젝트 내 모든 패키지를 빌드합니다.
 결정 이유:
 필터(turbo --filter)를 사용하여 배포 대상 패키지(docs, ui)만 빌드할 경우, 공통 의존성을 가진 다른 패키지들도 함께 빌드될 수 있으며, 이로 인해 동일 패키지가 중복 빌드될 가능성이 있습니다.
 모든 패키지를 한 번에 빌드하면 CD 파이프라인의 복잡도를 줄이고, PNPM의 원격 캐시(Remote Cache)를 활용하면 빌드 시간 손실을 최소화할 수 있습니다
 
2. UI 패키지 배포 (Deploy UI) / Docs 패키지 배포 (Deploy Docs)
- deploy-ui와 deploy-docs 작업은 병렬로 실행됩니다. `needs:build` 옵션을 통해 build 단계 이후에 실행됩니다
- 빌드된 결과물(artifact)를 다운로드 받아 플랫폼에 배포합니다
각 작업은 다음 단계를 포함합니다:
 1. 소스 코드 가져오기 및 PNPM 설정 (Checkout & PNPM Setup):
- jobs에서 각 작업은 완전히 독립된 환경에서 진행되기 때문에, build 과정에서 진행했더라도 setup과정을 각자 다시한번 진행해야 합니다
- 캐싱을 활용하고 있어 약 10초 이내로 빠르게 완료됩니다
 2. 아티팩트 다운로드 (Artifact Download):
- 등록된 name을 통해 artifact를 다운르도 합니다
 3. 대상 플랫폼 배포 실행:
UI 패키지: actions/chromatic이 실행되며, Chromatic의 `chromaui/action@latest` GitHub Action을 사용합니다
Docs 패키지: actions/aws가 실행되며 AWS S3 (Simple Storage Service)에 정적 파일을 업로드하고, AWS CloudFront를 통해 콘텐츠를 배포합니다

 4. Playwright 캐시 등록 (Playwright Cache Registration)
- 다음 CI/CD 실행 시 Playwright 관련 설정 시간을 단축하기 위해 현재 사용된 Playwright 바이너리 및 관련 파일을 캐시에 등록합니다
- 별다른 버전 업데이트가 없다면, 바로 종료됩니다






3-2번의 결정이유를 내 예시를듣고 더 올바른표현으로 수정해줘

지금 ui에서 a라는 패키지를 의존성으로 갖고있고 docs도 a패키지를 가지고있다면 - 둘이 따로 빌드할 경우 의존성으로 가진 a를 먼저 빌드하게 될테니(turborepo에서) 그러면 a는 두번 빌드된다면 이것또한 시간손해인거잖아




생각하는 과정 표시
네, 사용자의 예시를 반영하여 CD 파이프라인의 2번 단계 "전체 패키지 빌드"에 대한 결정 이유를 다음과 같이 수정했습니다. 공통 의존성 중복 빌드 문제와 전체 빌드의 효율성을 더 명확하게 설명합니다.

CD (Continuous Deployment/Delivery)
CD 파이프라인은 CI를 통과한 코드 변경 사항을 실제 운영 환경 또는 스테이징 환경에 자동으로 배포하는 것을 목표로 합니다. 현재 docs와 ui 패키지를 빌드하여 각 대상 플랫폼에 배포합니다.

주요 과정:

소스 코드 가져오기 및 개발 환경 설정 (Checkout & Setup)

CI 파이프라인의 1, 2번 단계와 동일하게 최신 코드를 가져오고 PNPM 환경 설정 및 의존성을 설치합니다. 캐시를 활용합니다.
전체 패키지 빌드 (PNPM Turbo Build)

pnpm turbo build 명령을 사용하여 프로젝트 내 모든 패키지를 빌드합니다
결정 이유:
- 만약 배포 대상인 ui 패키지와 docs 패키지가 모두 공통 패키지 a에 의존하고 있다고 가정해 보겠습니다. 이 경우, turbo --filter 옵션을 사용하여 ui와 docs를 각각 따로 빌드하게 되면, Turborepo의 빌드 특성상 각 빌드 프로세스에서 공통 의존성인 a 패키지가 먼저 빌드됩니다. 결과적으로 a 패키지가 두 번 빌드되어 불필요한 시간 손실이 발생할 수 있습니다.
- 따라서 모든 패키지를 한 번에 빌드하는 방식을 채택했습니다. 이렇게 하면 Turborepo가 전체 의존성 관계를 파악하여 각 패키지를 효율적으로 한 번만 빌드합니다. 이는 CD 파이프라인의 복잡성을 줄이는 동시에, 원격 캐시(Remote Cache) 활용을 최적화하여 전체 빌드 시간을 단축하거나 최소한 손해를 보지 않도록 하는 더 나은 접근 방식이라고 판단했습니다.
빌드 아티팩트 업로드 (Artifact Upload)

2단계에서 빌드된 결과물(아티팩트)을 후속 배포 단계에서 사용할 수 있도록 업로드합니다.
UI 패키지 배포 (Deploy UI) / Docs 패키지 배포 (Deploy Docs)

deploy-ui와 deploy-docs 작업은 병렬로 실행되어 배포 시간을 단축합니다. 각 작업은 다음 단계를 포함합니다:
소스 코드 가져오기 및 PNPM 설정 (Checkout & PNPM Setup):
필수적인 단계이며, 캐싱을 활용하여 약 10초 이내로 빠르게 완료됩니다.
아티팩트 다운로드 (Artifact Download):
3단계에서 업로드된 빌드 결과물 중 해당 패키지(UI 또는 Docs)의 아티팩트를 다운로드합니다.
대상 플랫폼 배포 실행:
- UI 패키지: Chromatic의 chromaui/action@latest GitHub Action을 사용하여 UI 컴포넌트를 시각적으로 테스트하고 배포합니다.
- Docs 패키지: AWS S3 (Simple Storage Service)에 정적 파일을 업로드하고, AWS CloudFront를 통해 콘텐츠를 배포합니다.
-Playwright 캐시 등록 (Playwright Cache Registration)

다음 CI/CD 실행 시 Playwright 관련 설정 시간을 단축하기 위해 현재 사용된 Playwright 바이너리 및 관련 파일을 캐시에 등록합니다.
