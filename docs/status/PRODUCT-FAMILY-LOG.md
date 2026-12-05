# 제품 가족 작업 기록 (ADR-079)

> **현행 문서** · 시작 2026-12-05. [ADR-079](../architecture/adr/ADR-079-product-family.md)의 단계(P0–P6)마다 바뀐 것, 테스트 결과, 남은 문제, 측정값, 다음 일을 적는다. 결정은 ADR에, 진행은 여기에 쓴다. 끝난 일은 [WORKBOARD](WORKBOARD.md)에도 한 줄 적는다.

이번 승인(2026-12-05)에 들지 않는 것: ERP·MES·CRM의 물리 DB 분리, `main`에 들어간 마이그레이션 수정, 재고 원장 변경, 운영 배포, 기존 계산 엔진 삭제.

## P0. 결정과 문서 정리

**바뀐 것**

- ADR-079를 썼다. ADR-049 결정 3과 ADR-050 결정 3의 상태 줄에 "목표 상태로서 ADR-079가 대신한다"를 적었다.
- 조직 이름을 `Dev-Forge-Regime`으로 바꿨다: `modules.yml`, `AGENTS.md`, 편집기 스킬, 분리 후보, 월간 계획·settingTool 지도, 편집기 사본 테스트의 설명 문구. npm 스코프 `@dev-forge-group`은 식별자라 두었다(P3).
- `modules.yml`: `workflow`·`flowrun`의 후보 저장소(flowmat-mes)를 지웠다(FlowMat에 남는다). `partner`·`sales`·`billing`의 후보를 flowmat-crm에서 flowmat-erp로 바꿨다(ADR-050의 ERP 에디션과 같게). 저장소 역할 문구를 ADR-079에 맞췄다.
- 로드맵 §1 저장소 표, §8 "이번 달에 하지 않는 일", §12 P2의 5·6번을 고쳤다. 전사 계획과 분리 후보 문서 머리에 ADR-079를 가리키는 줄을 더했다.

**테스트**

- 로컬: `ModuleCatalogTest` 5건 통과(처음엔 YAML 값 안의 `: ` 때문에 5건 모두 실패, 고친 뒤 통과). 프런트 `flowmatEditorCopy.test.ts`·`moduleCatalog.test.ts` 통과. `git diff --check` 깨끗.
- `ModuleCatalogDataTest`는 Docker가 없어 로컬에서 못 돌렸다. `modules.yml`이 테스트 선택 키(`testImpact.key`)에 들어 있어 PR CI에서 백엔드 테스트가 모두 다시 돈다.

**남은 문제**

- D-ROUTING: `production`이 `workflow`·`flowrun`에 의존하고 외래 키 2개(`production_run → workflow_revision`, `flow_run → production_run`)가 있다. "FlowMat은 업무 제품의 상위가 아니다"와 어긋난다. P5에서 정한다.

## P2. compute 라이브러리 추출

**설계**

- 옮기는 것: `compute/Cargo.toml`·`Cargo.lock`(워크스페이스), `compute/condition-expression`, `compute/flow-kernel`. Git 이력과 함께(`git subtree split`, 경로만 바꾸고 커밋 내용은 그대로).
- 남기는 것:
  - 고정 입력(`*/fixtures`)의 원본. Java 테스트가 쓰는 계약이고(`ConditionExpressionFixtureTest`, `FlowKernel*FixtureTest`), 프런트 테스트도 읽는다. 경로를 바꾸지 않아 Java·프런트 테스트를 고치지 않는다.
  - `compute/sequence-optimizer`(Python). AI 단계에서 flowmat-ai로 옮긴다.
  - 편집기가 싣는 `flowmat_frontend/src/shared/wasm/flowmat_flow_kernel.wasm`.
- flowmat-compute 쪽: 고정 입력의 사본을 FlowMat 커밋과 함께 적어 두고 자기 CI에서 `cargo test`·WASM 대조를 돌린다. 판은 태그(`v0.1.0` …)로 낸다.
- FlowMat 쪽: 쓰는 compute 판을 한 파일에 고정한다. `compute.yml`은 그 판을 받아 FlowMat의 고정 입력을 덮어 돌리고, 커밋된 WASM이 그 판의 재현 빌드와 바이트가 같은지 본다. Java가 고정 입력을 바꾸면 이 검사가 실패하므로 지금과 같은 보장이 남는다.
- 알고리즘은 바꾸지 않는다. 옮기는 PR에는 소스 변경이 없다.

**진행**: 아래 "P2 진행"에 단계마다 적는다.

## P3. 편집기 패키지 스코프와 소비 구조 (계획)

**사실**

- 패키지는 `@dev-forge-group/flowmat-editor@0.1.0`, GitHub Packages(npm)에 있다. 편집기 저장소의 `package.json`은 아직 옛 조직 URL을 적고 있다.
- GitHub Packages의 npm 패키지는 스코프가 소유 계정 이름과 같아야 한다. 조직 이름이 바뀌었으므로 다음 릴리스는 `@dev-forge-regime/flowmat-editor`로 낸다.
- GitHub Packages의 npm 레지스트리는 공개 패키지도 인증해야 받을 수 있다. FlowMat은 공개 저장소라, 패키지로 바꾸면 토큰 없는 사람은 `npm ci`를 못 한다. 2026-11부터 막혀 있던 `read:packages` 토큰 문제가 이것이다.

**선택지**

| 안 | 내용 | 장점 | 단점 |
|---|---|---|---|
| A. GitHub Packages, 새 스코프 | `@dev-forge-regime/flowmat-editor@0.1.1`(내용 그대로)을 낸다. FlowMat CI에 `packages: read`, 패키지 설정에서 FlowMat 저장소에 읽기 허용 | 지금 발행 흐름 그대로 | 개발자마다 토큰. 외부 기여자는 설치 불가 |
| B. npmjs.com 공개 | 편집기 저장소는 공개라 npmjs에 `@dev-forge-regime/flowmat-editor`로 공개 발행 | 토큰 없이 설치, CI 단순 | 공개 발행(외부에 내는 일)이라 사람 승인. npm 조직 이름 확보 |
| C. 저장소 태그를 Git 의존으로 | `github:Dev-Forge-Regime/flowmat-editor#v0.1.1` | 레지스트리 없음 | 설치 때 빌드가 필요하고 재현성이 약함 |

**권장: B.** 편집기는 이미 공개 소스이고, 공개 FlowMat이 토큰 없이 빌드되어야 한다. B가 승인되지 않으면 A로 하고 개발자 토큰 안내를 `docs/local-development.md`에 쓴다.

**순서(어느 안이든)**

1. 편집기 저장소: `package.json`의 `name`·`repository`를 새 조직으로, 소스는 그대로 0.1.1 발행. 이 단계에 기능 변경을 섞지 않는다.
2. FlowMat: `.npmrc`(A만), `package.json` 의존 추가, `src/lib/flowmat-editor`를 지우고 import를 패키지로. `flowmatEditorCopy.test.ts`는 사본이 없어지므로 "설치된 판이 고정한 판과 같은지" 보는 테스트로 바꾼다.
3. 프런트 검사 전부, 모의 E2E, 편집기가 지나는 실 API 여정.
4. 옛 스코프 0.1.0은 지우지 않는다(이전 커밋의 재현 빌드를 위해). 더 받을 수 없게 되면 이 문서에 적는다.

**필요한 사람 결정**: 안 A·B 중 무엇, B면 npm 조직 이름과 발행 토큰.
