# ERD

MariaDB 표 12개 + 뷰 1개, MongoDB 컬렉션 3개입니다. 상세: [DB 명세서](https://github.com/encore-ai-campus/mlo-03-p1-team4/blob/develop/docs/산출물_04_DB명세서.md), 실행 파일 [`db/migrations/0001_init.sql`](https://github.com/encore-ai-campus/mlo-03-p1-team4/blob/develop/db/migrations/0001_init.sql)

![MariaDB ERD](https://github.com/encore-ai-campus/mlo-03-p1-team4/blob/develop/docs/figures/erd_mariadb.png?raw=true)

## MariaDB

| 묶음 | 표 | 설명 |
| --- | --- | --- |
| 기준 정보 | `regions`, `categories`, `facilities` | 시·도/시·군·구 230개, 유형 5개, 시설 20개 |
| 회원 | `users` | 필수 동의 시각 2칸, 탈퇴는 `deleted_at` + 개인정보 즉시 익명화, `is_synthetic` |
| 공간 | `venues`, `venue_facilities`, `venue_images` | 예약 단위는 공간 하나. `(source_site, source_id)` UNIQUE로 크롤링·생성 공간을 업서트, 그림은 `art:<종류>-<색>` |
| 예약 | `reservations`, `reservation_slots`, `payments` | 결제 한 번에 세 표를 한 트랜잭션으로. `reservations.is_synthetic` |
| 후기 | `reviews` | 예약당 1개(소프트 삭제 뒤에도 UNIQUE 유지) |
| 수집 | `crawl_jobs` | 크롤링 실행 기록 |
| 뷰 | `v_venue_rating` | 공간별 평균 별점·후기 수 |

- **같은 칸 중복 예약은 `reservation_slots` 기본키 `(venue_id, slot_date, slot_hour)`가 막습니다.** 1062 오류를 409 `SLOT_TAKEN`으로 바꿔 돌려줍니다.
- `reservation_slots`의 `venue_id`·`slot_date`와 `reservations.total_price`는 일부러 정규화를 어긴 곳입니다(명세 5-5절).
- 시간 범위 CHECK 9~23, STRICT `sql_mode` 필수.

## MongoDB

| 컬렉션(DB.컬렉션) | 내용 | 보관 |
| --- | --- | --- |
| `space_rental_analytics.events` | 사용자·서버 이벤트 원본(`event_id` UNIQUE, `is_synthetic`, `server`) | 365일(TTL, `received_at`) |
| `space_rental_analytics.event_daily` | 날짜·이벤트·공간별 집계, 발표·분석 기준 | 계속 |
| `crawl.crawl_raw` | 크롤링 추출값(업체 이름·사진·후기 없음), 등록되면 `venue_id` | 계속 |

정의: [`docs/db/mongo_init.js`](https://github.com/encore-ai-campus/mlo-03-p1-team4/blob/develop/docs/db/mongo_init.js)
