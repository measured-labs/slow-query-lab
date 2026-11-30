# 요구사항 명세서 - slow-query-lab 첫 설계 문서

1. 목표, 대상: 새 저장소 storage-labs/slow-query-lab 의 README.md(질문, 처음 가설, 베이스라인, 견줄 방식, 잴 것, 진행 순서)를 쓴다. 코드와 측정은 이번 범위가 아니다.
2. 경계, 불변식: 측정하지 않은 것을 결과처럼 적지 않는다. 가설은 가설로, 저장소 밖 개념은 [일반 지식 - 확인 필요]로 표시한다. 합격 기준은 측정 전에 ADR에서 정한다고 적고 여기서 수치를 지어내지 않는다. 금지문자 0(ASCII 문장부호).
3. 기준소스: lab/README.md(진행 방식, 실험 환경), storage-labs의 index-lab과 index-structure-lab README(겹치지 않게), 2026-11-30 사용자 진술.
4. 금지영역: 다른 저장소의 파일, lab/README.md. 회사 이름과 면접관에 관한 내용을 공개 문서에 적지 않는다.
5. 검증 방법: 금지문자 grep, 이웃 실험과 범위가 겹치지 않는지 두 README와 대조.
6. stakes: 낮음(새 문서, 실행물 없음).

자율성: auto
load-bearing 가정: PostgreSQL 16의 통계 뷰(pg_stat_statements, pg_stat_user_indexes, pg_stat_activity)로 이 실험의 질문을 잴 수 있다(첫 구현 때 실제로 켜서 확인한다).
기본으로 정한 것: 저장소 이름 slow-query-lab(느린 조회를 찾는 일과 인덱스를 고르고 지우는 일을 한 저장소에서 질문별로 다룬다). DB는 PostgreSQL 16. 첫 커밋은 main에 README와 작업 기록만. GitHub 저장소 생성과 push는 사용자 확인 뒤.
