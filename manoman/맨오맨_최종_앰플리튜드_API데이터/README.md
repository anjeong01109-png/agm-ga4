# 맨오맨 최종 앰플리튜드 API 데이터

저장일: 2026-12-07

## 이 폴더의 정체
- https://manoman-landing.vercel.app/ 에 배포된 새 랜딩을 그대로 복사한 것.
- 앰플리튜드 API 키를 내 default 프로젝트 키로 바꿈.
  - 원래 키: `fe99366055dca6248dbec2785a7ab030` (다른 프로젝트, 내 계정에서 안 보임)
  - 바꾼 키: `e5cc9c7c79585f808548c52aba754f3e` (default 프로젝트, appId 887068)

## 키가 적힌 곳 (4개 파일, 키는 1개)
| 파일 | 해당 페이지 |
|---|---|
| index.html | 첫 화면 |
| landing.html | 메인 랜딩 |
| survey.html | 피부진단 |
| account.js | 로그인 · 회원가입 · 마이페이지 |

## 확인한 것
- 로컬(http://localhost:8765/manoman/맨오맨_최종_앰플리튜드_API데이터/landing.html)에서 열었을 때 전송 200.
- default 프로젝트에 2026-12-07자 `landing_viewed` 1건 도착.
- 테스트용 `debug_ping_v2` 1건도 들어감 → 차트에서 제외.

## 아직 안 한 것
- Vercel 재배포: 실제 사이트는 아직 예전 키. 이 폴더 파일을 올려야 반영됨.
- 이벤트 이름 차이: 새 랜딩은 과거형(`section_viewed`, `diagnosis_completed`, `subscribe_clicked`),
  예전 샘플 데이터는 `section_view`, `diagnosis_complete`.
- `page_version: v2` 속성 미추가.
- 새 섹션(팝업바, 리뷰, FAQ)과 로그인·회원가입 전환 이벤트 미추가.

## 이미 들어 있는 이벤트 (mom-track.js)
member_type_selected, survey_started, survey_question_answered, survey_completed,
landing_viewed, cta_clicked, subscribe_clicked, diagnosis_started, diagnosis_completed,
section_viewed, formula_tab_selected, ingredients_expanded, review_filter_selected, design_variant_selected

## 가상 데이터 (2026-12-07 추가)
- 스크립트: `manoman/sample_data/generate_sample_v2.py` (`--dry-run` / `--send`)
- 기간 2026-09-07 ~ 2026-12-06, 가상 사용자 3,997명, 이벤트 30,036건 → default 프로젝트로 전송 완료
- 표시: 유저 속성 `is_sample = true`, `sample_set = v2` (차트 필터는 `gp:sample_set`), device_id `sample2-xxxxx`
- 이벤트 이름은 이 폴더의 코드와 같음 (landing_viewed, subscribe_clicked, subscription_started, gift_payment_completed …)
- 구독 퍼널(1일 이내): landing_viewed 4,055 → subscribe_clicked 758 → subscribe_page_viewed 405 → checkout_opened 338 → subscription_started 78
- 선물 결제 127건 (남자친구 메시지가 가장 많음, 추석·빼빼로·크리스마스 시즌에 증가)
