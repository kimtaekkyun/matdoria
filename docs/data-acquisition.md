# 원본 데이터 재수집 안내

이 문서는 Git에 포함되지 않은 `data/raw/` 데이터를 다른 개발 환경에서 다시 확보하거나, 그 한계를 확인할 때 사용한다. **현재는 raw 파일을 새로 Git에 추가하지 않는다.** 먼저 수집 경로와 재현 가능성을 정리한다.

## 목적별로 구분하기

- **웹앱 실행:** Git에 포함된 `web/public/data/places.json`, `build-info.json`을 사용한다. 데이터 재수집은 필요 없다.
- **현재 매칭 결과로 정적 JSON 재생성:** 아래의 수집 스크립트가 아니라 `python scripts/export_places.py`를 실행한다. 처리된 매칭 입력, Pick 프로필, 현재 평점 입력을 읽으며 수집 API를 호출하지 않는다.
- **원본부터 다시 처리:** 아래 데이터별 절차를 따른다. 포털/API가 현재 시점의 자료만 제공하면 최신 결과는 만들 수 있어도 과거 스냅샷과 동일한 결과를 보장하지 않는다.

기본 도구는 Python 3.10 이상이다. `scripts/`의 수집·가공 코드는 표준 라이브러리를 중심으로 작성되어 별도 Python 패키지 설치 절차가 없다. 테스트는 `python -m unittest discover -s tests`로 실행한다.

## 수집·복구 목록

| 데이터 | 수집/복구 방법 | 다른 환경에서의 주의점 |
|---|---|---|
| Michelin | `python scripts/fetch_michelin.py` | 커뮤니티 저장소의 변경 가능한 `main` URL에서 전체 CSV를 받는다. API 키는 필요 없다. 업스트림이 갱신되면 같은 입력이 아닐 수 있다. 특정 과거 버전 재현에는 원본 스냅샷 또는 업스트림 커밋 고정이 필요하다. |
| 서울미래유산 | `python scripts/fetch_seoul_heritage.py` | 구별 응답을 서울미래유산 사이트의 내부 AJAX 주소에서 받는다. 공식 API 문서가 없으므로 요청 형식이나 응답이 바뀔 수 있으며, 과거 응답을 보장하지 않는다. |
| 착한가격업소 | 공식 원본 CSV를 수동으로 내려받은 뒤 `python scripts/prepare_public_sources.py --good-price-csv <원본.csv>` | 현재 전용 다운로드 스크립트는 없다. 확보한 원본을 임의의 경로에 두고 옵션으로 지정한다. 정규화 결과는 `data/processed/good_price_seoul.csv`다. 출처와 이용 조건을 확인하고 원본 기준일을 기록한다. |
| 백년가게 | `python scripts/fetch_hundred_stores.py` | 공식 파일 다운로드와 정규화를 수행한다. 포털 CAPTCHA·차단이 있으면 스크립트가 중단하며 우회하지 않는다. 기본 정규화 결과는 `data/processed/hundred_stores.csv`다. 기존 파일은 덮어쓰지 않는다. |
| 광진구 위생등급 | `python scripts/fetch_gwangjin_hygiene.py` | 공식 포털의 파일 다운로드 절차를 사용한다. CAPTCHA·차단을 우회하지 않는다. 원본에는 빈 행이 많고 정규화 결과에서 제거한다. 앱/Pick 입력이 아닌 분석용 자료다. |
| 서울 일반음식점 인허가 | `python scripts/fetch_seoul_restaurant_licenses.py` | 공개 CSV 다운로드와 gzip 정규화를 수행한다. API 키는 필요 없다. 현재 원본은 약 214MB라 Git에 넣지 않는다. 과거 스냅샷이 필요하면 해당 원본을 따로 보관해야 한다. 인허가 매칭은 별도 명령 `python scripts/match_seoul_restaurant_licenses.py`로 실행한다. |
| Kakao 장소 검색 매칭 | `python scripts/match_kakao.py` | 루트 `.env.local`에 `KAKAO_REST_API_KEY`가 필요하다. 선택적으로 `JUSO_API_KEY`를 설정하면 영문 주소 확인에 사용한다. Kakao/Juso 요청 캐시는 결과 원본이 아니라 재호출 절감용이다. 입력·규칙이 바뀌면 API 요청이 발생할 수 있다. |
| 공공 출처의 Kakao 매칭 | `python scripts/match_public_sources.py` | 루트 `.env.local`의 `KAKAO_REST_API_KEY`가 필요하다. 캐시가 없으면 Kakao 요청을 다시 수행한다. `--limit` 옵션으로 일부만 시험할 수 있다. |
| Kakao 별점·리뷰 수 | `python scripts/fetch_kakao_ratings.py` | 현재 `places.json`을 기준으로 요청하고 `data/processed/kakao_ratings.csv`를 갱신한다. `--refresh`는 기존 장소도 다시 요청한다. Kakao의 비공식 내부 API를 사용하며 권한·재사용 조건이 미해결이므로, 승인 확인 전 재수집하지 않는다. |
| Google 별점·리뷰 수 | `python scripts/fetch_google_ratings.py` | 루트 `.env.local`의 `GOOGLE_PLACES_API_KEY`가 필요하며 API 사용료가 발생할 수 있다. 기본 실행은 저장된 결과를 재사용하고 누락분을 요청한다. `--refresh`는 저장된 항목도 재요청하므로 권한·비용 확인 없이 실행하지 않는다. Google 콘텐츠 저장·재사용 조건은 미해결이다. |
| 모범음식점 | 원본 CSV 확보 후 `python scripts/prepare_public_sources.py --model-csv <원본.csv>` | 공식 다운로드 URL이 조사 시점에 403을 반환해 원본이 없다. 현재 자동 수집 방법이 없으므로 임의 우회하지 않는다. |

## 현재 환경에서만 보이는 데이터와 Git 추적 상태

- 서울 인허가 원본 등 대부분의 `data/raw/` 원본은 로컬에만 있고 새 clone에 자동으로 오지 않는다.
- 현재 필요한 가공 매칭 CSV와 웹용 JSON은 Git에 포함되어 있으므로, 이 원본들이 없어도 웹앱 실행과 현재 입력 기반 export는 가능하다.
- `data/raw/` 전체를 무시하는 `.gitignore` 규칙이 있지만, 과거에 이미 Git에 추가한 파일은 계속 추적된다. 현재 Kakao/Juso 요청 캐시 일부와 Michelin·서울미래유산 스냅샷, Google 평점 CSV가 이 예외다. `.gitignore`만으로는 추적 해제가 되지 않는다.
- `data/raw/hundred_store/`와 `data/raw/hundred_stores/`에는 같은 백년가게 파일이 중복으로 남아 있다. 새로 받을 때는 현재 명령인 `fetch_hundred_stores.py`를 사용하고, 중복 정리는 별도 변경으로 검토한다.
- 원본을 다시 받을 수 있다는 것은 최신 자료를 얻는다는 뜻이다. 과거 빌드를 정확히 재현하려면 당시 원본 스냅샷과 출처 버전이 필요하다.

## API 키 설정

수집·매칭용 비밀 키는 프로젝트 루트 `.env.local`에 두고 Git에 커밋하지 않는다. 필요한 변수는 실행하는 단계에 한해서 설정한다.

```dotenv
KAKAO_REST_API_KEY=
JUSO_API_KEY=
GOOGLE_PLACES_API_KEY=
```

웹 지도 표시용 `NEXT_PUBLIC_KAKAO_MAP_KEY`는 `web/.env.local`에 별도로 설정한다. 수집 API 키와 웹 지도 키를 혼동하지 않는다. 키는 각 개발환경의 안전한 비밀 저장소를 통해 전달한다.

## 재수집 후 확인

1. 실행한 수집 명령과 원본 URL, 수집일, 원본 기준일을 기록한다.
2. 스크립트가 출력한 행 수와 SHA-256을 확인한다.
3. 정규화·매칭 결과를 검토하고, 필요하면 테스트를 실행한다.
4. 입력을 바꾼 뒤 `python scripts/export_places.py`를 실행하고 정적 JSON 변경을 확인한다.
5. API 재수집은 라이선스·이용 조건과 비용을 먼저 확인한다. 접근 제한을 우회하지 않는다.
