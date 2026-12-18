# 설계 요약 · 주간보고 정리 도구 (PRJ-0472)

- 한 줄: 한 주 동안 적은 작업 메모를 붙여 넣으면 '완료·진행·이슈·다음 주' 양식으로 정리해 바로 복사할 수 있게 해 주는 도구(AI 없이 규칙 기반)
- 사용자: 직장인·파견 개발자, PL·팀장
- 화면 흐름: 메모 입력 → 분류 확인 → 보고서 → 규칙·기록
- 범위 밖: AI 문장 생성·요약, 메신저·캘린더 자동 수집, 팀 공유 서버
- 강조색: `#B45309` (나머지는 회색 계열)

## 핵심 모듈
- `splitMemo(text)` → 항목 배열(날짜 포함) (날짜 줄 인식, 기호(-·*) 제거)
- `classify(item, rules)` → {group, matched} (우선순위대로 키워드 포함 검사)
- `render(groups, template)` → 보고서 문자열 (텍스트·마크다운·TSV)
- `carryOver(prevWeek)` → 이번 주 후보 항목 ('다음 주' 묶음을 진행 후보로)
- `backup()/restore(json)` → JSON/- (버전 필드로 호환 확인)

## 데이터
- **Week**: id, start, end, items[{text, edited?, group, matched}], output, savedAt
- **Rule**: group, keywords[], priority
- **Template**: id, name, header, bullet, order[], format(text|md|tsv)

## 위험
- 자동 분류가 틀림 → 분류 결과를 끌어서 쉽게 고치고, 고친 내용으로 키워드 추천
- 양식이 회사마다 다름 → 출력 틀을 사용자가 편집(머리말·항목 기호·순서)
- 기록이 기기에만 남아 잃어버림 → JSON 백업·복원 제공

작성: 2026-12-18, 이미지 없이 문서·HTML만 포함.
