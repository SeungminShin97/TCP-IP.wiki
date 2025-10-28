## ADR이란?
ADR은 Architectural Decision Records의 약자로 **아키텍쳐와 관련된 결정을 내렸을 때 그 과정을 기록해 두는 문서**를 말합니다.

## Structure(구조)

### No 
해당 ADR 문서의 번호입니다.

### Title
해당 ADR 문서의 제목입니다.

### Context
이 결정을 내리게 된 배경을 기술합니다. 
프로젝트 내에서 해결해야 할 문제, 제약 조건, 고려된 대안 등을 구체적으로 설명합니다.  
(예: REST API 설계 시 DTO 구조 중복 문제 발생, 혹은 DB 트랜잭션 관리 정책 결정 필요 등)

### Decision
내린 결정 자체를 명확하게 한 문장으로 기술합니다.  
(예: 서비스 간 통신은 REST 대신 gRPC를 사용합니다.)

### Consequences
이 결정으로 인한 결과를 기술합니다.  
- 긍정적 영향 (장점)
- 부정적 영향 (단점)
- 추후 유지보수 시 주의할 점

### Alternatives Considered
고려했지만 채택하지 않은 다른 옵션들을 나열하고,  
각 옵션을 배제한 이유를 간단히 서술합니다.

### References
관련 문서, 링크, RFC, GitHub Discussion 등을 첨부합니다.

## ADR
|No|제목|작성 날짜|
|-|-|-|
|[Template](_Template_ADR)|템플릿|2025.10.28|
|[[ADR_001]]|JDK 21 선택 이유|2025.10.28|
|[[ADR_002]]|패킷 데이터 표현에 byte[] 사용|2025.10.28|
|[[ADR_003]]|chunk 제네릭 제거|2025.10.28|




