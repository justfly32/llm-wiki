## [2026-11-09] daily-sync | 인덱스 +56/+40, 레지스트리 49개 폴더(변동 0), 크론 에러 0건, 작업 변경 1,177개(실변경 139)
- 인덱스: 신규 56 / 갱신 40 (텍스트 없음 스킵 1), 총 15,425개 (FTS 15,425, 원본합계 3,116.2MB). 루트별 projects 12,713 / hermes 2,153 / documents 361 / wiki 198. 유형별 web 4,417·code 3,904·config 3,425·doc 2,603·image 716. **index.db 600.3MiB(629.5MB)**, 전일 599.9MiB 대비 +0.4MiB
- 레지스트리: 49개 폴더 (git 20 / 로컬 29) — 신규·제거 0, 커밋 최신화만(arch-maker·post1 11-08, k-shorts 1,960→2,113)
- 크론 에러 24h 0건 — **11-03 `RecursionError` 이후 6일 연속 무에러**. 자기 job 헤더(11-08 05:34:23) 정상 산출물 종료 → FAILED 아님. 게이트웨이 11-07 09:23:57 기동(PID 16315) → **2일 20시간** 무재시작
- 작업 변경 1,177개(요약 864 → **툴체인 `.hermes/tools` 725 제외 실변경 139**, AppleDouble 0): **my-media-agent 81** — 🎬 **신규 시리즈 `건축-이야기` 착수 + 당일 EP00·EP01 완성**: 기획(레퍼런스 Layperson 7단계, 9:16·1080×1920·60초/16컷·탈색 미니어처 다이오라마, 세계 6+한국 6 = 12편 라인업, 툴체인 확정표), 공용 `tts_vertex.py`(ko-KR-Chirp3-HD), `ep00_원당동1000-15` 16컷 컷시트 → 정본 46.7MB(22:51~22:56), **EP01 에펠탑** 컷시트 16컷 → 스틸 16장(Seedream 5.0 Flash 9:16, `regen.py` 06·08 재생성) → TTS 16클립 → Lyria BGM(60s→6s 크로스페이드 루프 74s, loudnorm I=-20 TP=-2) → SFX 2종 → `project/ep01.fcproj` 116KB(`build_fc.py`) → **정본 70.9초·48.4MB**(자막 `ep.srt` 16블록, 흰색+검정 외곽선 54pt) — **`final/`에 동일 md5 정본 2개**(정리 후보, 삭제 금지 원칙상 보고만); **arch-maker 14파일·20커밋** — 헤더 2줄 재편(제목줄/도구줄)+모바일 메뉴 닫기·상단 숨기기 복원, `⭐ 기본 설정값으로 저장`(도면+화면 → 이후 '화면만'으로 축소), 3D 동측 경관녹지 3m+자작나무·1F 입면 주차구간 외벽 개방·필요시 렌더+그림자 1회, 버그 4계열(계단 개구부/승강기 코어/U자 치수/다락 슬래브, 문 벽 끌림, 창 추천 실별 기본 규칙), 기본 로드본 export (9)~(16) 교체, 디버그 훅 제거; **k-shorts-automaker 20** — AI19 심해ROV `cUZUsH9PORw` → **`2WtLJlDwa18`**(40.25초·1080×1920·shorts_ok·private·publishAt 11-08T13:00Z=22:00 KST), ⚠ `containsSyntheticMedia` 재조회 필드 없음 → **스튜디오 수동 설정 필요(반복)**, 트렌딩 DB 695(신규 3); **post1** `894adcc`; **auto-trading** 주간 시장 분석(KOSPI 5,059.69 −11.71%·금 1단계 서킷브레이커·외국인 −10.5조, bear 19일·노출 0·총자산 4,723,252원 −5.54%·주간 매매 0·지수 대비 +12%p, ⚠ **데이터 파이프라인 5주 정지**); **skills 9종 개정** — `ai-shorts-preproduction`(SKILL+`reference-format-replication.md`+`scripts/still_shorts_build.py`), `arch-maker-floor-plan` references 4종(`3d-opening-cuts`·`export-pipeline`·`3d-outline-geometry`·`recommendation-engine`), `content-pipeline/{audio-sfx-library,shortform-video-finishing}`, `web-ui-verification` / git 커밋 4개 저장소(arch-maker 20·post1 `894adcc`·skills `6ff604c`·memories `7f6757d`)
- captures 3,786행·352.3MB = 본문 434.5MB의 **81.1%** — **색인 제외 승인 대기 유지(정책 변경 없음)**
- 개선 제안: ①`collect_work.py`에서 `.hermes/tools` 제외(오늘 raw의 61.6%가 툴체인 — 승인 대기) ②AI 사용 공개는 업로드 후 스튜디오 수동 설정 **체크리스트화** ③건축-이야기 컷 길이 기준을 기획서에 명시(실측 70.9초 vs 규격 60초) ④`fallback_providers` 구형 `deepseek-v4-flash-0731` 교체(승인 대기)
- daily 페이지: concepts/daily/2026-11-09.md 생성 · `log.md` 11-08 항목 누락분 복원

## [2026-11-08] daily-sync | 인덱스 +685/+69, 레지스트리 49개 폴더(변동 0), 크론 에러 0건, 작업 변경 6,470개(실변경 292)
- 인덱스: 신규 685 / 갱신 69, 총 15,374개 (원본합계 3,115.9MB). **index.db 599.9MiB**, 전일 589.4MiB — 600MiB 선 직하
- 레지스트리: 49개 폴더 (git 20 / 로컬 29) — 신규·제거 0, 커밋 최신화만
- 크론 에러 24h 0건 / 96h 0건 — 11-03 `RecursionError` 이후 5일 연속 무에러. 게이트웨이 11-07 09:23:56 재기동(PID 16315·v0.21.5) → 무재시작 리스크 해소
- 작업 변경 6,470개(요약 2,759 → 툴체인 2,467 제외 실변경 292, AppleDouble 0): `소리를보는아이` EP03 12컷 유료 생성·컷별 승인 12건(4.0초·480×854, cut03 재생성 `$0.4944`, 유사도 평균 75.9%, 검토 조립 컷1-8/컷1-12·`ep03_full.fcproj` — 최종 마스터 미출력), NEWTAKE MCP 연동(OAuth 6스코프+references 3종), arch-maker 33커밋(DWG 3종→블록 심볼 500개·팔레트 24·DWG/DXF 복구, 3D 외곽 폴리곤 정합·창 최근접 외벽 타공), k-shorts AI18 `BJ2LuBlsL_k`→`EwZ-mM4MBCc`(33.88초·11-07 22:00 예약·`containsSyntheticMedia` true), 심해 애니판30 0회, auto-trading 주간(bear 19일·4,723,252원)
- captures 3,786행·352.3MB = 본문 81.1% — 색인 제외 승인 대기 유지 / 남은 리스크: `collect_work.py` 툴체인 미제외·daily-sync 지연 재시도 미설정·`fallback_providers` 구형 지목
## [2026-11-07] daily-sync | 인덱스 +99/+64, 레지스트리 49개 폴더(변동 0), 크론 에러 0건, 작업 변경 2,460개
- 인덱스: 신규 99 / 갱신 64 (텍스트 없음 스킵 2), 총 14,688개 (FTS 14,688, 원본합계 3,108.8MB). 루트별 projects 12,006 / hermes 2,126 / documents 360 / wiki 196. 전일 14,589 대비 **+99**(신규 99 = 전량, prune 0). **index.db 589.4MiB(618.1MB)**, 전일 588.8MB 대비 +0.6MiB — 600MiB 라인 아래 유지
- 레지스트리: 49개 폴더 (git 20 / 로컬 29) — 신규·제거 0 (전일 `ablework` 합류 이후 변동 없음)
- 크론 에러 24h 0건 / 96h 0건 — **11-03 `애니판 발행` `RecursionError` 이후 4일 연속 무에러**. 자기 job 헤더(11-06 05:42:54) 정상 산출물 종료 → FAILED 아님. 게이트웨이 10-25 22:03 기동 후 **12일 7시간 30분 무재시작**(리스크 유지, 예방 재시작 승인 대기)
- 작업 변경 2,460개(요약 201 — 이미지·기타 각 20개 상한, AppleDouble 0): **my-media-agent 172** — 🎬 `소리를보는아이` **EP02 「우는 아기」 완성·마감**: 22컷 프리비즈 모델 렌더 22폴더(PNG 1,951장) → `previz_to_prompt` 컴파일 → 클립 17컷(01·04·07·09~22) → `_comparison` 13컷 평균 **64.8점(목표 70, 전달 성공 5/13)** → `_approvals` **컷 단위 승인 20건** → 무음컷 3묶음(A 1+2+3/B 4+5+6/C 7+8) → FilmCraft 조립 + EffectCraft 타이틀·엔드카드 → **최종 85.0초 720×1280 215.7MB(+텔레그램 288×512 28.9MB)**, 마감 실측 **−20.0 LUFS / TP +3.6 dBTP**(숏폼 기준 밖). 툴 19종 신설(`previz_to_prompt.py` 46KB·`previz_gate.py` 27KB·`previz_to_video.py`·`predict_cuts.py`·`previz_similarity.py`·`design_lock.py`·`set_continuity.py`·`cut_manifest.py`·`approve_cuts.py`·`assemble_soari_ep02{,_1322,_full}.py` 등); **k-shorts-automaker 27** — AI17 요리 로봇 `Uexur9rOxW4` → 업로드 **`A1xmfmjQgds`**(35.21초, 1080×1920, shorts_ok) 11-06 12:00 예약·썸네일·재생목록, ⚠ `containsSyntheticMedia` 미저장(3편 연속); AI18 잠수함 `h1Fw6ZvO_h4` 조립·export(24.1MB, 44.08초)까지만 → **업로드 미완·20:00 슬롯 놓침**; trending DB **605(신규 4)**; **skills** `media-agent-studio-ops` 개정 + references 8종(`seedance-gates`·`seedance-reference-video`·`similarity-metric`·`two-shot-staging`·`shortform-cuts`·`shortform-dialogue-cuts`·`filmcraft-mix-and-delivery`·`filmcraft-headless-gotchas`) / git 커밋 3개 저장소 (post1 `3fba5f0`, skills `b074ccf`, memories `bfd581b`)
- captures 3,786행·352.3MB = 본문 427.4MB의 **82.4%** — **색인 제외 승인 대기 유지(정책 변경 없음)**
- 개선 제안: ①게이트웨이 예방 재시작(05:30~17:00 창) ②**업로드 단계 분리** — 조립 완료 시 `upload_result.json` 유무로 업로드만 재실행(AI18 슬롯 손실 방지) ③마감 loudnorm 기준 재확인(−20.0 LUFS/+3.6 dBTP) ④`fallback_providers` 구형 `deepseek-v4-flash-0731` 교체(승인 대기)
- daily 페이지: concepts/daily/2026-11-07.md 생성

## [2026-11-06] daily-sync | 인덱스 +160/+85, 레지스트리 49개 폴더(신규 ablework), 크론 에러 0건, 작업 변경 2,144개
- 인덱스: 신규 160 / 갱신 85 (텍스트 없음 스킵 1), 총 14,588개 (FTS 14,588, 원본합계 3,108.5MB). 루트별 projects 11,926 / hermes 2,109 / documents 358 / wiki 195. 전일 14,428 대비 **+160**(신규 160 = 전량, 고아 prune 0). **index.db 588.8MB**(전일 587.5MiB 대비 +1.3MB) — 600MB 라인 아래 유지. daily 페이지 작성 후 재색인으로 총 **14,589**
- 레지스트리: 49개 폴더 (git 20 / 로컬 29) — **신규 `ablework` 1개**(11-05 18:44 생성, 에이블 홈 첫 화면 시안+Bricks 조립 설명서), 제거 0
- 크론 에러 24h 0건 / 96h 0건 — **11-03 `애니판 발행` `RecursionError` 이후 3일 연속 무에러**. 자기 job 헤더(11-05 05:33:44) 정상 산출물 종료 → FAILED 아님. 게이트웨이 10-25 22:03 기동 후 **11일 7시간 30분 무재시작**(리스크 유지, 예방 재시작 승인 대기)
- 작업 변경 2,144개(요약 484 → 툴체인 204 제외 **실변경 280**, AppleDouble 0): **my-media-agent 213** — 🎬 `소리를보는아이` **EP02 「우는 아기」 22컷 대본·프리비즈 22·스틸 49장·클립 5컷($3.66)**, `_ledger` 판정 성공3/실패2(cut11 zh·cut12 en **대사 없는 컷에 말소리 삽입**), **카메라 무브 프로브 12종($4.99) `_capability_matrix` 신설**(static_pan 0.175·drone_chase 0.153·reverse 0.105 강 / push_in·dolly_out·push_past·side_track·follow·crane_up·pov 0.010~0.013 **사실상 정지**), 캐릭터시트 가족3종 3장; **k-shorts-automaker 22** — AI16 허블 `O6YuhjQrgk0` 완결 → `AKdT-Zubq9Q`(1080×1920, 39.29초, shorts_ok) **11-05 20:00 예약**·썸네일 교체·재생목록 등록, ⚠ **AI 사용 공개 미저장(API 응답에 필드 없음 → 스튜디오 수동 필요)**, trending DB 568(신규 1); **arch-maker 14커밋** — `13253d9` **표준도면 GEN 방식 revert 복귀**, 층별 morph 기준+상황별 수정, 사다리꼴 날개채움(FAR 110→180), 대지추종 건물외곽(1000-14 59.8% inside)·대지밖 주차 제거, 반올림 상한 후퇴(60.0→59.3), 제안서 대지·주차 전용 페이지, **Vercel 프록시 서울리전(VWorld 해외IP 차단 우회)**; **ablework 3** 신규; skills 12종 개정 / git 커밋 4개 저장소 (arch-maker 14, post1 3b71cfa, skills ed6479f, memories a28a9e2)
- captures 3,786행(디스크 1.74GB, 색인 본문의 82%대) — **색인 제외 승인 대기 유지(정책 변경 없음)**
- 개선 제안: ①게이트웨이 예방 재시작(05:30~17:00 창) ②`youtube-publish-operations`에 "AI 사용 공개는 API 미저장 → 업로드 후 수동 확인" 체크 명시 ③대사 0인 컷은 생성 직후 무음 검사 게이트(EP02에서 재생성 2컷 발생) ④`fallback_providers` 구형 `deepseek-v4-flash-0731` 교체(승인 대기)
- daily 페이지: concepts/daily/2026-11-06.md 생성

## [2026-11-05] daily-sync | 인덱스 +40/+61, 레지스트리 48개 폴더, 크론 에러 0건, 작업 변경 1,510개
- 인덱스: 신규 40 / 갱신 61 (텍스트 없음 스킵 1), 총 14,428개 (FTS 14,428, 원본합계 3,107.8MB). 루트별 projects 11,775 / hermes 2,103 / documents 356 / wiki 194. 전일 14,441 대비 −13(신규 40 + prune 53행). index.db 587.5MiB(실측 616.0MB), 전일 587.9MB 대비 −0.4MB
- 레지스트리: 48개 폴더 (git 20 / 로컬 28) — 신규·제거 0
- 크론 에러 24h 0건 — 신규 0. 96h 1건은 11-03 `애니판 발행`(44c14e38e9ee) `RecursionError` 그대로, 재발 0. 자기 job 헤더(11-04 05:32:45) 정상 → FAILED 아님. 게이트웨이 10-25 22:03 기동 후 10일 7시간 27분 무재시작(리스크 유지, 재시작 승인 대기)
- 복구 확인: 11-04 17:04 정규 크론이 `애니 10 마지막 파일` 업로드 → 심해 애니판 10/10 예약 완료(10-28~11-06). 전일 "애니10 수동 복구" 항목 종결 — `upload_anime.py --next`가 자연 복구 장치로 작동
- 작업 변경 1,510개(요약 519 → 툴체인 383 제외 실변경 136, AppleDouble 0): arch-maker 23파일·**74커밋**(모바일 전체화면·3D 핀치, CAD 명령 세트 TRIM/EXTEND/MIRROR/SCALE/CHAMFER/TEXT/DIM/HATCH/ARRAY/ROTATE/UNDO+커맨드창·리본, 미닫이 슬라이딩 도어, 방이름 글자 배율, S-00 제출전 점검표 7종+법조문 인용+일조 높이제한 판정 올그린, 주차 대각선·회전핸들·대지기준 배치 4모드 43→59.3%), k-shorts-automaker 70(AI15 창고로봇 U2AGLeJBFNg 완결 → 업로드 2mQNx-7MTCU 1080×1920 42.5초 11-04 22:00 예약, trending DB 532·신규 7), my-media-agent 13(애니판10/10·00:23 통계 배치), skills 10종 개정, auto-trading 2, post1 1 / git 커밋 4개 저장소 (arch-maker 74, post1 50f159c, skills 879681d, memories 99f403b)
- captures 3,786행·352.3MB = 본문 426.5MB의 82.6% — 색인 제외 승인 대기 유지(정책 변경 없음)
- 개선 제안: ①게이트웨이 예방 재시작(05:30~17:00 창) ②애니판 발행 job 지연 재시도 20분 ③`collect_work.py`에도 툴체인 EXCLUDE 적용(집계 1,510→136 정합) 
- daily 페이지: concepts/daily/2026-11-05.md 생성

## [2026-10-31] daily-sync | 인덱스 +113/+34, 레지스트리 46개 폴더, 크론 에러 0건, 작업 변경 921개
- 인덱스: 신규 113 / 갱신 34 (텍스트 없음 스킵 1), 총 13,887개 (FTS 13,887, 원본합계 3,104.4MB). 루트별 projects 11,254 / hermes 2,096 / documents 348 / wiki 189. 전일 13,779 대비 +108(prune 5행). index.db 582.6MiB(실측 610.9MB), 전일 581.6MiB 대비 +1.0MiB
- 레지스트리: 46개 폴더 (git 19 / 로컬 27) — 신규·제거 0 (diff는 날짜·커밋수 갱신뿐, `k-shorts-automaker` 239→636파일)
- 크론 에러 24h 0건 — 4일 연속 안정. 96h 6건은 전량 10-27~10-28 HTTP 410(모델 폐기) 기분석, 신규 0. 게이트웨이 10-25 22:03 기동 후 127.5시간 무결, 마지막 RecursionError 10-20. 자기 job 헤더 직접 확인 → FAILED 아님
- 작업 변경 921개 (요약 182, AppleDouble 0): k-shorts-automaker 77 (AI 해외화제 ai04~ai10 7편 조립·`build_ai.py` 스펙 정본화·발행큐 AI06 11-01/AI10 11-02 예약, 커밋 0), my-media-agent 68 (심해 애니판30 Aoede 나레이션 전면 교체 + whisper 정렬 + 묶음01·07·08·09 재조립, 01~06 업로드 검증·01~04 replaced, 캐릭터시트_그레이니트남 동작5종, BGM 6→50곡, 미커밋 372), lotto 2, auto-trading 2, post1 1 / git 커밋 3개 저장소 (post1 fa15322, skills f43381b, memories 0734891)
- daily 페이지: concepts/daily/2026-10-31.md 생성
- captures 83.2% (3,786행·352.3MB / 전체 423.4MB, 전일 369.4MB에서 −17.1MB) — 색인 제외 승인 대기 유지

## [2026-10-30] daily-sync | 인덱스 +230/+29, 레지스트리 46개 폴더, 크론 에러 0건, 작업 변경 697개
- 인덱스: 신규 230 / 갱신 29 (텍스트 없음 스킵 12), 총 13,779개 (FTS 13,779, 원본합계 3,103.8MB). 루트별 hermes 2,091 / projects 11,154 / documents 346 / wiki 188. index.db 581.6MiB(609.9MB), 전일 580.2MiB 대비 +1.4MiB
- 레지스트리: 46개 폴더 (git 19 / 로컬 27) — 신규 1개 `k-shorts-automaker` (K-shorts 반응형 자동 파이프라인 골격, 커밋 0)
- 크론 에러 24h 0건 — 3일 연속 안정. 96h 6건은 전량 10-27~10-28 HTTP 410(모델 폐기) 기분석, 신규 0
- 작업 변경 697개 (요약 292, AppleDouble 0): my-media-agent 212 (동화법률 ep17_놀부전 최종마스터 28M·ep18_도깨비감투 A안 확정·최종 34M·stage 빌드 스크립트 12종·video_qa_gate/fc_preflight 보강, 미커밋 360), k-shorts-automaker 51, auto-trading 2, post1 1 / git 커밋 3개 저장소 (post1 5f05d9d, skills 4af7188, memories f2aeab0)
- daily 페이지: concepts/daily/2026-10-30.md 생성
- captures 83.3% (3,786행·369.4MB / 전체 443.4MB) — 색인 제외 승인 대기 유지

## [2026-10-29] daily-sync | 인덱스 +495/+125, 레지스트리 45개 폴더 (신규 html-slides 1 · 제거 windfriend-archive), 크론 에러 3건(전부 HTTP 410 모델 폐기·교체로 해소), 작업 변경 1,638개(이틀치·요약 723)
- 인덱스: 신규 495 / 갱신 125 (텍스트 없음 스킵 89), 총 13,549개 (원본 합계 3,102.8MB / index.db 580.2MiB·실측 608.4MB). 루트별 projects 10,933 / hermes 2,086 / documents 344 / wiki 186.
  - 전일 15,490 대비 **−1,941** — projects 12,894 → 10,933(−1,961). 신규 495 유입에도 순감한 것은 **prune_missing 고아 정리** 때문(10-27 `_raw`·구버전 렌더 **외장 이관 8.30GB** + archive 정리 반영). 버그 아님.
  - **index.db 596.0 → 580.2MiB (−15.8MiB)** — 600MiB 라인 아래 유지. VACUUM 회수가 신규 유입분보다 큼.
  - `car-year-lookup/captures` **3,786행 / 본문 369.4M자 = 전체 본문 442.6M자의 83.5%** → 색인 제외는 **계속 승인 대기**(크론은 정책 변경 안 함).
  - **AppleDouble `._*` 123행이 색인에 잔존**(10-28 대량 복사 부산물) — `._*` 제외도 승인 대기 후보.
- 레지스트리: **45개 폴더 (git 19 / 로컬 26)** — 신규 **`html-slides`**(~/projects, 10-28 reports/out 14파일), 제거 **`windfriend-archive`**.
- 크론 에러: 최근 24h **3건 — 전부 2026-10-28 06:00 `HTTP 410: Model deepseek-v4-flash has been deprecated.`**(Daily World News Report · Wiki Git Backup · Update personal site timestamp). 같은 원인으로 전일 05:30 **이 job 자신도 FAILED** → 10-28 daily 페이지 누락분 오늘 복원. 세 job이 같은 분에 동일 메시지로 실패 = 업스트림 모델 폐기 단일 원인(로컬 스크립트 아님). **전역 모델 `deepseek-v4.1-flash` 교체로 해소 확인**(오늘 전 실행 정상). 410은 재시도 무효 유형. **남은 리스크: `fallback_providers`가 구형 `deepseek/deepseek-v4-flash-0731`(openrouter) 지목 → 교체 승인 대기**. 게이트웨이 10-25 22:03:07 기동 후 **79.5시간 무결**, RecursionError 없음, 예방 재시작 11-01 전후.
- 작업 변경: 창이 **이틀치**(10-27 05:30~10-29 05:30, 전일 실패) — 원본 1,638 / 요약 723, 그중 AppleDouble `._*` **147개 노이즈**(실변경 576). **my-media-agent**(10-27 314 + 10-28 163 + 10-29 9): **법률 시리즈 4개를 `series/법률/`로 통합 + fcproj·스크립트 경로 일괄 치환**(`8c16ea8`), **운전자보험 20컷 최종 3연작**(`dea5fa8` 여명준 애니 아바타판 → `b5b3a49` 제목카드+아바타C+엔드카드 → `ca1818f` 효과음·자막·상반신), **발음 위험 검수기 신설 — TTS 대사 사전 점검 + ASR 역검수**(`c671ae0`), `웃기는-변호사` 시즌1 설계(세계관·아크·시놉-대사·연출계획·EP01~시즌1 대본) + `ep01_fc` FilmCraft 착수, 심해 30편 `_raw`·구버전 렌더 외장 이관(8.30GB) + BGM 10곡 교체, ep16 「벌거벗은 임금님」 기획·앵커 생성(`gen_ep16_anchors.py`), `docs/외장-아카이브-인덱스.{md,json}`·`docs/동화법률-신규3편-기획안.md`, 스킬 3건 개정(media-asset-retention·ai-video-voice-delivery·anime-series-filmcraft-structure). post1 1(`ea1d760`), html-slides 신규 14, craft-clis 11(filmcraft-cli 0.13.0 배포본), auto-trading state 2(커밋 없음), skills·memories 백업 각 2 / git 커밋 4개 저장소 15건.
- daily 페이지: concepts/daily/2026-10-29.md · **2026-10-28.md(복원)** 생성.

## [2026-10-27] daily-sync | 인덱스 +1177/+56, 레지스트리 45개 폴더 (변동 없음 — 신규 0, 5일 연속), 크론 에러 24h·96h 0건, 작업 변경 1291개
- 인덱스: 신규 1177 / 갱신 56 (텍스트 없음 스킵 7), 총 15,490개 (원본 합계 3,296.1MB / index.db 596.0MB). 루트별 projects 12,894 / hermes 2,071 / documents 340 / wiki 185.
  - 전일 14,313 대비 **+1,177 순증** — 고아 정리(prune) 감소 없이 신규 유입분이 그대로 반영. 프로젝트 대부분은 my-media-agent(심해 애니판 ep13~ep30 신규 + 영상/이미지/config).
  - **index.db 590.8MB → 596.0MB (+5.2MB)** — 신규 1,177행 대량 유입에도 **600MB 라인 아래 유지**. 신규분 다수가 바이너리(mp4/wav)·config(json)라 본문이 작았고 prune+FTS 병합+VACUUM이 회수.
  - `car-year-lookup/captures` **3,786행 / 본문 352.3MB = 전체 본문 431.7MB의 81.6%**(디스크 1.9GB) → 제외하면 200MB대지만 **정책 변경이라 승인 대기 유지**(크론은 손대지 않음). DB가 600MB를 재돌파하면 기록만 한다.
  - 원본 합계 +179.4MB(3,116.7→3,296.1MB)의 대부분은 심해 애니판 렌더·이미지·백업 — 바이너리는 본문 미추출이라 DB 영향 미미.
- 레지스트리: **45개 폴더 (git 19 / 로컬 26) — 신규 0** (5일 연속 변동 없음).
- 크론 에러: 최근 24h **0건**, 96시간 **0건**. 게이트웨이 **10-25 22:03:07 재시작 후 31시간 27분 FAILED 0건**, `RecursionError` 재발 없음. 다음 예방 재시작 권장 **11-01 전후**. 자기 job 제외 규칙 때문에 최신 실행 파일 헤더를 직접 확인(10-26_05-33-21.md 정상 종료, FAILED 마커 없음).
- 작업 변경 1,291개(원본 2,691): **my-media-agent 1,247 · 커밋 38건 · 미커밋 1 — 🎉 심해 애니판 30편 완결**(묶음 3편×10묶음). ffmpeg 파이프라인 → **FilmCraft 프로젝트 재구축**(묶음 01·02·03 규격 이식), 프리미어 예능 자막 4기법 → FilmCraft 구현 검증 + 자막 고급 3기법(트래킹·닦아내기·지진), **사고 3건 원인 규명 + 재발 방지**(캐릭터 고정 3중 방지 11:56 · 재생성본 무시 → old-source 격리 규칙 13:07 · 카드 안 바뀜 → 공용 스크립트 15:24), **배치 게이트 — 첫 1개 검수 통과해야 나머지 생성**(13:29, 사용자 지시), 자막 깜빡임 해결(FilmCraft time 프레임 내림 보정), 묶음 02(151.82초)·03(156.52초) 게이트 16/16 PASS, 묶음 04(EP10~12 침묵)·05(EP13~15 대면)·06(EP16~18 귀환)·07(EP19~21 봉인)·**묶음 08·09·10(EP22~30) 완결(02:29)**, 기술 정리 + 스킬 재구성·외장 이관. 유료 실측: 이미지 29컷 $0.576 + 인물 일관성 $0.36(승인 게이트 경유). post1 1(`a8c4c04`), auto-trading state 2(커밋 없음), skills·memories 각 1 백업.
- daily 페이지: concepts/daily/2026-10-27.md 생성.

## [2026-10-26] daily-sync | 인덱스 +745/+103, 레지스트리 45개 폴더 (변동 없음 — 신규 0, 4일 연속), 크론 에러 24h·96h 0건 (게이트웨이 10-25 22:03 재시작 후 7.5시간 무결), 작업 변경 701개
- 인덱스: 신규 745 / 갱신 103 (텍스트 없음 스킵 2,016), 총 14,313개 (원본 합계 3,116.7MB / index.db 590.8MB 실측). 루트별 projects 11,741 / hermes 2,051 / documents 337 / wiki 184.
  - 전일 13,877 대비 **+436 순증** — 신규 745에서 **고아 정리(prune) 약 309행 감소**가 반영. hermes 루트는 2,134→2,051(**−83**, 캐시·프로필 잔여 정리), projects는 11,223→11,741(+518).
  - **index.db 616.1MB → 590.8MB (−25.3MB)** — prune + FTS 병합 + VACUUM이 신규 유입분보다 크게 회수해 **600MB 라인 아래로 복귀**.
  - `car-year-lookup/captures` **3,786행 / 본문 352.3MB = 전체 본문 429.2MB의 82.1%**(디스크 1.9GB) → 제외하면 200MB대지만 **정책 변경이라 승인 대기 유지**(크론은 손대지 않음). DB가 600MB를 재돌파하면 기록만 한다.
  - 원본 합계 +114.9MB의 대부분은 **법률숏츠 렌더·백업 mp4/wav**(`v4b_final.mp4` 98MB, `v11_full.mp4` 57MB ×2 백업 폴더) — 바이너리는 본문 미추출이라 DB 영향 미미.
- 레지스트리: **45개 폴더 (git 19 / 로컬 26) — 신규 0** (4일 연속 변동 없음).
- 크론 에러: 최근 24h **0건**, 96시간 **0건**. 게이트웨이는 **10-25 22:03:07 재시작**(전일 권장일 10-27을 하루 앞당겨 이행) → 재시작 후 **7시간 27분 FAILED 0건**, `RecursionError` 재발 없음. 다음 예방 재시작 권장 **11-01 전후**. 자기 job 제외 규칙 때문에 최신 실행 파일 헤더를 직접 확인(정상 종료, FAILED 마커 없음).
- 작업 변경 701개(원본 1,215): **my-media-agent 610 · 커밋 58건 · 미커밋 0** — "표준을 코드로 고정"의 날. FilmCraft 사고 3건 원인 확정 + `fc_gate` 게이트 신설, **BGM 3중 원인 규명 + 게이트에 음량·간격 검사**, 제작 표준 과정 확립(검증을 문서→코드), 연출 설계서 `direction_sheet` 표준 양식 + 스티커 자동 배치 + BGM 덕킹, 납품 체크리스트 제정, 시네마틱 템플릿 확정(BGM 페이드아웃·엔드카드 직행·제목카드 문구 가변·아바타구간 −12dB·30MB), **BGM 라이브러리 신설 — Lyria 3 Pro 유료 6곡**, **떼인 돈 회수 3단계 광고법 통과판 시네마틱 57.00초 완성**, 캐릭터 표정·동작 5종(원본 사진 레퍼런스 + seed 고정), **폴더 구조 정리 최상위 105→21개**(사전 스냅샷 커밋) + `archive_media` 외장 이관 + `find_archived.py`, 검수 스튜디오 개편(최종본 기준 `series/<시리즈>/**/final/*.mp4` 통일·다중 선택 삭제·`ep['dir']` KeyError 500 수정·wcwidth 상태줄), `sfx_extract + variety_gfx` / skills **160→145→134개 감축**(2커밋+백업 1) · memories 1(post1 1: `faa9382`) · auto-trading state 1(커밋 없음).
- daily 페이지: concepts/daily/2026-10-26.md 생성.

## [2026-10-25] daily-sync | 인덱스 +316/+60, 레지스트리 45개 폴더 (변동 없음 — 신규 0, 3일 연속), 크론 에러 24h 0건 (게이트웨이 10-24 07:03 재시작 후 22.5시간 무결), 작업 변경 494개
- 인덱스: 신규 316 / 갱신 60 (텍스트 없음 스킵 3), 총 13,877개 (원본 합계 3,001.8MB / index.db 587.6MiB·실측 616.1MB). 루트별 projects 11,223 / hermes 2,134 / documents 337 / wiki 183.
  - 전일 13,994 대비 **−117** — 신규 316보다 **고아 정리(prune) 감소분이 큰 순감**. 특히 my-media-agent의 `_구버전`·재렌더 임시물 정리가 반영. index.db 586.2→587.6MiB(+1.4MB).
  - `car-year-lookup/captures` **3,786행 / 본문 352.3MB = 전체 본문 427.7MB의 82.4%**(디스크 1.9GB) → 600MB 조건 **계속 초과**(616.1MB 실측). 제외 시 200MB대. **대표님 승인 대기**(크론은 정책 변경 안 함).
- 레지스트리: **45개 폴더 (git 19 / 로컬 26) — 신규 0** (3일 연속 변동 없음).
- 크론 에러: 최근 24h **0건**. 게이트웨이 가동은 **10-24 07:03 재시작 기준 22시간 28분 FAILED 0건**(전일 기록의 "10-20 08:51 재기동"은 10-24 새벽 재기동으로 정정).
- 작업 변경 494개: **my-media-agent 434**(렌더 3편 완성 — `film01_정본.mp4` · `심해_애니홍보_1분.mp4`(129MB) · `토끼와거북이 시네마틱_최종.mp4`/`공유용30m.mp4`, film02 조립 도구 13종 + 클립 30여 컷 + `edit/전체구도_정본`·`타임라인_최종매핑`, 동화법률 **ep16 운전자보험_개미와베짱이** 옵션3 하이브리드(삽화+여명준 실사) 기획+조립, 법무법인에이블_운전자보험 쇼츠 편집 25 jsonl, `DECISIONS.md` 화면전환 8 dissolve/28 하드컷 확정, Avatar IV 컷9/27 자체음성 실패→`_구버전` 격리, **커밋 0 · 미커밋 437건**) · post1 1(`abc67b6`) · auto-trading 1(주간 매매 경과, bear 9거래일째 −0.47%) · lotto-predictor 1 / git 커밋 3개 저장소 (post1 abc67b6, skills da36aad, memories 9bcbab3).
- daily 페이지: concepts/daily/2026-10-25.md 생성.

## [2026-10-24] daily-sync | 인덱스 +339/+108, 레지스트리 45개 폴더 (변동 없음 — 신규 0, 이틀 연속), 크론 에러 24h 0건·96h 2건(전량 10-20 기분석, 신규 0 — 게이트웨이 재시작 효과 4일차), 작업 변경 480개
- 인덱스: 신규 339 / 갱신 108 (텍스트 없음 스킵 8), 총 13,994개 (원본 합계 3,004.2MB / index.db 586.2MiB·실측 614.7MB). 루트별 projects 11,216 / hermes 2,260 / documents 336 / wiki 182.
  - 전일 13,742 대비 **+252** — 신규 339에서 **고아 정리 87행 감소**가 반영된 순증. index.db 585.1→586.2MiB(+1.2MB), 원본 합계 +1.1MB. 오늘 변경이 전부 텍스트(md·py·json)라 어제의 +75.8MB(xlsx 백업) 같은 대용량 반입이 없었다.
  - `car-year-lookup/captures` **3,786행 / 본문 352.3MB = 전체 본문 427.0MB의 82.5%**(디스크 1.9GB) → "600MB 재돌파 시 EXCLUDE_PATHS" 조건 **3일 연속 초과**(614.7MB 실측). 제외 시 200MB대. **대표님 승인 대기**(크론은 정책 변경 안 함).
- 레지스트리: **45개 폴더 (git 19 / 로컬 26) — 신규 0** (이틀 연속 변동 없음 — 도구 도입 국면 종료, 기획·제작 국면).
- 크론 에러: 최근 24h **0건**, 96시간 **2건**(전량 10-20 발생분, 신규 0).
  - **✅ 게이트웨이 재시작 효과 4일차** — 10-20 08:51:30 기동 후 가동 **92.7시간**, 크론 산출물 FAILED 0건. `RecursionError` 재발 없음.
  - **대기 1건(오늘 판정)**: `주간-주식매매-진행경과-및-전망`(토 17:00) 10-17 `HTTP 429 Policy budget exceeded` 1회 실패(`failure_streak=1`) → **오늘 10-24 17:00 실행 결과로 판정**(이 동기화 05:31 이후 → 내일 보고 반영). 재발 시 시각 분산 또는 `fallback_providers` 검토.
  - **발행 운영**: 심해 A paused → **B 단독 3편/일**(17:00 업로드 → 20·21·22시 공개), 상담소 paused + 재개 예약 **10-28 06:00**. 변동 없음.
  - **남은 리스크**: 근본 코드 결함 미수정(설치본 2026-10-04 빌드) + 실패 이력 job retry 미설정 → **주 1회 게이트웨이 재시작** 예방 루틴(다음 권장일 **10-27** 전후).
  - **판정: 안정(4일 연속 에러 0)** — 조치 필요 없음.
- 작업 변경 480개: my-media-agent 357 (**프리비즈→감독 파이프라인 구축**: 전체지도·다중배우·공간연속성·머리비율 정본, 촬영계획→예측→자동편집 3단, 합격 게이트 9→13종 / **목소리 전달방식 확정** her=립싱크·rec=TTS만($0)·무대사=$0 + voice_swap(2.9배 절감)·voice_fit / **HeyGen 자체음성 실측 폐기**(F0 26~106Hz 불일관·영어 지어냄) / 심해 숏폼드라마 정본+콘티 편01~10 / 동화법률 13편 기획 / blockout_28 Blender 블록아웃), .hermes/skills 94파일·16커밋(프리비즈 교훈 회수·video-model-request-matrix·heygen-voice-endpoints), auto-trading 2(라이브 추적), lotto-predictor 2, post1 1.
  - git 커밋 4개 저장소: my-media-agent 20 · skills 16 · post1 1(`42f925b`) · memories 1(`fc02c76`).
- daily 페이지: concepts/daily/2026-10-24.md 생성

## [2026-10-23] daily-sync | 인덱스 +297/+44, 레지스트리 45개 폴더 (변동 없음 — 신규 0), 크론 에러 24h 0건·96h 3건(전량 10-20 기분석, 신규 0 — 게이트웨이 재시작 효과 3일차), 작업 변경 366개
- 인덱스: 신규 297 / 갱신 44 (텍스트 없음 스킵 6), 총 13,742개 (원본 합계 3,003.1MB / index.db 585.1MiB·실측 613.5MB). 루트별 projects 10,992 / hermes 2,235 / documents 334 / wiki 181.
  - 전일 13,447 대비 **+295**. index.db 583.1→585.1MiB(+2.1MB). 원본 합계 +75.8MB인데 DB는 +2.1MB — 신규 297개가 meta.json·analytics.json 계열 소형 파일이라 본문 증가가 작다.
  - `car-year-lookup/captures` **3,786행 / 본문 369.4MB = 전체 본문 447.0MB의 82.6%** → "600MB 재돌파 시 EXCLUDE_PATHS" 조건 **2일 연속 초과**(613.5MB). 제외 시 200MB대. **대표님 승인 대기**(크론은 정책 변경 안 함).
- 레지스트리: **45개 폴더 (git 19 / 로컬 26) — 신규 0** (전일 신규 3개 이후 첫 변동 없는 날 — 도구 도입 단계 종료, 제작 단계 진입 신호).
- 크론 에러: 최근 24h **0건**, 96시간 **3건**(전량 10-20 발생분, 신규 0).
  - **✅ 게이트웨이 재시작 효과 3일차** — 10-20 08:51:30 기동 후 가동 **68시간**, 크론 산출물 FAILED 0건. 재발 없음.
  - ✅ `daily-geek-hacker-news` **복구 확정**(10-22 08:01 `last_status=ok`, `failure_streak=0`) · ✅ `auto-trading-morning-briefing` ok 유지(streak 0).
  - **신규 관찰(경미)**: `주간-주식매매-진행경과-및-전망`(토 17:00)이 10-17 `HTTP 429 Policy budget exceeded` **1회 실패**(`failure_streak=1`)로 남아 있음 — 주간 잡이라 24/96h 창에 안 잡혀 이번이 첫 보고. 단일 실패·반복 아님 → **10-24(토) 17:00 결과로 판정**, 재발 시 시각 분산 또는 `fallback_providers` 검토.
  - **발행 운영**: 심해 A paused(10-21 지시) → **B 단독 3편/일**(17:00 업로드 → 20·21·22시 공개), 상담소 paused + 재개 예약 **10-28 06:00** 유지. 변동 없음.
  - **남은 리스크**: 근본 코드 결함 미수정(설치본 2026-10-04 빌드) + 실패 이력 job retry 미설정 → **주 1회 게이트웨이 재시작** 예방 루틴(다음 권장일 10-27 전후).
  - **판정: 안정(3일 연속 에러 0)** — 조치 필요 없음.
- 작업 변경 366개(원본 1,652): **my-media-agent 317·20커밋** — 윤서 실사 EP01~03 업로드용 마스터 완성(15.0·14.6·16.6초), **배우 연기 해결**("감정은 프롬프트가 아니라 감정이 실린 끝 앵커로 심는다"), **클립 이음새 3원칙**(15초 이하는 멀티샷 한 번 / 카메라 이동은 extend / 중복 프레임 1프레임 다듬기) + 도구 4종 신설(`check_seams.py`·`check_naturalness.py`·`heal_clip.py`·`blender_move.py`), **오픈라우터 카메라 통제 성공**($0.212 — `frame_images`=exact frame control vs `input_references`=느슨한 안내), 비용 구조 정정(청구 = 5초 블록 올림, HeyGen 요율 하드코딩 2.4배 오차 수정), 신규 시리즈 기획 2건(「웃기는 변호사」·유머-시리즈 위트반전) + 심해 30화 드라마 버전. / **car-year-lookup 4** — 대차내역 xlsx **시간 열 삽입 도구**(`insert_time_columns.py`, 원본 XML 직접 패치·sharedStrings 풀어 inlineStr 주입 + `verify_time_columns.py`). / **auto-trading 2** — 라이브 추적 갱신(국면 bear 유지). / **post1 1** — 개인사이트(`248deba`). / skills·memories 01:00 백업 각 1커밋.
- daily 페이지: concepts/daily/2026-10-23.md 생성

## [2026-10-22] daily-sync | 인덱스 +928/+124, 레지스트리 45개 폴더 (+3: blender-mcp·blender-vse-mcp·craft-clis), 크론 에러 24h 0건·96h 5건(전량 기분석 — 게이트웨이 재시작 효과 2일차, 재발 0), 작업 변경 1,079개
- 인덱스: 신규 928 / 갱신 124 (텍스트 없음 스킵 37), 총 13,447개 (원본 합계 2,927.3MB / index.db 583.1MiB·실측 611.4MB). 루트별 projects 10,723 / hermes 2,212 / documents 332 / wiki 180.
  - 전일 12,690 대비 **+757**. index.db 571.0→583.1MiB(+12.1). 원본 합계 +739MB는 **car-year-lookup inbox xlsx 백업 13개(각 ~56MB)** 때문 — 바이너리라 DB 영향 없음.
  - `car-year-lookup/captures` **3,786행 / 본문 352.3MB = 전체 본문 425.4MB의 82.8%** → "600MB 재돌파 시 EXCLUDE_PATHS" 조건 **초과**(611.4MB). 제외 시 200MB대. **대표님 승인 대기**(크론은 정책 변경 안 함).
- 레지스트리: **45개 폴더 (git 19 / 로컬 26) — 신규 3개**: `blender-mcp`(sandraschi/blender-mcp 클론), `blender-vse-mcp`(헤드리스 VSE MCP 신설), `craft-clis`(PhotoCraft 0.11.1·FilmCraft 0.9.0·VectorCraft 0.13.1 CLI).
- 크론 에러: 최근 24h **0건**, 96시간 **5건**(전량 10-18~10-20 기분석, 신규 0).
  - **✅ 게이트웨이 재시작 효과 검증** — 10-20 08:51:30 기동 후 가동 44시간, 재시작 이후 크론 산출물 누적 **137건 FAILED 0건**(10-21~10-22 실행 77건 전부 정상).
  - ✅ `auto-trading-morning-briefing` 복구(`last_status=ok`, `failure_streak=0`) · ✅ 1회성 재개 예약 2건 정상(심해 B 재개 06:05 → 본잡 10-21 17:00 completed·delivered / A 재개 12:00).
  - ⏳ `daily-geek-hacker-news`만 `last_status=error` 유지(10-20 실패분) → **10-22(목) 08:00 첫 재실행**으로 최종 복구 확인 예정.
  - **발행 운영**: 심해 A는 대표님 지시(10-21)로 **paused**(B와 공개 시각 겹침) → **B 단독 3편/일**(17:00 업로드 → 20·21·22시 공개), 상담소 paused + 재개 예약 **10-28 06:00** 활성. 중복 위험 없음.
  - **남은 리스크**: 근본 코드 결함 미수정(설치본 2026-10-04 빌드) + 실패 이력 job retry 미설정 → **주 1회 게이트웨이 재시작** 예방 루틴 권장(다음 권장일 10-27 전후).
  - **판정: 안정(재발 0)**
- 작업 변경 1,079개 (원본 2,288개 중): my-media-agent 468 (20커밋 — **신규 프로젝트 `심해-3년전-트레일러`**: 30편 완결 시리즈 15초 예고편(9:16·5초×3컷·Seedance 2.5) 스토리보드→클립 3개→자막/조립 배선, **사연카드 = PhotoCraft 하이브리드 패널 기본값**(620px·y1260·딤0.22, ASS 폴백), 인코딩 상향→정지화면 콘텐츠 결론으로 원복(+maxrate 9M 가드), FilmCraft vs ffmpeg Phase0 비교(5.2초/14.4MB vs 14.7초/23.0MB)·활용계획 승인 대기, 영상생성 모델 기준 검토(20종·Wan 3.0 $0.05/s), 대본 규칙(쉼표=호흡·인용 종결부호·34문장 교정), `.env` 추적 해제), blender-vse-mcp 3 (VSE MCP 15도구 신설 + README 함정), car-year-lookup 58 (표준화 3일차 — 표본 조회 세트·조회실패/X시리즈 CSV 4종·오인식 점검·작업보고서 md+docx), .hermes 71 (skills 50 — 발행 운영안·공개슬롯 20/21/22시·craft-apps-photo-film-vector 신설·blender-vse-video-editing 신설·중복 스킬 흡수(영상 7→3, 카드뉴스 4→2)), post1 1 / git 커밋 5개 저장소 (my-media-agent 20, blender-vse-mcp 3, skills 8, memories 1, post1 1)
- daily 페이지: concepts/daily/2026-10-22.md 생성

## [2026-10-21] daily-sync | 인덱스 +224/+72, 레지스트리 42개 폴더(변동 없음), 크론 에러 24h 2건·96h 6건(24h 전부 `RecursionError` — 게이트웨이 재시작으로 재발 0건, retry 미설정이 남은 리스크), 작업 변경 325개
- 인덱스: 신규 224 / 갱신 72 (텍스트 없음 스킵 11), 총 12,690개 (원본 합계 2,187.8MB / index.db 571.0MiB·실측 598.7MB). 루트별 projects 9,973 / hermes 2,208 / documents 330 / wiki 179.
  - 전일 12,468 대비 **+222**. index.db 569.4→571.0MiB(+1.6). 원본 합계 +176MB는 **car-year-lookup inbox xlsx 3개(185MB)** 때문 — 바이너리라 DB 영향 없음.
  - `car-year-lookup/captures` **3,785행 / 본문 369.3MB = 전체 본문 437.3MB의 84.5%** → "600MB 재돌파 시 EXCLUDE_PATHS" 조건 도달. 파일 삭제 없이 제외하면 200MB대. **대표님 승인 대기**.
- 레지스트리: 42개 폴더 (git 17 / 로컬 25) — **변동 없음**, 신규 0개.
- 크론 에러: 최근 24h **2건**, 96시간 **6건**, 원인 3종.
  - **`RecursionError` (에이전트 생성 단계·프레임워크)** — 10-20 08:00 `daily-geek-hacker-news`(3d0b92cb1d6e), 08:30 `auto-trading-morning-briefing`(82cb11d1c019), (96h 창) 10-20 00:10 심해 발행 A(94e321b817b7). 세 job 모두 `retry` 미설정.
  - 기존분: `HTTP 401` 키 만료 ×2 (10-18 06:00, 08:36 키 교체로 해소) · `HTTP 429` 예산 ×1 (10-17 17:00, 17:03 재시도 복구).
  - **✅ 전일 조치 필요 1번(게이트웨이 재시작) 이행 확인** — 10-20 08:51:30 SIGTERM → 08:51:31 재기동(부모 pid 838, 14일 17시간 무재시작 종료). 현재 가동 20시간 40분, 재시작 후 크론 산출물 **60건 중 FAILED 0건** → 프록시 체인 초기화 확인.
  - **대표님 조치**: 심해 발행 **A/B 분리 신설**(A 06:00 업로드→12:00·12:15·12:30 공개 / B 17:00→18:00·18:15·18:30), **상담소 발행 신설**(06:00→12:00·18:00·21:30, 심해 30편 완주까지 paused). 본잡 3개 모두 paused, **1회성 재개 예약 3건**(B 10-21 06:05 · A 10-21 12:00 · 상담소 10-25 06:00)만 활성 → 중복 발행 위험 없음.
  - **남은 리스크**: 근본 코드 결함 미수정(설치본 2026-10-04 빌드) → 가동일수 누적 시 재발. **주 1회 게이트웨이 재시작** + 실패 3종 job에 **지연 재시도 1회** 권장. `daily-geek-hacker-news` 10-20 실패분은 아직 미복구(다음 10-22 08:00), `auto-trading-morning-briefing`은 10-21 08:30 결과로 복구 확정.
  - 집계자 자기 점검: `llm-wiki-daily-sync`(28ea8625654b) 직전 실행 상태 ok, 10-19 실패분 복원 완료 상태 유지.
  - **판정: 재시작 완료 · 재발 감시 중(주의)**
- 작업 변경 325개 (원본 1,044개 중): my-media-agent 256 (20커밋 — 상담소 EP01 제작(29.8초·$0.054)·EP02~03 대본 확정·30화 재편성(1의뢰인=3편), 화면 등장 2인 고정 + 의뢰인 비노출, 사연 카드·편당 대장, 이미지 글자 금지·일관성 레퍼런스, 회차 마감 도구화, 유료 승인 사전 게이트, 발행 슬롯 간격 --step, 인증만료·시리즈 해석 버그 2건, /keys 화면, 대본 규칙 2층 분리·첫 문장 반복 차단), car-year-lookup 14 (표준화 2일차 — 기준시트·빈도/사유 분석·검토 CSV·보고서+기준서, xlsx 3개 반입), .hermes 51 (야간 백업 2, config/jobs.json, state), auto-trading 2 (라이브 리포트), post1 1 (db894f5), work 1 (llm_budget.json) / git 커밋 4개 저장소 (my-media-agent 20, post1 1, skills 1, memories 1)
- daily 페이지: concepts/daily/2026-10-21.md 생성

## [2026-10-20] daily-sync | 인덱스 +156/+231, 레지스트리 42개 폴더(변동 없음), 크론 에러 24h 1건·96h 7건(신규 `RecursionError` 1건 = 프레임워크·조치 필요), 작업 변경 412개
- 인덱스: 신규 156 / 갱신 231 (텍스트 없음 스킵 13), 총 12,468개 (원본 합계 2,011.4MB / index.db 569.4MB). 루트별 projects 9,771 / hermes 2,190 / documents 329 / wiki 178.
  - 전일 12,401 대비 +67. index.db 568.2→569.4MB(+1.2MB). `car-year-lookup/captures` 3,785행 = 본문 352.2MB로 **전체 본문 416.2MB의 84.6%** (600MB 임박, EXCLUDE_PATHS 후보 유지).
- 레지스트리: 42개 폴더 (git 17 / 로컬 25) — **변동 없음** (어제 신규 `work` 포함, 신규 0개).
- 크론 에러: 최근 24h **1건**, 96시간 **7건**, 원인 4종.
  - **신규 유형 — `RecursionError: maximum recursion depth exceeded`** (10-20 00:10 `심해 발행 진행 — 매일 00:10 다음 6편 비공개 업로드+예약`, 94e321b817b7).
    실패 지점은 job 본문이 아니라 **에이전트 생성 단계**: `_construct_cron_agent → _setup_logging → _line_buffer_piped_stdout → getattr(stream,'line_buffering')` 에서
    `process_bootstrap.__getattr__` ↔ `thread_scoped_output.__getattr__` 상호 위임으로 프레임 2배 소모. 게이트웨이 10-05 12:07부터 **14일 17시간 무재시작** → stdout 프록시 체인 누적이 원인(로그상 최초 발생).
    job은 10-19 23:14 생성, **성공 이력 0회**(failure_streak=1, retry 없음) → **10-20 예약 발행 6편 실제 누락**.
  - 기존 6건: `401` 키 만료 ×2 (10-18 06:00 Wiki Git Backup·personal site — 08:36 키 교체로 해소), `429` 예산 ×1 (10-17 17:00 주간주식 → 17:03 복구), `403` 모델차단 ×3 (10-16 16:00 ×2·20:00 로또 → 전부 재시도 복구).
  - 집계자 자기 점검: `llm-wiki-daily-sync`(28ea8625654b) 직전 실행 10-19 정상. 10-18 실패분은 10-19 실행에서 복원 완료.
  - **조치 필요** — ①게이트웨이 재시작(누적 프록시 체인 초기화) ②`심해 발행 진행` 수동 1회 재실행(오늘 몫 6편) ③해당 job에 지연 재시도 추가 ④upstream 수정(현 설치본 2026-10-04 빌드, 미포함).
- 작업 변경 412개 (원본 1,800개 중): my-media-agent 350 (20커밋 — 심해 시리즈 제작·검수 277파일, 발행 파이프라인 정비(다음 N편 자동 발행·예약 안전화·[EP번호]·재생목록·AI 사용 공개 실측), 신규 '기억 복원 상담소' 기획·캐릭터시트·30화 편성·대본 생성기 재작성 루프, 품질 게이트), .hermes 46 (local-video-production references 12개 신규/개편 + SKILL.md 9개 갱신, 야간 백업 2, memories), car-year-lookup 12 (xlsx 표준차량모델·표준열 개선 + 백업 3), auto-trading 2, post1 1 / git 커밋 4개 저장소 (my-media-agent 20, post1 1, skills 1, memories 1)
- daily 페이지: concepts/daily/2026-10-20.md 생성

## [2026-10-19] daily-sync | 인덱스 +1,339/+80, 레지스트리 42개 폴더 (+1 work), 크론 에러 24h 2건·96h 6건(전부 프로바이더 4xx, 401 키 만료 3건은 조치 필요), 작업 변경 1,441개
- 인덱스: 신규 1,339 / 갱신 80 (텍스트 없음 스킵 24), 총 12,401개 (FTS 12,401, 원본 합계 2,009.6MB / index.db 568.2MB). 루트별 projects 9,730 / hermes 2,169 / documents 326 / wiki 176.
  - 전일 11,159 대비 +1,242 — 변경 창이 **이틀치**(10-18 05:30 실행 실패)라 10-18·10-19 분이 합산 유입. index.db 557.7→568.2MB(+10.5MB).
  - **index.db 최대 용량원 = `car-year-lookup/captures`**: 3,785개 HTML(디스크 1.9GB)이 본문 352MB로 전체 본문(415MB)의 85%. 10-16 로그의 "600MB 재돌파 시 EXCLUDE_PATHS 검토" 조건에 근접(568MB) → 제외 후보 1순위. 잡음 후보 2순위 `.hermes/browser-profile/**` 33행.
- 레지스트리: 42개 폴더 (git 17 / 로컬 25) — **+1 신규: `work`** (LLM 예산 추적 단일 파일 `llm_budget.json`). my-media-agent 최근 커밋 10-19, post1 10-17.
- 크론 에러: 최근 24h 2건 / 96시간 6건, 원인 3종 — `HTTP 401` 키 만료 3건(10-18 05:30 llm-wiki-daily-sync **자신 포함**, 06:00 Wiki Git Backup·personal site 갱신), `HTTP 429 Policy budget exceeded` 1건(10-17 17:00 주간-주식매매 → 17:03 복구), `HTTP 403 Model access is disabled` 2건(10-16 16:00 주식분석·자동매매브리핑 → 20:10/20:13 복구).
  - 전부 업스트림 4xx, 로컬 스크립트 결함 0건. 401은 08:36 `auth.json` 키 교체로 해소(자동 복구 불가 유형).
  - 개선 제안: ①`fallback_providers` 등록(빈 배열, 401/403/429 자동 우회) ②키 만료 알림 ③집계자(llm-wiki-daily-sync) 자기 실패 사각지대 보완 ④17:00대 무거운 job 시각 분산.
  - **조치 필요** — 401 3건은 재시도로 안 풀리고 사람이 키를 교체해야 복구되며, 10-18 daily 페이지가 하루 공백이 됐다(10-19 실행에서 복원).
- 작업 변경 1,441개 (창 5,069개 중): my-media-agent 1,358 (창 전체 **207커밋** — 무료 음악 생성기 v1~v5·유튜브 보관함 12곡·스튜디오 대확장(프리셋·시네마룩·인트로엔딩·비용탭·연속재생)·사진 여러 장→영상·동적 자막·프리비즈 자체 구현(블렌더 없이 평면도+3D 와이어프레임)·EP20·22·23·28), .hermes 79 (스킬 신설 2: reverse-engineer-anything·local-tool-web-shell, 보강 6 + music-sourcing-and-licensing 신규, 야간 백업 2일치, config.yaml 00:30, 크론 기록), post1 1 (d4049e2), auto-trading 1 (주간 리포트), lotto-predictor 1, work 1 / git 커밋 4개 저장소
- daily 페이지: concepts/daily/2026-10-19.md 생성 + **2026-10-18.md 복원**(전일 실패분, 이틀치 창으로 재구성)

## [2026-10-17] daily-sync | 인덱스 +222/+60, 레지스트리 41개 폴더, 크론 에러 3건(동일 원인 1건·재시도 복구), 작업 변경 345개
- 인덱스: 신규 222 / 갱신 60 (텍스트 없음 스킵 17), 총 11,159개 (FTS 11,159, 원본 합계 1,998.4MB / index.db 557.7MB). 루트별 projects 8,550 / hermes 2,109 / documents 325 / wiki 175.
  - 전일 10,942 대비 +217 — my-media-agent 장면·캐릭터 이미지, car-year-lookup 백업 xlsx, 스킬 스크립트 동시 유입. index.db 557.7MB(전일 556MB, +1.7MB) 완만 증가.
- 레지스트리: 41개 폴더 (git 17 / 로컬 24) — 전일과 동일, **신규 폴더 없음**. 변동은 파일 수(car-year-lookup 5,706→5,736, lotto-predictor 19→21).
- 크론 에러 3건 — 전부 `HTTP 403 Model access is disabled`(opencode-go 프로바이더 모델 접근 차단), 10-16 16:00 Daily Stock Analysis / 16:00 auto-trading-evening-briefing / 20:00 로또-주간-예측-알림.
  - 세 건 모두 **재시도로 복구**(20:03·20:10·20:13 정상 산출물). 96시간 창에서 해당 4시간 외 에러 0건 → 단일 시간대 프로바이더 장애(반복 패턴 아님).
  - 개선 제안: `fallback_providers`가 빈 배열 → 대체 프로바이더 1개 등록 시 403 유형 자동 우회(근본 조치). 재시도 규칙 목록에 403 명시.
- 작업 변경 345개: my-media-agent 233 (20커밋 — 법률 사례 홍보 파이프라인 신설·캐릭터 시트 고정, 사례 002 제작 기준, 1:1 카드·쇼츠 가독성 5커밋, HeyGen 480p 요율 실측 정본화(3.5배 과대계산 교정), 카메라 무브·매치컷 $0 개선, 승격 480p+업스케일 3경로), car-year-lookup 30 (증빙 기반 판정·모델 표준화·OOXML 직접 패치 + 단계별 백업 4개), .hermes 77 (스킬 4개 신설: legal-case-promo·shortform-video-layout(+스크립트 2)·vehicle-model-standardization·legacy-xlsx-xml-patching / 보강 6개, Home Assistant 플러그인 신설 13파일, 야간 백업 411135f·c30efb8, config.yaml 20:02 403 대응, 크론 기록·park_watch·kanban), auto-trading 2 (실전 라이브 추적, bear·총자산 472,933), lotto-predictor 2 (1246회차·추적 15회차), post1 1 (6321e9d) / git 커밋 4개 저장소
- daily 페이지: concepts/daily/2026-10-17.md 생성

## [2026-10-16] daily-sync | 인덱스 +93/+19, 레지스트리 41개 폴더 (+1 my-media-agent), 크론 에러 0건, 작업 변경 193개
- 인덱스: 신규 93 / 갱신 19 (텍스트 없음 스킵 0), 총 10,942개 (FTS 10,942, 원본 합계 1,990.8MB / index.db 556MB). 루트별 projects 8,367 / hermes 2,078 / documents 323 / wiki 174.
  - 전일 10,849 대비 +93 — my-media-agent 신설 + 스킬 references 대량 생성분. index.db 556MB(전일 554.9MB) — 600MB 재돌파 시 `car-year-lookup/captures` EXCLUDE_PATHS 검토.
  - `build_index.py --stats` 라벨 수정: `SUM(size)`(원본 합계)를 DB 크기처럼 표기하던 것을 `원본 합계 …MB, index.db …MB`로 분리(실제 DB 실측 출력).
- 레지스트리: 41개 폴더 (git 17 / 로컬 24) — **+1 신규: `my-media-agent`** (git, justfly32/my-media-agent, 최근 커밋 10-16). 2일 연속 신규 폴더(diet-calc → my-media-agent).
- 크론 에러 0건 — 11일 연속 정상(10-05 ImportError 조치 후 회귀 없음).
- 작업 변경 193개: my-media-agent 107 (20커밋 — 쇼츠 시리즈 모드, 일관성 유지 모드+로컬 자동 점검, TTS 호흡·쉼·간격 난수화, project.json/meta.json 이력, /clean·/manual·/help·/set·/status, MarkupError·먹싱 버그 수정), .hermes 31 (스킬 4개 신설: ai-media-consistency·third-party-api-integration·install-github-python-app·interactive-cli-surface / 보강: local-video-production·stock-analysis-pipeline·paid-batch-operations·daily-memory-notion, 야간 백업 e7f85af·6cf015f, 크론 기록), auto-trading 2 (실전 라이브 추적, bear 국면 총자산 4,727,707), park-empty-watch 2, post1 1 (3a7fd19) / git 커밋 4개 저장소
- daily 페이지: concepts/daily/2026-10-16.md 생성

## [2026-10-15] daily-sync | 인덱스 +16/+15, 레지스트리 40개 폴더 (+1 diet-calc), 크론 에러 0건, 작업 변경 45개
- 인덱스: 신규 16 / 갱신 15 (텍스트 없음 스킵 4), 총 10,849개 (FTS 10,849, 1,990.1MB). 루트별 projects 8,292 / hermes 2,063 / documents 321 / wiki 173
  - 전일 10,840 대비 +9 순증. index.db 554.9MB(581,820,416 bytes, 전일 554MB) — 고아 정리·VACUUM 자동 수행 후에도 소폭 증가, 600MB 재돌파 시 `car-year-lookup/captures` EXCLUDE_PATHS 검토.
- 레지스트리: 40개 폴더 (git 16 / 로컬 24) — **+1 신규: `diet-calc`** (로컬 12개 파일, 10-11 신규 3건 이후 약 4일 만). post1 최근 커밋일만 10-13→10-14.
- 크론 에러 0건 — 10일 연속 정상(10-05 ImportError 조치 후 회귀 없음).
- 작업 변경 45개: diet-calc 12 (신규 단일페이지 식단·영양 계산기 53,797건 DB + korean-nutrition-db 스킬 신규), stock-analysis-pipeline 스킬 갱신(SKILL.md + 2026-10-14 세션노트), auto-trading 2 (실전 라이브 추적 15:45), park-empty-watch 2, post1 1 (7d5a14e), .hermes 운영 30 (야간 백업·크론 기록·curator) / git 커밋 3개 저장소 (post1 7d5a14e, skills 599ee59, memories e71fce0)
- daily 페이지: concepts/daily/2026-10-15.md 생성

## [2026-10-14] daily-sync | 인덱스 +5/+12, 레지스트리 39개 폴더, 크론 에러 0건, 작업 변경 24개
- 인덱스: 신규 5 / 갱신 12 (텍스트 없음 스킵 0), 총 10,840개 (FTS 10,840, 1,961MB). 루트별 projects 8,283 / hermes 2,066 / documents 319 / wiki 172
  - 전일 10,835 대비 +5 — car-year-lookup captures 대량 유입(10-13) 이후 정상 증분으로 복귀. index.db 554MB(전일 580MB, 소폭 감소 — 고아 정리 + VACUUM 자동 수행).
- 레지스트리: 39개 폴더 (git 16 / 로컬 23) — 전일과 동일, 신규 폴더 없음 (post1 최근 커밋일만 10-12→10-13 갱신)
- 크론 에러 0건 — 9일 연속 정상(10-05 ImportError 조치 후 회귀 없음).
- 작업 변경 24개: stock-analysis-pipeline 스킬 갱신(SKILL.md 88KB + 2026-10-13 세션노트, kanban stock-analysis 보드), auto-trading 2 (실전 라이브 추적 15:45), park-empty-watch 2 (park_watch 로그/상태), post1 1 (8e6b8c7 개인사이트), .hermes 운영 21 (야간 백업·크론 기록·curator ledger) / git 커밋 3개 저장소 (post1 8e6b8c7, skills e18b994, memories 87462c5)
- daily 페이지: concepts/daily/2026-10-14.md 생성

## [2026-10-13] daily-sync | 인덱스 +3,489/+24, 레지스트리 39개 폴더, 크론 에러 0건, 작업 변경 3,513개
- 인덱스: 신규 3,489 / 갱신 24 (텍스트 없음 스킵 1,644) / 총 10,835개 파일 (FTS 10,835, 1,961MB). 루트별 projects 8,283 / hermes 2,064 / documents 317 / wiki 171
  - 전일 7,346 대비 +3,489 — **대부분 car-year-lookup/captures 증빙 자료(5,549개, HTML 3,785+JPG 1,764, 1.9GB) 한 번에 유입** (12일 20:00 이후 생성). 실제 작업 산출물이라 bloat 아님. 단 index.db 580MB로 급증 — 10-05 정리(590→93MB) 후 최대치. 추후 DB 비대 시 EXCLUDE_PATHS에 `car-year-lookup/captures` 추가 고려.
- 레지스트리: 39개 폴더 (git 16 / 로컬 23) — 전일과 동일, 신규 폴더 없음
- 크론 에러 0건 — 8일 연속 정상(10-05 ImportError 조치 후 회귀 없음).
- 작업 변경 3,513개: car-year-lookup 3,512 (captures 증빙 5,549개 + 열람/업로드/검증 임시 스크립트 + 연식캡처현황 CSV), auto-trading 2 (실전 라이브 추적), post1 1 (db0cb62 개인사이트) / git 커밋 3개 저장소 (post1 db0cb62, skills 4960d8a, memories dce14ab)
- daily 페이지: concepts/daily/2026-10-13.md 생성

## [2026-10-12] daily-sync | 인덱스 +41/+22, 레지스트리 39개 폴더, 크론 에러 0건, 작업 변경 79개
- 인덱스: 신규 41 / 갱신 22 (텍스트 없음 스킵 12) / 총 7,346개 파일 (FTS 7,346, 390.7MB). 루트별 projects 4,801 / hermes 2,061 / documents 314 / wiki 170
  - 전일 7,305 대비 +41 — 정상 증분 (projects 기반 확장, bloat 아님)
- 레지스트리: 39개 폴더 (git 16 / 로컬 23) — 전일과 동일, 신규 폴더 없음
- 크론 에러 0건 — 7일 연속 정상(10-05 ImportError 조치 후 회귀 없음).
- 작업 변경 79개: build-plan 12커밋 (로컬 AI 제거→opencode-go 단일 백엔드, Vercel 서버리스 api/ai.ts 배포 정상화 glm-5.3-flash, LLM 설정 화면·자료실 탭·더블클릭 실행), sangga-tax-calc 20파일 (상가 세무 가이드 15종), post1 1 (9e6d32e), geomdan-design-contract 2, auto-trading 1 (주간 리포트) / git 커밋 4개 저장소 (build-plan 12, post1 9e6d32e, skills fb45550, memories e47cc38)
- daily 페이지: concepts/daily/2026-10-12.md 생성

## [2026-10-11] daily-sync | 인덱스 +79/+16, 레지스트리 39개 폴더, 크론 에러 0건, 작업 변경 12개
- 인덱스: 신규 79 / 갱신 16 (텍스트 없음 스킵 5) / 총 7,305개 파일 (FTS 7,305, 390.3MB). 루트별 projects 4,771 / hermes 2,051 / documents 314 / wiki 169
  - 전일 7,226 대비 +79 — 대부분 build-plan 신규 폴더(세금 레이어 소스·테스트) 유입, bloat 아님
- 레지스트리: 39개 폴더 (git 16 / 로컬 23) — 전일 36 대비 **+3 신규**
  - build-plan (git, justfly32/build-plan) — 10-10 세금 레이어 + 로컬 AI 백엔드 통합 (11커밋)
  - geomdan-design-contract (local) — 인천 검단구 표준 반영
  - sangga-tax-calc (local) — 상가주택 세금 계산기 (build-plan 세금 레이어와 동일 도메인 — 정본 구분 확인 권장)
- 크론 에러 0건 — 6일 연속 정상(10-05 ImportError 조치 후 회귀 없음).
- 작업 변경 12개: build-plan 11커밋 (로컬 AI 우선 전환·세금 레이어·인쇄리포트 세금 세부담, test:report 14항목 통과), post1 1 (5eb1e34) / git 커밋 4개 저장소 (build-plan 11, post1 5eb1e34, skills 14046ba, memories 522385b)
- daily 페이지: concepts/daily/2026-10-11.md 생성

## [2026-10-10] daily-sync | 인덱스 +17/+21, 레지스트리 36개 폴더, 크론 에러 0건, 작업 변경 48개
- 인덱스: 신규 17 / 갱신 21 (텍스트 없음 스킵 3) / 총 7,226개 파일 (FTS 7,226, 389.0MB). 루트별 projects 4,705 / hermes 2,040 / documents 313 / wiki 168
  - 전일 7,209 대비 +17 — 정상 증분, bloat 없음
- 레지스트리: 36개 폴더 (git 15 / 로컬 21) — 전일과 동일, 신규 폴더 없음
- 크론 에러 0건 — 5일 연속 정상(10-05 PYTHONPATH 조치 후 회귀 없음).
- 작업 변경 48개(요약 48개): car-year-lookup 13 (연식범위 추정 CSV 재생성·무료사유판별 v2·별지대차내역 재작성·최종보고 md — 사고차 배치 정리 단계), lotto-predictor 2, post1 1 (f5b2768) / git 커밋 3개 저장소 (post1 f5b2768, skills 6e48fef, memories 3d5e5f5)
- daily 페이지: concepts/daily/2026-10-10.md 생성

## [2026-10-09] daily-sync | 인덱스 +389/+20, 레지스트리 36개 폴더, 크론 에러 0건, 작업 변경 576개
- 인덱스: 신규 389 / 갱신 20 (텍스트 없음 스킵 163) / 총 7,209개 파일 (FTS 7,209, 388.8MB, index.db 디스크 144.5MB). 루트별 projects 4,694 / hermes 2,037 / documents 311 / wiki 167
  - 전일 6,840 대비 +369: 대부분 car-year-lookup 증빙(captures 원본/열람용 HTML 373 + jpg + 발송 zip) — 실제 산출물로 인한 정상 성장, bloat 아님
- 레지스트리: 36개 폴더 (git 15 / 로컬 21) — 전일과 동일, 신규 폴더 없음
- 크론 에러 0건 — 4일 연속 정상(10-05 PYTHONPATH 조치 후 회귀 없음).
- 작업 변경 576개(요약 443개): car-year-lookup 409 (사고차 214대 카히스토리 조회 완료 — 성공 152/불가 62/시트중복 4, 포인트 15,200P, 증빙 6종 zip 발송 패키징, 무료 폐차·침수 조회로 불가분 이월), auto-trading 2 (10-08 15:45 장후 코어 라이브 갱신), post1 1(car-year-lookup 증빙 캡처 385개는 captures/ 하위) / git 커밋 3개 저장소 (post1 fc78f6f, skills c86a2f4, memories 05860f5)
- daily 페이지: concepts/daily/2026-10-09.md 생성

## [2026-10-08] daily-sync | 인덱스 +44/+25, 레지스트리 36개 폴더, 크론 에러 0건, 작업 변경 116개
- 인덱스: 신규 44 / 갱신 25 (텍스트 없음 스킵 0) / 총 6,840개 파일 (FTS 6,840, 222.9MB, index.db 디스크 97.2MB). 루트별 projects 4,332 / hermes 2,033 / documents 309 / wiki 166
  - 전일 6,999 대비 -159: 색인 대상은 순증(+69)이나 prune_missing이 디스크에서 사라진 `~/.hermes` 파일(hermes 2,200→2,033) 고아 행을 정리한 결과 — 정상 동작
- 레지스트리: 36개 폴더 (git 15 / 로컬 21) — 전일과 동일, 신규 폴더 없음
- 크론 에러 0건 — 3일 연속 정상(10-05 PYTHONPATH 오염 조치 후 회귀 없음).
- 작업 변경 116개(요약 92개): shorts-forge 56 (웹 UI 전환 — webapp.py·비밀번호 게이트·퀵터널, 삭제/휴지통·기록 삭제, 완료 텔레그램 알림, 설명란을 기획서로, 시각 없는 기획서 자동 구간, 원본 구간만 시작점, 20초 기본, ffmpeg 스케줄러 멈춤 방지), auto-trading 2 (10-07 15:45 장후 코어 라이브 갱신), post1 1 / git 커밋 4개 저장소 (shorts-forge 13커밋 a27d42a~ccf7567, post1 4046cc0, skills 820252d, memories d72858d)
- daily 페이지: concepts/daily/2026-10-08.md 생성

## [2026-10-07] daily-sync | 인덱스 +37/+14, 레지스트리 36개 폴더, 크론 에러 0건, 작업 변경 101개
- 인덱스: 신규 37 / 갱신 14 (텍스트 없음 스킵 0) / 총 6,999개 파일 (FTS 6,999, 223.8MB, index.db 디스크 98.7MB). 루트별 projects 4,327 / hermes 2,200 / documents 307 / wiki 165
- 레지스트리: 36개 폴더 (git 15 / 로컬 21) — **신규 1개: `shorts-forge`** (유튜브 롱폼 → 쇼츠 자동 생성)
- 크론 에러 0건 — 10-05 PYTHONPATH 오염(ImportError 2건) 조치(4e3da5d) 후 이틀 연속 정상, 회귀 없음 확인
- 작업 변경 101개(요약 73개): shorts-forge 50 (기획서 컷 → 롱폼 자막에서 쇼츠 후보·제목·대본 자동 생성, whisper 로컬 음성인식, 인용 검증, 내레이션 TTS+문장 자막, 알파컷 기능), auto-trading 2 (10-06 15:45 장후 코어 라이브 갱신), post1 1 / git 커밋 4개 저장소 (shorts-forge 9커밋 2f20445~0fead9d, post1 b72aa59, skills 80c74bf, memories f470245)
- daily 페이지: concepts/daily/2026-10-07.md 생성

## [2026-10-06] daily-sync | 인덱스 +7/+19, 레지스트리 35개 폴더, 크론 에러 2건, 작업 변경 43개+
- 인덱스: 신규 7 / 갱신 19 (텍스트 없음 스킵 0) / 총 6,961개 파일 (FTS 6,961). 루트별 projects 4,297 / hermes 2,195 / documents 305 / wiki 164
  - 총계 감소(17,380→6,961)는 정상: 커밋 34d9bb4에서 앱 소스·툴체인(hermes-agent/installs/tools) 색인 제외 + FTS external-content 전환 (index.db 590MB→93MB)
- 레지스트리: 35개 폴더 (git 14 / 로컬 21) — 전일과 동일, 신규 폴더 없음
- 크론 에러 2건 (동일 원인 1건의 파급): auto-trading-intraday-alpha-pm(10-05 14:00), auto-trading-live-afterhours-core(10-05 15:45) — Hermes PYTHONPATH(3.14 site-packages)가 venv(3.11) numpy/pandas를 가려 ImportError. 커밋 4e3da5d로 이미 차단(10-05 16:02), 10-06 실행으로 회귀 검증 필요 — 3건 이상 반복 패턴은 아님
- 작업 변경 43개+ (요약 기준): auto-trading 39 (PYTHONPATH 차단, no-write 가드 검사 스크립트, 추이 CSV 무결성 문서, 라이브 추적 갱신), post1 1, pc-llm-dashboard 2, MI8_project 1 / git 커밋 5개 저장소 (post1 23697c3, auto-trading aab02c3·4e3da5d, memories 655eaea, skills 29b72bd, hermes-agent 14)
- daily 페이지: concepts/daily/2026-10-06.md 생성

## [2026-10-04] daily-sync | 인덱스 +4/+7, 레지스트리 35개 폴더, 크론 에러 0건, 작업 변경 15개
- 인덱스: 신규 4 / 갱신 7 / 총 17,377개 파일 (FTS 17,118, 357.6MB)
- 레지스트리: 35개 폴더 (git 14 / 로컬 21) — 전일과 동일, 신규 폴더 없음
- 크론 에러 0건 — 안정 유지, 정상.
- 작업 변경 15개: post1 1 (커밋 b7293dc), auto-trading 1 (주간 매매 경과 리포트), lotto-predictor 1, .hermes 12 (memory 백업·cron 상태·kanban) / git 커밋 2개 저장소 (post1 b7293dc, memories 7bf243d)
- daily 페이지: concepts/daily/2026-10-04.md 생성

## [2026-09-30] daily-sync | 인덱스 +11/+24, 레지스트리 35개 폴더, 크론 에러 0건, 작업 변경 39개
- 인덱스: 신규 11 / 갱신 24 / 총 17,346개 파일 (FTS 17,087, 357.4MB)
- 레지스트리: 35개 폴더 (git 14 / 로컬 21) — 전일과 동일, 신규 폴더 없음
- 크론 에러 0건 — 4일 연속 크론 안정 유지, 정상.
- 작업 변경 39개: auto-trading 12 (장후 코어 주문 81→71 전환 + NH 필수 필드 + 성과 기준자본 분리), post1 1 (커밋 c041577), .hermes 26 / git 커밋 3개 저장소 (post1 c041577, auto-trading 3개 8f44c26·8343f9c·116decf, memories 2b82997)
- daily 페이지: concepts/daily/2026-09-30.md 생성

## [2026-09-23] daily-sync | 인덱스 +27/+74, 레지스트리 34개 폴더, 크론 에러 0건, 작업 변경 110개
- 인덱스: 신규 27 / 갱신 74 / 총 17,094개 파일 (FTS 16,838, 352.8MB)
- 레지스트리: 34개 폴더 (git 13 / 로컬 21) — 전일과 동일, 신규 폴더 없음 (post1 커밋 09-22, car-year-lookup 로컬 파일 수 10→31 증가)
- 크론 에러 0건 — 전일(09-22) card-news-supabase-sync curl 타임아웃은 재발 없음, 정상.
- 작업 변경 110개: MI8_project 55 (카드뉴스 md 발행), car-year-lookup 20 (카히스토리 직접조회 flood check + 기웅 fill + 피해차량 연식추정 CSV v2), auto-trading 2, post1 1, .hermes 32 / git 커밋 2개 저장소 (post1 e6908b1, memories a8ef8e0)
- daily 페이지: concepts/daily/2026-09-23.md 생성

## [2026-09-15] daily-sync | 인덱스 +6/+66, 레지스트리 34개 폴더, 크론 에러 3건, 작업 변경 76개
- 인덱스: 신규 6 / 갱신 66 / 총 17,031개 파일 (FTS 16,775, 351.8MB)
- 레지스트리: 34개 폴더 (git 13 / 로컬 21) — 전일과 동일, 신규 폴더 없음
- 크론 에러 3건 — 전부 card-news-supabase-sync (20:50/02:02/03:18) 상태 정리 단계 curl DELETE 10s 타임아웃. 발행·업로드·SEO는 성공하고 cleanup만 실패. 조치 필요.
- 작업 변경 76개: MI8_project 55 (카드뉴스 md 발행), auto-trading 2, post1 1 (git 커밋 bd910d8), .hermes 18 / git 커밋 2개 저장소 (post1 bd910d8, memories 9844886)
- daily 페이지: concepts/daily/2026-09-15.md 생성

## [2026-09-14] daily-sync | 인덱스 +3/+149, 레지스트리 34개 폴더, 크론 에러 0건, 작업 변경 159개
- 인덱스: 신규 3 / 갱신 149 / 총 17,025개 파일 (FTS 16,769, 351.7MB)
- 레지스트리: 34개 폴더 (git 13 / 로컬 21) — 전일과 동일, 신규 폴더 없음
- 크론 에러 0건 — 정상. (4일 연속 에러 0건으로 안정 상태 유지)
- 작업 변경 159개: MI8_project 141 (카드뉴스 md 54 + .seo.json 93 등), auto-trading 1 (주간 시장 분석 보고), post1 1 (git 커밋 6bbae10), .hermes 16 / git 커밋 2개 저장소 (post1 6bbae10, memories 1e814bd)
- daily 페이지: concepts/daily/2026-09-14.md 생성

## [2026-09-13] daily-sync | 인덱스 +6/+64, 레지스트리 34개 폴더, 크론 에러 0건, 작업 변경 78개
- 인덱스: 신규 6 / 갱신 64 / 총 17,022개 파일 (FTS 16,766, 351.7MB)
- 레지스트리: 34개 폴더 (git 13 / 로컬 21) — 전일과 동일, 신규 폴더 없음
- 크론 에러 0건 — 정상. (3일 연속 에러 0건으로 안정 상태)
- 작업 변경 78개: MI8_project 53 (카드뉴스 md 발행), auto-trading 1 (주간 매매 경과 보고), lotto-predictor 1, post1 1 (git 커밋 a4b686a), .hermes 22 / git 커밋 2개 저장소 (post1 a4b686a, memories a1fb6ef)
- daily 페이지: concepts/daily/2026-09-13.md 생성

## [2026-09-12] daily-sync | 인덱스 +7/+66, 레지스트리 34개 폴더, 크론 에러 0건, 작업 변경 79개
- 인덱스: 신규 7 / 갱신 66 / 총 17,016개 파일 (FTS 16,760, 351.6MB)
- 레지스트리: 34개 폴더 (git 13 / 로컬 21) — 전일과 동일, 신규 폴더 없음
- 크론 에러 0건 — 정상. (전일 card-news-supabase-sync PUT 타임아웃은 재발 없음)
- 작업 변경 79개: MI8_project 52 (카드뉴스 md 발행), auto-trading 4, lotto-predictor 2, post1 1 (git 커밋 85b05a6), .hermes 20 / git 커밋 2개 저장소 (post1 85b05a6, memories 3fec7b9)
- daily 페이지: concepts/daily/2026-09-12.md 생성

## [2026-09-11] daily-sync | 인덱스 +8/+70, 레지스트리 34개 폴더, 크론 에러 1건, 작업 변경 84개
- 인덱스: 신규 8 / 갱신 70 / 총 17,009개 파일 (FTS 16,753, 351.5MB)
- 레지스트리: 34개 폴더 (git 13 / 로컬 21) — 전일과 동일, 신규 폴더 없음
- 크론 에러 1건 (card-news-supabase-sync 04:30 상태 동기화 PUT curl 타임아웃 10초) — 빌드/SEO/naver_blog 업로드는 정상, 마지막 status.json PUT만 실패. 09-10의 bs4 50건은 해소됨.
- 작업 변경 84개: MI8_project 53 (카드뉴스 md 신규), auto-trading 4, post1 1 (git 커밋 17a9de1), .hermes 26 / git 커밋 2개 저장소 (post1 17a9de1, memories 12a817c)
- daily 페이지: concepts/daily/2026-09-11.md 생성

# Wiki Log

> Chronological record of all wiki actions. Append-only.
> Format: `## [YYYY-MM-DD] action | subject`
> Actions: ingest, update, query, lint, create, archive, delete

## [2026-09-10] daily-sync | 인덱스 +5/+13, 레지스트리 34개 폴더 (변동 없음), 크론 에러 50건, 작업 변경 34개
- 인덱스: 신규 5 / 갱신 13 / 총 17,001개 파일 (FTS 16,745, 351.4MB)
- 레지스트리: 34개 폴더 (git 13 / 로컬 21) — 전일(09-09)과 동일, 신규 폴더 없음
- 크론 에러 50건 (1개 job — card-news-supabase-sync, 전일과 동일한 bs4 누락):
  - `ModuleNotFoundError: No module named 'bs4'` — `sync-card-news.sh`가 `~/.hermes/hermes-agent/venv/bin/python3`로 `fetch-pending-content.py` 실행 시 bs4 미설치
  - ✅ **조치 완료:** `pip install beautifulsoup4` → import 검증 통과. 다음 2분 주기 실행부터 해소.
- 작업 변경: 34개 (auto-trading 4 / MI8_project 1 / post1 1 / .hermes 28)
- git 커밋: post1 `b8a72ca`, memories `38dc025`
- 새 daily 페이지: concepts/daily/2026-09-10.md

## [2026-09-09] daily-sync | 인덱스 +743/+2503, 레지스트리 34개 폴더 (변동 없음), 크론 에러 60건, 작업 변경 3651개
- 인덱스: 신규 743 / 갱신 2503 / 총 16,996개 파일 (FTS 16,740, 351.3MB)
- 레지스트리: 34개 폴더 (git 13 / 로컬 21) — 전일과 동일, 신규 폴더 없음
- 크론 에러 60건 (7개 job, ⚠️ 조치 필요):
  - card-news-supabase-sync 50건 — `ModuleNotFoundError: bs4` (fetch-pending-content.py, failure_streak 528) → `hermes-agent/venv`에 beautifulsoup4 설치 필요
  - opencode-go 라우팅 9건 (naver keepalive 5, auto-trading-briefing/daily-geek/wiki-backup/personal-site 각 1) — `missing x-opencode-session`
  - seo-monitor-search 1건 — `model deepseek-v4-flash HTTP 400`
- 작업 변경 3651개: MI8_project 56 (카드뉴스 md), auto-trading 4, post1 1 / .hermes 3205 (hermes-agent v0.21.1) / git 커밋 4개 저장소 (post1 53b7577, memories d93e64b·ee55f51, hermes-agent 20개)
- daily 페이지: concepts/daily/2026-09-09.md 생성 (09-08 페이지 누락)

## [2026-09-07] daily-sync | 인덱스 +3/+155, 레지스트리 34개 폴더 (변동 없음), 크론 에러 0건, 작업 변경 154개
- 인덱스: 신규 3 / 갱신 155 / 총 16,253개 파일 (FTS 15,998, 357.3MB)
- 레지스트리: 34개 폴더 (git 13 / 로컬 21) — 전일과 동일, 신규 폴더 없음
- 크론 에러 0건 — 정상 운영 (전일 대비 소멸/유지)
- 작업 변경 154개: MI8_project 141 (카드뉴스/seo.json), post1 1 (git 커밋 75dc47b), enterprise-search 1, auto-trading 1 / .hermes 10 / git 커밋 2개 저장소 (post1 75dc47b, memories e7e4580)
- daily 페이지: concepts/daily/2026-09-07.md 생성

## [2026-09-06] daily-sync | 인덱스 +8/+65, 레지스트리 34개 폴더 (변동 없음), 크론 에러 1건, 작업 변경 68개
- 인덱스: 신규 8 / 갱신 65 / 총 16,250개 파일 (FTS 15,995, 357.2MB)
- 레지스트리: 34개 폴더 (git 13 / 로컬 21) — 전일과 동일, 신규 폴더 없음
- 크론 에러 1건: card-news-supabase-sync (00:21) — 상태 동기화 status.json PUT curl 10s 타임아웃(단발). **전일 50건 대량 반복 402 결제 오류 소멸 → Supabase 과금 이슈 해소로 판단**, 스크립트 미수정 상태에서 기존 타임아웃 유형으로 회귀. 1건이라 3건 초과 반복 패턴 아님. 제안: 상태 동기화 PUT 타임아웃 상향+재시도/비치명 처리
- 작업 변경 68개: MI8_project 53 (카드뉴스 md), post1 1 (git 커밋 43be202), enterprise-search 1, auto-trading 1, lotto-predictor 1 / .hermes 11 / git 커밋 2개 저장소 (post1 43be202, memories 7a32180)
- daily 페이지: concepts/daily/2026-09-06.md 생성

## [2026-09-05] daily-sync | 인덱스 +20/+71, 레지스트리 34개 폴더 (+1: car-year-lookup), 크론 에러 50건 (조치 필요), 작업 변경 86개
- 인덱스: 신규 20 / 갱신 71 / 총 16,242개 파일 (FTS 15,987, 357.2MB)
- 레지스트리: 34개 폴더 (git 13 / 로컬 21) — **신규 로컬 폴더 +1: car-year-lookup** (차량 연식 조회, 10개 파일 변경 감지)
- 크론 에러 50건: card-news-supabase-sync (05:01~05:28, 3분 간격) — 전부 `Error 402: Payment Required`. 전일 타임아웃(09-04)에서 **결제/요금제 문제로 유형 전환** + 3분 간격 무한 반복 루프 = 명백한 반복 패턴(**3건 초과, 조치 필요**). Supabase 대시보드 Billing/Credits 확인 + 연속실패 회로차단 제안
- 작업 변경 86개: MI8_project 52 (카드뉴스 md), car-year-lookup 10 (신규), auto-trading 4, lotto-predictor 2, post1 1 / .hermes 17 / git 커밋 2개 저장소 (post1 8f14fec, memories bf8f97c)
- daily 페이지: concepts/daily/2026-09-05.md 생성

## [2026-09-04] daily-sync | 인덱스 +4393/+3202, 레지스트리 33개 폴더 (변동 없음), 크론 에러 1건, 작업 변경 9069개
- 인덱스: 신규 4393 / 갱신 3202 / 총 16,222개 파일 (FTS 15,967, 356.9MB) — 대부분 hermes-agent 내부 코드(20커밋, schema v30) 반영
- 레지스트리: 33개 폴더 (git 13 / 로컬 20) — 전일 대비 신규 폴더 없음 (post1 커밋 09-03 갱신, web-crawler-work 파일수 14→23)
- 크론 에러 1건: card-news-supabase-sync (05:18) — status.json PUT curl 10초 타임아웃 (상태 정리 단계만 실패, 콘텐츠 발행 정상). 과거 08-24~08-30 반복 이력 재발. 08-30 재시도 래퍼 조치에도 재발 → 타임아웃 상향 + non-fatal 처리 제안
- 작업 변경 9069개: .hermes 7558 (hermes-agent 20커밋), projects 65 (MI8_project 53 카드뉴스 md, web-crawler-work 7, post1 1), git 커밋 3개 저장소 (post1 4b0248e, hermes-agent 20, memories 10a44fe)
- daily 페이지: concepts/daily/2026-09-04.md 생성

## [2026-09-03] daily-sync | 인덱스 +32/+67, 레지스트리 33개 폴더 (+1: web-crawler-work), 크론 에러 1건, 작업 변경 94개
- 인덱스: 신규 32 / 갱신 67 / 총 11,829개 파일 (FTS 11,584, 306.5MB)
- 레지스트리: 33개 폴더 (git 13 / 로컬 20) — **신규 로컬 폴더 +1: web-crawler-work** (부동산 아파트 지도/타일 크롤링, map.html/tiles_SG.json/cl_apt.json)
- 크론 에러 1건: auto-trading-live-daily (14:15) — ZeroDivisionError (live.py:397, 가격 데이터 부족 px=0) / 근본 원인 IGW40023 모의투자 가격 API 미지원. 커밋 d5e9d12로 ZeroDivisionError 방어 반영
- 작업 변경 94개: MI8_project 52 (카드뉴스 md + .published_slugs.txt), web-crawler-work 14 (신규), auto-trading 4, post1 1 / .hermes 23 / git 커밋 3개 저장소 (post1 3652c4a, auto-trading d5e9d12, memories e28019e)
- daily 페이지: concepts/daily/2026-09-03.md 생성

## [2026-09-02] daily-sync | 인덱스 +11/+76, 레지스트리 32개 폴더, 크론 에러 1건, 작업 변경 81개
- 인덱스: 신규 11 / 갱신 76 / 총 11,797개 파일 (FTS 11,552, 306.2MB)
- 레지스트리: 32개 폴더 (git 13 / 로컬 19) — 전일과 동일, 신규 폴더 없음
- 크론 에러 1건: card-news-supabase-sync (04:52) — curl -X DELETE .status.json 10초 타임아웃 (Storage 정리 단계, 삭제만 실패 / 업로드는 정상)
- 작업 변경 81개: MI8_project 53 (카드뉴스 md 본문 + .published_slugs.txt), auto-trading 7, post1 1 / .hermes 20 / git 커밋 3개 저장소 (post1 2db23c7, auto-trading e3cce6b, memories fe73cc9)
- daily 페이지: concepts/daily/2026-09-02.md 생성

## [2026-09-01] daily-sync | 인덱스 +26/+69, 레지스트리 32개 폴더, 크론 에러 0건, 작업 변경 87개
- 인덱스: 신규 26 / 갱신 69 / 총 11,786개 파일 (FTS 11,541, 306.0MB)
- 레지스트리: 32개 폴더 (git 13 / 로컬 19) — 전일과 동일, 신규 폴더 없음
- 크론 에러 0건 (정상) — 전일까지 재발하던 card-news-supabase-sync 타임아웃 및 keepalive 이슈 모두 미발생
- 작업 변경 87개: MI8_project 74 (카드뉴스 md 본문 + .published_slugs.txt + .seo.json), auto-trading 4, post1 1 / .hermes 8 / git 커밋 2개 저장소 (post1 5330cb7, memories c010173)
- daily 페이지: concepts/daily/2026-09-01.md 생성

## [2026-08-31] daily-sync | 인덱스 +3/+149, 레지스트리 32개 폴더, 크론 에러 0건, 작업 변경 148개
- 인덱스: 신규 3 / 갱신 149 / 총 11,760개 파일 (FTS 11,515, 304.1MB)
- 레지스트리: 32개 폴더 (git 13 / 로컬 19) — 전일과 동일, 신규 폴더 없음
- 크론 에러 0건 (정상) — 전일까지 재발하던 card-news-supabase-sync 타임아웃 및 keepalive 이슈 모두 미발생
- 작업 변경 148개: MI8_project 141 (카드뉴스 SEO .seo.json 대량 회귀 + md 본문), post1 1 (git 커밋 b45ff1f), auto-trading 1 / git 커밋 2개 저장소 (post1 b45ff1f, memories bcfc828)
- daily 페이지: concepts/daily/2026-08-31.md 생성

## [2026-08-30] daily-sync | 인덱스 +5/-0, 레지스트리 32개 폴더, 크론 에러 1건, 작업 변경 67개
- 인덱스: 신규 5 / 갱신 67 / 총 11,757개 파일 (FTS 11,512, 304.1MB)
- 레지스트리: 32개 폴더 (git 13 / 로컬 19) — 전일과 동일, 신규 폴더 없음
- 크론 에러 1건 — card-news-supabase-sync (05:00, Supabase `.status.json` curl PUT 타임아웃 10초). **7일 창(08-24~30)에서 6회 재발** — PUT/DELETE 교차, 간헐 절정 구간 (08-26·27 소멸 후 3일 연속 재발). 단건이라 "3건 이상 반복" 기준은 미달이나 명백한 재발성 패턴 → 재시도 래퍼(타임아웃 30초 + --retry/지수 백오프) 명시적 조치 제안.
- 작업 변경 67개: MI8_project 53 (카드뉴스 md + 발행 slug), lotto-predictor 2, auto-trading 1, post1 1 / .hermes 10 / git 커밋 2개 저장소 (post1 9d632af, memories 8300425)

## [2026-08-28] daily-sync | 인덱스 +9/-0, 레지스트리 32개 폴더, 크론 에러 1건, 작업 변경 81개
- 인덱스: 신규 9 / 갱신 66 / 총 11,745개 파일 (FTS 11,500, 303.9MB)
- 레지스트리: 32개 폴더 (git 13 / 로컬 19) — 전일과 동일, 신규 폴더 없음
- 크론 에러 1건 — card-news-supabase-sync (05:20, Supabase `.status.json` curl PUT 타임아웃 10초). 5일 창(08-24~28)에서 이 원인 4회 재발성 간헐 이슈 (08-26·27 소멸 후 재발). 단건이라 "3건 이상 반복" 기준은 미달, 관찰 유지 + 재시도 규칙 추가 권장.
- 작업 변경 81개: MI8_project 65 (카드뉴스 md + 발행 slug), auto-trading 4 (트랙 리포트), post1 1 / .hermes 11 / git 커밋 2개 저장소 (post1 99550fe, memories 278e56d)

## [2026-08-27] daily-sync | 인덱스 +4/-0, 레지스트리 32개 폴더, 크론 에러 3건 (조치 필요), 작업 변경 68개
- 인덱스: 신규 4 / 갱신 64 / 총 11,736개 파일 (FTS 11,491, 303.8MB)
- 레지스트리: 32개 폴더 (git 13 / 로컬 19) — 전일과 동일, 신규 폴더 없음
- 크론 에러 3건 — **단일 유형 반복 (조치 필요)**: naver-session-hourly-keepalive 2회 (23:00, 00:00) + daily-memory-to-notion 1회 (00:00), 전부 `HTTP 401: Model ox-alpha-free is not supported` — 크론 job이 지원되지 않는 모델(ox-alpha-free)로 지정됨
- 작업 변경 68개: MI8_project 51 (카드뉴스 md + 발행 slug), auto-trading 4 (트랙 리포트), post1 1 / .hermes 12 / git 커밋 2개 저장소 (post1 de32ddf, memories 3c29952)

## [2026-08-26] daily-sync | 인덱스 +6/-0, 레지스트리 32개 폴더, 크론 에러 0건, 작업 변경 70개
- 인덱스: 신규 6 / 갱신 69 / 총 11,731개 파일 (FTS 11,486, 303.7MB)
- 레지스트리: 32개 폴더 (git 13 / 로컬 19) — 전일과 동일, 신규 폴더 없음
- 크론 에러 0건 (정상) — 전일 반복되던 card-news-supabase-sync 타임아웃 소멸, 경과 관찰 유지
- 작업 변경 70개: MI8_project 52 (카드뉴스 md + 발행 slug), auto-trading 4 (트랙 리포트), post1 1 / .hermes 13 / git 커밋 2개 저장소 (post1 f5aa224, memories c62e7c6)

## [2026-08-25] daily-sync | 인덱스 +5/-0, 레지스트리 32개 폴더, 크론 에러 4건, 작업 변경 67개
- 인덱스: 신규 5 / 갱신 69 / 총 11,725개 파일 (FTS 11,480, 303.7MB)
- 레지스트리: 32개 폴더 (git 13 / 로컬 19) — 전일과 동일, 신규 폴더 없음
- 크론 에러 4건 — **2개 유형 (조치 필요)**: card-news-supabase-sync 2회 (23:30, 23:52, Supabase 상태 동기화 curl PUT 타임아웃 10초 — 48h 내 동일 원인 3회 반복, 미해결), telecom-3sa-daily-news + auto-trading-morning-briefing 2건 (08:30, HTTP 401 Insufficient balance — opencode.ai 워크스페이스 결제 잔액 부족)
- 작업 변경 67개: MI8_project 54 (카드뉴스 md), auto-trading 4, post1 1 (git 커밋 e0320fa) / git 커밋 2개 저장소

## [2026-08-24] daily-sync | 인덱스 +4/+149, 레지스트리 32개 폴더, 크론 에러 1건 (card-news-supabase-sync 타임아웃), 작업 변경 149개

## [2026-08-23] daily-sync | 인덱스 +5/+68, 레지스트리 32개 폴더, 크론 에러 17건 (inference config drift unpinned), 작업 변경 72개

## [2026-06-01] create | Wiki initialized
- Domain: Personal knowledge base
- Structure created with SCHEMA.md, index.md, log.md
- Karpathy LLM Wiki pattern: https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f

## [2026-06-01] ingest | Karpathy LLM Wiki from https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f

## [2026-06-01] lint | 1 issues found

## [2026-06-01] batch_ingest | PC files: 60 new, 10 skip, 0 fail

## [2026-06-01] batch_ingest | PC files: 0 new, 70 skip, 0 fail

## [2026-06-01] lint | 4 issues found

## [2026-06-02] batch_ingest | PC files: 3 new, 69 skip, 0 fail

## [2026-06-02] lint | 4 issues found

## [2026-06-03] batch_ingest | PC files: 2 new, 72 skip, 0 fail

## [2026-06-03] lint | 4 issues found

## [2026-06-04] batch_ingest | PC files: 2 new, 74 skip, 0 fail

## [2026-06-04] lint | 4 issues found

## [2026-06-05] batch_ingest | PC files: 2 new, 76 skip, 0 fail

## [2026-06-05] lint | 4 issues found

## [2026-06-07] batch_ingest | PC files: 3 new, 78 skip, 0 fail

## [2026-06-07] lint | 4 issues found

## [2026-06-08] batch_ingest | PC files: 3 new, 80 skip, 0 fail

## [2026-06-08] lint | 4 issues found

## [2026-06-09] batch_ingest | PC files: 3 new, 82 skip, 0 fail

## [2026-06-09] lint | 3 issues found

## [2026-06-10] lint | 3 issues found

## [2026-06-10] batch_ingest | PC files: 3 new, 80 skip, 0 fail

## [2026-06-10] lint | 3 issues found

## [2026-06-11] batch_ingest | PC files: 2 new, 87 skip, 0 fail

## [2026-06-11] lint | 3 issues found

## [2026-06-11] lint | 3 issues found

## [2026-06-12] batch_ingest | PC files: 8 new, 88 skip, 0 fail

## [2026-06-12] lint | 3 issues found

## [2026-06-13] batch_ingest | PC files: 2 new, 96 skip, 0 fail

## [2026-06-13] lint | 3 issues found

## [2026-06-13] ingest | us-stock-tax from file: /Users/bearj/documents/tax-research/us-stock-tax.md

## [2026-06-13] ingest | jp-stock-tax from file: /Users/bearj/documents/tax-research/jp-stock-tax.md

## [2026-06-13] ingest | eu-stock-tax from file: /Users/bearj/documents/tax-research/eu-stock-tax.md

## [2026-06-13] ingest | kr-stock-tax from file: /Users/bearj/documents/tax-research/kr-stock-tax.md

## [2026-06-13] ingest | real-estate-tax from file: /Users/bearj/documents/tax-research/real-estate-tax.md

## [2026-06-13] lint | 3 issues found

## [2026-06-13] lint | 3 issues found

## [2026-06-13] lint | 3 issues found

## [2026-06-13] lint | 3 issues found

## [2026-06-13] lint | 2 issues found

## 2026-06-13
- llm-wiki 대규모 재구성: 164개 → 84개 페이지
- 논문/뉴스 107개 → raw/archive/ 이동
- concepts/ 카테고리별 폴더 생성 (projects/knowledge/learnings/daily/)
- 84개 파일 wikilink 연결 완료
- 세제 조사 5개 knowledge/ 에 ingest + 상호 크로스레퍼런스
- devbox.md 추가 (추천글 정리)
- SCHEMA.md 업데이트: 구조 + 추천글 정리 규칙
- index.md 재작성: 카테고리별 분류

## [2026-06-14] lint | 2 issues found

## [2026-06-15] sync | Daily sync executed
- 2 changed files detected: world_news_20260614.md, world_news_20260615.md
- All external content → skipped (not added to concepts/)
- Daily page created: concepts/daily/2026-06-15.md
- index.md updated

## [2026-06-15] lint | 2 issues found

## [2026-06-16] lint | 2 issues found

## [2026-06-16] lint | 2 issues found

## [2026-06-16] lint | 2 issues found

## [2026-06-16] lint | 2 issues found

## [2026-06-17] lint | 2 issues found

## [2026-06-17] lint | 2 issues found

## [2026-06-18] lint | 2 issues found

## [2026-06-18] lint | 2 issues found

## [2026-06-18] lint | 2 issues found

## [2026-06-18] lint | 2 issues found

## [2026-06-20] lint | 2 issues found

## [2026-06-20] lint | 2 issues found

## [2026-06-20] lint | 2 issues found

## [2026-06-21] lint | 2 issues found

## [2026-06-22] lint | 2 issues found

## [2026-06-22] lint | 2 issues found

## [2026-06-23] lint | 2 issues found

## [2026-06-23] lint | 2 issues found

## [2026-06-24] lint | 2 issues found

## [2026-06-24] lint | 2 issues found

## [2026-06-25] sync | daily 2026-06-24 updated, 8 new work items
- Updated: concepts/daily/2026-06-24.md — added 6/24 work summary (주식 분석, 뉴스, 사이트 배포, 칸반)
- Skipped: world_news_20260625.md (external content → raw/archive only)
- Index updated: Daily section added

## [2026-06-25] lint | 2 issues found

## [2026-06-26] sync | 2 new pages, 1 skipped
- New: concepts/daily/2026-06-25.md — 6/25 work log (주식 분석, 뉴스, 사이트 배포, 칸반)
- New: concepts/knowledge/code-edu-lab-curriculum.md — Code Edu Lab 4스택 커리큘럼 요약
- Skipped: world_news_20260626.md (external content → not synced to concepts)
- Index updated: 2 new entries in Concepts section

## [2026-06-26] lint | 2 issues found

## [2026-06-26] lint | 2 issues found

## [2026-06-27] lint | 2 issues found

## [2026-06-29] lint | 2 issues found

## [2026-06-30] lint | 2 issues found

## [2026-07-07] lint | 2 issues found

## [2026-07-07] lint | 2 issues found

## [2026-07-08] lint | 2 issues found

## [2026-07-09] lint | 2 issues found

## [2026-07-09] lint | 2 issues found

## [2026-07-11] lint | 2 issues found

## [2026-07-11] lint | 2 issues found

## [2026-07-12] lint | 2 issues found

## [2026-07-13] lint | 2 issues found

## [2026-07-13] lint | 2 issues found

## [2026-07-13] lint | 2 issues found

## [2026-07-14] lint | 2 issues found

## [2026-07-15] lint | 2 issues found

## [2026-07-16] lint | 2 issues found

## [2026-07-16] lint | 2 issues found

## [2026-07-16] lint | 2 issues found

## [2026-08-09] daily-sync | 작업 변경 감지 75개, daily 페이지 갱신 (2026-08-09.md 생성)
- collect_work.py 신규 도입: ~/projects + ~/.hermes 작업 변경 감지 파이프라인
- llm-wiki-daily-sync 크론 프롬프트 교체 (외부 수집 금지 → 작업 내역 수집)

## [2026-08-09] lint | 2 issues found

## [2026-08-09] wiki-v4 | 위키 전면 재구축 (외부 콘텐츠 삭제 → Hermes 작업 인덱스)
- 기존 raw 2,448 + concepts 266 + entities 10 삭제 (git 태그 legacy-wiki-2026-08-09로 보존)
- build_index.py: 10,806개 작업 파일 FTS5 인덱싱 (5.4초)
- search.py: FTS5 + RAG 답변 CLI
- web.py: /api/search 통합 검색
- SCHEMA.md v2 재작성, llm-wiki 스킬 v4 업데이트

## [2026-08-09] cron-errors | collect_cron_errors.py 도입, 24h 내 에러 8건 분석 기록
- collect_cron_errors.py 신규: 크론 output에서 최근 24h FAILED/Error 수집
- llm-wiki-daily-sync 프롬프트에 에러 분석 단계 추가 (패턴 분석 + 개선 제안)
- 8건 분석: naver-session-hourly-keepalive 5회 반복 (Broken pipe) — 재시도 적용 검토 대상

## [2026-08-09] personal-sites | 개인 사이트 폴더 내역 기록 (중복 방지)
- concepts/projects/personal-sites.md 신규 생성: justfly32.github.io(포트폴리오) / post1(활동로그) / personal-site(구 프로토타입) 3개 폴더 역할·위치·갱신방식 정리
- index.md 카탈로그 등록 (Total pages: 1)
- 목적: personal-site→post1 진화 구조를 기록해 폴더 중복 생성 방지

## [2026-08-09] project-registry | 프로젝트 폴더 레지스트리 도입 (중복 방지 시스템)
- generate_project_registry.py 신규: ~/projects + justfly32.github.io 스캔 → concepts/projects/project-registry.md 자동 생성 (36개 폴더, git 11/로컬 25)
- 중복 유사 후보 6그룹 식별: 건강관리(elderly-health×2), GIF(simpli×5), 대시보드(system×3), PPT(html2pptx/PPT_Generator), 개인사이트(personal-site/post1), 코딩교육(code-edu×3)
- hermes-orchestration 스킬에 "코딩 전 레지스트리 조회" 필수 규칙 추가
- 갱신 명령: python3 ~/wiki/scripts/generate_project_registry.py

## [2026-08-09] project-registry-cleanup | 비정본 7개 폴더 삭제 (휴지통 이동)
- 정리 3개 그룹(건강관리·코딩 교육·GIF) 비정본 확정 후 삭제: elderly-health, code-tutorial, code-express, simple-anim-maker, simpli-video-maker, animation-maker, stickman-gif-creator
- 삭제 방식: ~/.Trash/hermes-removed-20260809/ 로 이동 (복구 가능), code-tutorial은 GitHub 원격 백업 존재
- 사전 검증: 크론/스크립트/포트폴리오(justfly32.github.io) 참조 없음 확인 후 삭제
- 레지스트리 갱신: 36 → 29개 폴더 (git 9/로컬 20), CANONICAL 3개 정본만 유지 (elderly-health-care, code-edu-lab, simpli-gif-maker)
- generate_project_registry.py에 REMOVED 섹션 + 삭제 기록 표 추가, index.md 설명 갱신

## [2026-08-09] registry-auto | llm-wiki-daily-sync에 레지스트리 자동 재생성 추가
- llm-wiki-daily-sync 크론(매일 05:30) 프롬프트에 Step 1.5 추가: generate_project_registry.py 실행
- 새 폴더 생성 시 ~/projects 스캔 → project-registry.md 자동 갱신 (다음 날 05:30 반영)
- 최종 보고에 레지스트리 폴더 수 + 신규 폴더 이름 포함하도록 변경
- llm-wiki 스킬 SKILL.md 크론 섹션에도 반영 (1~6단계로 재구성)

## [2026-08-09] dashboard-merge | 대시보드 3종 → pc-llm-dashboard 단일 통합
- 배경: system-dashboard / system-monitor-dashboard / openclaw-token-dashboard 3개가 동일 기능 복제본임을 확인 (라우트 동일, 같은 날 생성)
- 기능 정체성 확정: PC 상태 확인 + LLM 사용량 확인 → 폴더명을 기능 기준 pc-llm-dashboard로 신설
- 코드 베이스: openclaw-token-dashboard(리팩토링 완료, useMemo/fetchStats) 채택, system-dashboard와 diff 비교 후 고유 기능 없음 확인
- 검증: npm install + build 성공, dev 서버 기동 (API 4010 / Vite 5175), health·system-status·hermes-stats(3.4억 토큰/1,877세션)·openclaw-stats 정상 응답, title PC·LLM 대시보드로 변경
- 기존 3개 폴더 → ~/.Trash/hermes-removed-20260809/ 이동
- 레지스트리: 29 → 27개, CANONICAL에 pc-llm-dashboard 등록, 대시보드 그룹 중복 후보 제거

## [2026-08-09] personal-site-move | justfly32.github.io를 projects로 이동
- 사용자 발견: 개인 사이트 폴더가 home 직속(~/justfly32.github.io)에 있어 projects와 분산
- 이동: ~/justfly32.github.io → ~/projects/justfly32.github.io (git remote/branch 그대로, clean 상태)
- 참조 확인: post1 크론은 /Users/bearj/projects/post1 사용(무관), jobs.json의 justfly32는 URL 텍스트뿐 → 파일 경로 참조는 레지스트리 EXTRA_DIRS뿐
- generate_project_registry.py: EXTRA_DIRS 비움(projects 스캔으로 자동 포함), 규칙 문구를 "개인 사이트 포함 projects 통일"로 변경
- personal-sites.md: 위치/규칙 갱신 (home 직속 금지 추가)
- 레지스트리: 27 → 28개 폴더 (justfly32.github.io가 git 프로젝트로 합류, git 10개)

## [2026-08-09] enterprise-search | 사내 파일 검색 PoC 구축
- 신규 프로젝트: ~/projects/enterprise-search (Next.js 16 + FastAPI + SQLite/Supabase RLS)
- FileAccessor 인터페이스 (DRM 무관 추상화): LocalFileAccessor 구현, 파수/마크애니/MIP는 제품 확정 후 추가 예정
- 인덱서: FTS5(bm25) + n-gram 벡터(cosine) 하이브리드, mtime 증분
- 권한 모델: 파일별 ACL(dept/role/users) → 검색 단계 차단 (Glean Permission Mirroring 원칙)
- 검증: CLI 5개 시나리오 + 브라우저 E2E — 일반 직원 급여 차단, 법무팀 계약서 접근, admin 전체 접근, RAG 답변(월 1,500만원/건당 300만원) + 출처 표기
- 배운 점: HTTP 헤더 한글 불가 → 사용자 컨텍스트는 body 전달 (브라우저 fetch 제약), Next 15.4.1→16.3.0 필요 (Node22 호환)
- schema/supabase.sql: documents + file_acl + RLS + pgvector (운영용)

## [2026-08-10] daily-sync | 인덱스 +43/-162, 레지스트리 29개 폴더, 크론 에러 7건, 작업 변경 271개
- 인덱스: 신규 43 / 갱신 162 / 총 11,120개 파일 (FTS 10,880)
- 레지스트리: 28 → 29개 폴더 (git 11 / 로컬 18) — enterprise-search 신규 합류
- 크론 에러 7건: naver-session-hourly-keepalive 4 (2일 연속 반복, 조치 필요), Broken pipe 5 / empty stream 2
- 작업 변경 271개: MI8_project 138, enterprise-search 51, pc-llm-dashboard 25, justfly32.github.io 2, post1 1 / git 커밋 3개 저장소 22건
## [2026-08-11] daily-sync | 인덱스 +8/+67, 레지스트리 29개 폴더, 크론 에러 10건, 작업 변경 70개
- 인덱스: 신규 8 / 갱신 67 / 총 11,128개 파일 (FTS 10,888)
- 레지스트리: 29개 폴더 (git 11 / 로컬 18) — 전일과 동일, 신규 폴더 없음
- 크론 에러 10건: naver-session-hourly-keepalive 5 (3일 연속 반복, 조치 필요), Broken pipe 6 (09:08~10:10 집중) / empty stream 3, llm-wiki-daily-sync 1건은 오탐
- 작업 변경 70개: MI8_project 50 (카드뉴스 md), post1 1 / git 커밋 1건
## [2026-08-12] daily-sync | 인덱스 +7/+64, 레지스트리 29개 폴더, 크론 에러 8건, 작업 변경 66개
- 인덱스: 신규 7 / 갱신 64 / 총 11,135개 파일 (FTS 10,895)
- 레지스트리: 29개 폴더 (git 11 / 로컬 18) — 전일과 동일, 신규 폴더 없음
- 크론 에러 8건 (오탐 1 제외 실질 7): naver-session-hourly-keepalive 5 (4일 연속 반복, 조치 필요), Broken pipe 5 (09:09~10:09 집중, 2일 연속 동일 창) / empty stream 2, llm-wiki-daily-sync 1건은 오탐 (2일 연속)
- 작업 변경 66개: MI8_project 50 (카드뉴스 md), post1 1 / git 커밋 1건
## [2026-08-13] daily-sync | 인덱스 +12/+58, 레지스트리 29개 폴더, 크론 에러 8건, 작업 변경 76개
- 인덱스: 신규 12 / 갱신 58 / 총 11,147개 파일 (FTS 10,907)
- 레지스트리: 29개 폴더 (git 11 / 로컬 18) — 전일과 동일, 신규 폴더 없음
- 크론 에러 8건 (오탐 1 제외 실질 7): naver-session-hourly-keepalive 4 (5일 연속 반복, 조치 필요), Broken pipe 5 (09:09~10:09 3건 집중, 3일 연속 동일 창) / empty stream 2, seo-optimizer-daily 1건 신규 출현 (21:09), llm-wiki-daily-sync 1건은 오탐 (3일 연속)
- 작업 변경 76개: MI8_project 61 (카드뉴스 md), post1 1 (git 커밋 fe70f18) / git 커밋 1건

## [2026-08-15] daily-sync | 인덱스 +10/+61, 레지스트리 29개 폴더, 크론 에러 10건, 작업 변경 66개
- 인덱스: 신규 10 / 갱신 61 / 총 11,165개 파일 (FTS 10,925)
- 레지스트리: 29개 폴더 (git 11 / 로컬 18) — 전일과 동일, 신규 폴더 없음
- 크론 에러 10건 (오탐 1 제외 실질 9): naver-session-hourly-keepalive 6 (7일 연속 반복 + 전일 3→6 2배 급증, 조치 필요), Broken pipe 9건 전부 (01:08~21:09 전 시간대 확산, 09:09 3건/21:09 2건 동시), seo-optimizer-daily 2일 연속 21:09 동일 시각 재발, llm-wiki-daily-sync 1건 오탐 (5일 연속)
- 작업 변경 66개: MI8_project 50 (카드뉴스 md), lotto-predictor 2, post1 1 (git 커밋 073dc53) / git 커밋 1건

## [2026-08-14] daily-sync | 인덱스 +7/+57, 레지스트리 29개 폴더, 크론 에러 7건, 작업 변경 73개
- 인덱스: 신규 7 / 갱신 57 / 총 11,155개 파일 (FTS 10,915)
- 레지스트리: 29개 폴더 (git 11 / 로컬 18) — 전일과 동일, 신규 폴더 없음
- 크론 에러 7건 (오탐 1 제외 실질 6): naver-session-hourly-keepalive 3 (6일 연속 반복, 조치 필요), Broken pipe 5 (09:08~10:09 4건 집중 3일 연속 + 01:09 확산), card-news-supabase-sync 1건 신규 (Duplicate KeyAlreadyExists), llm-wiki-daily-sync 1건 오탐 (4일 연속)
- 작업 변경 73개: MI8_project 62 (카드뉴스 md 54 + 이미지 11), post1 1 (git 커밋 3911341) / git 커밋 1건

## [2026-08-16] daily-sync | 인덱스 +218/+64, 레지스트리 31개 폴더, 크론 에러 9건, 작업 변경 277개
- 인덱스: 신규 218 / 갱신 64 / 총 11,383개 파일 (FTS 11,138, 298.6MB)
- 레지스트리: 31개 폴더 (git 12 / 로컬 19) — 전일 29개에서 +2. 신규: auto-trading (git, 한국 주식 자동매매, 최근 커밋 2026-08-16), auto-trading-research (로컬)
- 크론 에러 9건 (오탐 1 제외 실질 8): naver-session-hourly-keepalive 5 (8일 연속 반복, 조치 필요, Broken pipe 4 + empty stream 1, 09~13시 집중 + 01:09 확산), seo-monitor-search 1 (10:09), telecom-3sa-daily-news 1 (09:09), card-news-supabase-sync 1 (Duplicate KeyAlreadyExists 03:11, 2일 간격 재발), llm-wiki-daily-sync 1건 오탐 (6일 연속)
- 작업 변경 277개: auto-trading 190 (git 커밋 20건: 금 10% 동적 리밸런스, bear_recovery_days 15→0, 5년 백테스트), MI8_project 50 (카드뉴스 md), auto-trading-research 2 (신규), post1 1 (git 커밋 a1fb013), lotto-predictor 1 / git 커밋 21건 (2개 저장소)

## [2026-08-17] daily-sync | 인덱스 +32/+159, 레지스트리 31개 폴더, 크론 에러 2건, 작업 변경 195개
- 인덱스: 신규 32 / 갱신 159 / 총 11,415개 파일 (FTS 11,170, 299.0MB)
- 레지스트리: 31개 폴더 (git 12 / 로컬 19) — 전일과 동일, 신규 폴더 없음
- 크론 에러 2건 (오탐 1 제외 실질 1): naver-session-hourly-keepalive 1 (Broken pipe 01:09, 9일 연속 반복, 조치 필요 — 전일 5건→1건 급감), llm-wiki-daily-sync 1건 오탐 (7일 연속)
- 작업 변경 195개: MI8_project 147 (카드뉴스 .seo.json — 전일 50→147 급증), auto-trading 13 (git 커밋 7건: trading-rules.md 단일 문서, 장중 체크 10시+14시, 트레일링 스톱 10% 확정), post1 1 (git 커밋 9763644) / git 커밋 8건 (2개 저장소)

## [2026-08-18] daily-sync | 인덱스 +230/+71, 레지스트리 32개 폴더 (신규: slide-master), 크론 에러 오탐 1건→수정, 작업 변경 306개 (MI8 77, slide-master 65, post1 커밋 1)

## [2026-08-19] daily-sync | 인덱스 +29/+68, 레지스트리 32개 폴더, 크론 에러 1건, 작업 변경 105개
- 인덱스: 신규 29 / 갱신 68 / 총 11,674개 파일 (FTS 11,429, 303.2MB)
- 레지스트리: 32개 폴더 (git 13 / 로컬 19) — 전일과 동일, 신규 폴더 없음
- 크론 에러 1건: card-news-supabase-sync (Duplicate KeyAlreadyExists 23:20, 주 3회 이상 재발, 조치 필요)
- 작업 변경 105개: MI8_project 64 (카드뉴스 md), auto-trading 20 (git 커밋 77012b2: NHPLUG 라이브 연동), post1 1 (git 커밋 d26b40f) / git 커밋 2건 (2개 저장소)

## [2026-08-21] daily-sync | 인덱스 +10/+78, 레지스트리 32개 폴더, 크론 에러 2건, 작업 변경 83개
- 인덱스: 신규 10 / 갱신 78 / 총 11,704개 파일 (FTS 11,459, 303.5MB)
- 레지스트리: 32개 폴더 (git 13 / 로컬 19) — 전일과 동일, 신규 폴더 없음
- 크론 에러 2건: (1) card-news-supabase-sync 03:21 — Supabase status.json DELETE curl 10초 타임아웃(TimeExpired), (2) auto-trading 16:05 — NHPLUG 22642 주문가격 입력 불가 (시간외 71, 커밋 8a2f7e3으로 수정 완료)
- 작업 변경 83개: MI8_project 52 (카드뉴스 md), auto-trading 11 (git 커밋 8건: 장후코어 81 정합, bull_hold 매도 억제, --no-save), post1 1 (git 커밋 978ee99) / git 커밋 3개 저장소

## [2026-08-22] daily-sync | 인덱스 +7/+67, 레지스트리 32개 폴더, 크론 에러 16건, 작업 변경 69개
- 인덱스: 신규 7 / 갱신 67 / 총 11,711개 파일 (FTS 11,466, 303.6MB)
- 레지스트리: 32개 폴더 (git 13 / 로컬 19) — 전일과 동일, 신규 폴더 없음
- 크론 에러 16건 — **모두 동일 유형 (인퍼런스 설정 drift, unpinned, 조치 필요)**: naver-session-hourly-keepalive 15회(매시간 14:00~05:00), auto-trading-evening-briefing 1회. 원인: 글로벌 설정 migrate(provider opencode-go→openrouter, model deepseek-v4-flash→deepseek/deepseek-v4-flash-0731) 후 unpinned 작업 안전 차단. 해결: 각 job을 `cronjob action=update`로 pin.
## [2026-09-21] daily-sync | 인덱스 +6/+152, 레지스트리 34개 폴더, 크론 에러 0건, 작업 변경 163개
- 인덱스: 신규 4 / 갱신 63 / 총 17,055개 파일 (FTS 16,799, 352.0MB)
- 레지스트리: 34개 폴더 (git 13 / 로컬 21) — 전일과 동일, 신규 폴더 없음
- 크론 에러 2건 (card-news-supabase-sync 05:21 상태 정리 PUT 10s 타임아웃 — 4일 연속 재발, 조치 필요 / seo-monitor-analyze 09-19 19:00 HTTP 530 업스트림 오류 단발)
- 작업 변경 72개: MI8_project 53 (카드뉴스 md), auto-trading 1, lotto-predictor 1, post1 1 (git 커밋 df2d110), .hermes 16 / git 커밋 2개 저장소 (post1 df2d110, memories 86095db)
- daily 페이지: concepts/daily/2026-09-20.md 생성

- 작업 변경 69개: MI8_project 51 (카드뉴스 md), auto-trading 4, lotto-predictor 2, post1 1 (git 커밋 cc3f963) / git 커밋 2개 저장소

## [2026-08-20] daily-sync | 인덱스 +0/+55, 레지스트리 32개 폴더, 크론 에러 0건, 작업 변경 96개
- 인덱스: 신규 0 / 갱신 55 / 총 11,694개 파일 (FTS 11,449, 303.3MB)
- 레지스트리: 32개 폴더 (git 13 / 로컬 19) — 전일과 동일, 신규 폴더 없음
- 크론 에러 0건 (정상) — 전일까지 재발하던 card-news-supabase-sync Duplicate 미발생
- 작업 변경 96개: MI8_project 52 (카드뉴스 md), auto-trading 14 (git 커밋 7건: 장중/장후 모드 분리, env별 분리, ops-runbook), post1 1 (git 커밋 0ce483a) / git 커밋 3개 저장소

## [2026-08-29] daily-sync | 인덱스 +7/+65, 레지스트리 32개 폴더, 크론 에러 1건, 작업 변경 68개
- 인덱스: 신규 7 / 갱신 65 / 총 11,752개 파일 (FTS 11,507, 304.0MB)
- 레지스트리: 32개 폴더 (git 13 / 로컬 19) — 전일과 동일, 신규 폴더 없음
- 크론 에러 1건 (card-news-supabase-sync 05:02 상태 정리 DELETE curl 타임아웃 10초) — 콘텐츠 업로드/SEO 정상, 정리 단계만 실패
- 작업 변경 68개: MI8_project 52 (카드뉴스 md), auto-trading 4, lotto-predictor 2, post1 1 (git 커밋 df5514f), .hermes 9 / git 커밋 2개 저장소 (post1 df5514f, memories 1ccdcae)
- daily 페이지: concepts/daily/2026-08-29.md 생성

## [2026-09-18] daily-sync | 인덱스 +6/+65, 레지스트리 34개 폴더, 크론 에러 1건, 작업 변경 76개
- 인덱스: 신규 6 / 갱신 65 / 총 17,045개 파일 (FTS 16,789, 351.9MB)
- 레지스트리: 34개 폴더 (git 13 / 로컬 21) — 전일과 동일, 신규 폴더 없음
- 크론 에러 1건 (card-news-supabase-sync 23:48) — 상태 정리 단계 curl DELETE 10s 타임아웃. 발행·업로드·SEO·네이버 미리보기는 성공, cleanup만 실패. (상위 2일 + 오늘: 09-15 3건 / 09-17 2건 / 09-18 1건 — DELETE 타임아웃 반복 재발, max-time 상향 + 실패 시 continue 제안)
- 작업 변경 76개: MI8_project 53 (카드뉴스 md 51 재발행 + .seo-context), auto-trading 2 (라이브 추적), post1 1 (git 커밋 e067289), .hermes 20 / git 커밋 2개 저장소 (post1 e067289, memories d87567b)
- daily 페이지: concepts/daily/2026-09-18.md 생성

## [2026-09-17] daily-sync | 인덱스 +8/+75, 레지스트리 34개 폴더, 크론 에러 12건(모델 프로바이더 연결 10 + card-news DELETE 타임아웃 2), 작업 변경 79개

## [2026-09-19] daily-sync | 인덱스 +6/+67, 레지스트리 34개 폴더, 크론 에러 1건, 작업 변경 78개
- 인덱스: 신규 6 / 갱신 67, 총 17,051개 (FTS 16,795). 루트별 hermes 12,411 / projects 4,101 / documents 276 / wiki 263
- 레지스트리: 34개 폴더 (git 13 / 로컬 21) — 신규 폴더 없음
- 크론 에러 1건 (card-news-supabase-sync 09-18 23:56) — 상태 정리 단계 curl PUT(.status.json status=completed) 10s 타임아웃. 51개 발행·업로드·SEO·네이버 미리보기는 성공, update_status()만 실패. (상위 3일: 09-15 3건 / 09-17 2건 / 09-18 1건+오늘 — PUT/DELETE 모두 반복 재발, 3일 연속 → 조치 필요, max-time 상향 + 실패 시 continue 제안)
- 작업 변경 78개: MI8_project 52 (카드뉴스 md 51 재발행 + .published_slugs), auto-trading 4 (LiveEngine ma_rsi 누락 버그 수정 863258c + 전략 이중 구조 문서화 2d5d976), post1 1 (커밋 fcfdde2), lotto-predictor 1, .hermes 20 / git 커밋 3개 저장소 (post1 fcfdde2, auto-trading 2, memories 1a3bb69)
- daily 페이지: concepts/daily/2026-09-19.md 생성

## [2026-09-22] daily-sync | 인덱스 +6/+64, 레지스트리 34개 폴더, 크론 에러 1건, 작업 변경 72개
- 인덱스: 신규 6 / 갱신 64, 총 17,067개 (FTS 16,811). 루트별 hermes 12,418 / projects 4,103 / documents 280 / wiki 266
- 레지스트리: 34개 폴더 (git 13 / 로컬 21) — 신규 폴더 없음
- 크론 에러 1건 (card-news-supabase-sync 09-22 00:22) — 상태 정리 단계 curl PUT(.status.json) 10s 타임아웃. 51개 발행·업로드·SEO·네이버 미리보기는 성공, update_status()만 실패. 지난 3일간 동일 job 같은 패턴 재발 (09-15 3건 / 09-17 2건 / 09-18 1건 + 오늘) → 4일 연속 → 조치 필요 (curl max-time 상향 + 실패 시 continue)
- 작업 변경 72개: MI8_project 55 (카드뉴스 md 51 재발행 + published_slugs), auto-trading 2, post1 1, .hermes 14 / git 커밋 2개 저장소 (post1 027fe36, memories c54a773)
- daily 페이지: concepts/daily/2026-09-22.md 생성

## [2026-09-24] daily-sync | 인덱스 +25/-0, 레지스트리 34개 폴더, 크론 에러 2건, 작업 변경 104개

## [2026-09-26] daily-sync | 인덱스 +8/+70, 레지스트리 34개 폴더, 크론 에러 5건, 작업 변경 89개
- 인덱스: 신규 8 / 갱신 70, 총 17,127개 (FTS 16,871, 355.4MB). 루트별 hermes 12,430 / projects 4,142 / documents 286 / wiki 269
- 레지스트리: 34개 폴더 (git 13 / 로컬 21) — 신규 폴더 없음
- 크론 에러 5건 (전부 09-25 발생, 오늘 미발생) — 동일 유형 `RuntimeError: agent reported failure`(빈 메시지): Daily World News / Wiki Git Backup / personal site notify (06:00), telecom-3sa-daily-news / auto-trading-morning-briefing (08:30). 서로 다른 job이 동일 시각대 동일 RuntimeError → 일시적 인퍼런스/프로바이더 장애 추정. 3건 반복 패턴은 아니나 동일 유형 다발 → 주시 (지연 재시도, 실행시간대 분산 제안)
- 작업 변경 89개: MI8_project 53 (카드뉴스 md ~50 재발행 + .published_slugs + 재개_가이드), lotto-predictor 2, post1 1, auto-trading 1, .hermes 32 / git 커밋 3개 저장소 (MI8_project 3cfa37bd, post1 528ca88, memories 0a9f827)
- daily 페이지: concepts/daily/2026-09-26.md 생성

## [2026-09-27] daily-sync | 인덱스 +151/+11, 레지스트리 35개 폴더, 크론 에러 0건, 작업 변경 175개
- 인덱스: 신규 151 / 갱신 11 (텍스트 없음 스킵 4), 총 17,278개 (FTS 17,019, 356.7MB). 루트별 hermes 12,439 / projects 4,282 / documents 287 / wiki 270
- 레지스트리: 35개 폴더 (git 14 / 로컬 21) — **+1 신규: my-local-agent** (git 프로젝트로 등록, 사내 LLM 업무도우미)
- 크론 에러 0건 — 전일(09-25) 5건 RuntimeError 다발 이후 완전 회복 확인.
- 작업 변경 175개: my-local-agent 146 (워크플로우 자동화 v0.29~v0.33 — 예약 자동실행·대량반복·엑셀 내보내기·workflow.from_history), post1 1, auto-trading 1 / git 커밋 3개 저장소 (my-local-agent 20개: 3fd1eb2 등, post1 fd0b7ff, memories 5b70b99)
- daily 페이지: concepts/daily/2026-09-27.md 생성

## [2026-09-28] daily-sync | 인덱스 +46/+42, 레지스트리 35개 폴더, 크론 에러 0건, 작업 변경 104개
- 인덱스: 신규 46 / 갱신 42 (텍스트 없음 스킵 0), 총 17,324개 (FTS 17,065, 357.2MB). 루트별 hermes 12,443 / projects 4,320 / documents 290 / wiki 271
- 레지스트리: 35개 폴더 (git 14 / 로컬 21) — 신규 폴더 없음
- 크론 에러 0건 — 2일 연속 안정 (09-24~25 인퍼런스/타임아웃 다발 이후 회복 유지)
- 작업 변경 104개: my-local-agent 75 (v0.45.0~v0.46.0 — 시작 전 묻기·부분 수정·백그라운드 UX, 빈 업무 후보+오류 4회 중단, 감시 폴더 쓰기+무인 실패 원인 보존 + 현장 체크리스트 §11~12), post1 1, auto-trading 1 / git 커밋 3개 저장소 (my-local-agent 20개: 6201f2e 등, post1 31bc814, memories 93c64cc)
- daily 페이지: concepts/daily/2026-09-28.md 생성

## [2026-10-02] daily-sync | 인덱스 +14/+9, 레지스트리 35개 폴더, 크론 에러 0건, 작업 변경 32개
- 인덱스: 신규 14 / 갱신 9 (텍스트 없음 스킵 0), 총 17,367개 (FTS 17,108, 357.6MB). 루트별 hermes 12,465 / projects 4,328 / documents 299 / wiki 275
- 레지스트리: 35개 폴더 (git 14 / 로컬 21) — 신규 폴더 없음 (전일과 동일)
- 크론 에러 0건 — 6일 연속 크론 안정 유지, 정상.
- 작업 변경 32개: park_watch (주차 감시) 스크립트 하루 5회 수정 보강(백업: 1042/1043_bigo/1046_37/1137_step/1139_holiday, 최종 17:37) + 상태 파일 3종, post1 1 (커밋 bce81f2), auto-trading 리포트 2 (라이브 추적 데이터 자동 갱신), 스킬 2건(korean-brokerage-trading-api + backtest-live-parity.md 신규, park-empty-spot-watch) / git 커밋 2개 저장소 (post1 bce81f2, memories a6a3341)
- daily 페이지: concepts/daily/2026-10-02.md 생성

## [2026-10-01] daily-sync | 인덱스 +6/+26, 레지스트리 35개 폴더, 크론 에러 0건, 작업 변경 43개
- 인덱스: 신규 6 / 갱신 26 (텍스트 없음 스킵 0), 총 17,352개 (FTS 17,093, 357.5MB). 루트별 hermes 12,453 / projects 4,328 / documents 297 / wiki 274
- 레지스트리: 35개 폴더 (git 14 / 로컬 21) — 신규 폴더 없음
- 크론 에러 0건 — 5일 연속 안정
- 작업 변경 43개: auto-trading 16 (백테스트 복구 — 시뮬레이터 NH 모의투자 도메인 시세 미호출, 실행라벨 거짓 표시 수정, 유니버스 SK하이닉스→KB금융), post1 1, lotto-predictor 1 / git 커밋 3개 저장소 (post1 0c00444, auto-trading 3, memories 856563f)
- daily 페이지: concepts/daily/2026-10-01.md 생성
- 인덱스: 신규 11 / 갱신 19 (텍스트 없음 스킵 0), 총 17,335개 (FTS 17,076, 357.3MB). 루트별 hermes 12,446 / projects 4,324 / documents 293 / wiki 272
- 레지스트리: 35개 폴더 (git 14 / 로컬 21) — 신규 폴더 없음
- 크론 에러 0건 — 3일 연속 안정
- 작업 변경 32개: car-year-lookup 9 (카히스토리 직접 조회 — 캡처·연식 채우기·현황 갱신, 조회금지 가짜목록 분리), auto-trading 2 (실시간 매매 기록), post1 1 / git 커밋 2개 저장소 (post1 76b24ee, memories 40d8989)
- daily 페이지: concepts/daily/2026-09-29.md 생성

## [2026-10-05] daily-sync | 인덱스 +3/+6, 레지스트리 35개 폴더, 크론 에러 0건, 작업 변경 14개
- 인덱스: 신규 3 / 갱신 6 (텍스트 없음 스킵 0), 총 17,380개 (FTS 17,121, 357.7MB). 루트별 hermes 12,469 / projects 4,331 / documents 302 / wiki 278
- 레지스트리: 35개 폴더 (git 14 / 로컬 21) — 신규 폴더 없음
- 크론 에러 0건 — 안정 상태 계속.
- 작업 변경 14개: post1 1 (개인사이트 업데이트, 커밋 b635432), auto-trading 1 (주간 시장 분석 리포트), .hermes 메모리/크론 상태 백업 (커밋 ae821c0) / git 커밋 2개 저장소 (post1 b635432, memories ae821c0)
- daily 페이지: concepts/daily/2026-10-05.md 생성

## [2026-10-03] daily-sync | 인덱스 +6/+10, 레지스트리 35개 폴더, 크론 에러 0건, 작업 변경 20개
- 인덱스: 신규 6 / 갱신 10 (텍스트 없음 스킵 0), 총 17,373개 (FTS 17,114, 357.6MB). 루트별 hermes 12,467 / projects 4,329 / documents 301 / wiki 276
- 레지스트리: 35개 폴더 (git 14 / 로컬 21) — 신규 폴더 없음
- 크론 에러 0건 — 7일 연속 크론 안정 유지, 정상.
- 작업 변경 20개: post1 1 (개인사이트 업데이트, 커밋 fbe8758), auto-trading 2 (실전 라이브 추적 리포트 자동 갱신), lotto-predictor 2 (로또 추적기+예측), .hermes 메모리 백업 (커밋 94a5212) / git 커밋 2개 저장소 (post1 fbe8758, memories 94a5212)
- daily 페이지: concepts/daily/2026-10-03.md 생성

## [2026-11-01] daily-sync | 인덱스 +269/+51, 레지스트리 47개 폴더, 크론 에러 0건(24h), 작업 변경 851개
- 인덱스: 신규 269 / 갱신 51 (텍스트 없음 스킵 1), 총 14,157개 (FTS 14,157, 본문 445.3MB, index.db 584.7MiB·613.2MB). 루트별 projects 11,509 / hermes 2,109 / documents 349 / wiki 190
- 레지스트리: 47개 폴더 (git 19 / 로컬 28) — 신규 `web-craft` 1개
- 크론 에러: 24h 0건 / 96h 3건(전량 2026-10-28 06:00 HTTP 410 모델 폐기, 기분석·복구 완료). 게이트웨이 10-25 22:03 기동 후 6일 7시간 무재시작
- 작업 변경 851개(요약 336, AppleDouble 0): my-media-agent 228(소리를보는아이 EP01 26컷 프리비즈·animatic / ep09_ani 아바타 18클립 $2.0178·마크·asm_list / 캐릭터시트_단발여성 동작5종), k-shorts-automaker 40(AI11 공개, AI12·AI04 예약, gate_check 보강), web-craft 23(신규), skills 23개정 / git 커밋 3개 저장소 (post1 d8e32ec, skills fcfcd5f, memories 5dfe9f4)
- daily 페이지: concepts/daily/2026-11-01.md 생성

## [2026-11-02] daily-sync | 인덱스 +198/+64, 레지스트리 48개 폴더, 크론 에러 0건(24h), 작업 변경 4,714개(실변경 1,490)
- 인덱스: 신규 198 / 갱신 64 (텍스트 없음 스킵 1), 총 14,355개 (FTS 14,355, 본문 425.9MB, index.db 586.7MiB·615.2MB). 루트별 projects 11,686 / hermes 2,129 / documents 349 / wiki 191
- 레지스트리: 48개 폴더 (git 20 / 로컬 28) — 신규 `arch-maker` 1개(`0ccb84e` ArchVibe 3D Studio initial commit)
- 크론 에러: 24h 0건 / 96h 0건 — 5일 연속 무에러. 게이트웨이 10-25 22:03 기동 후 7일 7시간 29분 무재시작
- 작업 변경 4,714개(요약 3,508): `~/.hermes/tools/python-3.14…` 툴체인 3,224건 제외 실변경 1,490(요약 284) — my-media-agent 144(`소리를보는아이` EP01 26컷 생성 $9.0249·fcproj·animatic / EP02 22컷 프리비즈), arch-maker 48(원당동 1000-15 4개 안·mcp_server), k-shorts-automaker 31(AI13 11-02 20:00 예약·trending), build-plan 13(DXF 도면 임포트, 미커밋), web-craft 4(video-tools), auto-trading 1(주간리포트), post1 1(`571475c`), skills 15개정 / git 커밋 4개 저장소 (arch-maker 0ccb84e, post1 571475c, skills 7ddb322, memories f013b08)
- captures 3,786행·352.3MB = 본문의 82.7% — 색인 제외 승인 대기 유지(정책 변경 없음). index.db 실측 615.2MB로 600MB 라인 초과 지속
- daily 페이지: concepts/daily/2026-11-02.md 생성

## [2026-11-03] daily-sync | 인덱스 +35/+44, 레지스트리 48개 폴더, 크론 에러 0건(24h), 작업 변경 436개(실변경 114)
- 인덱스: 신규 35 / 갱신 44 (텍스트 없음 스킵 1), 총 14,390개 (FTS 14,390, 본문 426.2MB, index.db 587.2MiB·588MB). 루트별 projects 11,707 / hermes 2,139 / documents 352 / wiki 192
- 레지스트리: 48개 폴더 (git 20 / 로컬 28) — 신규·제거 0
- 크론 에러: 24h 0건 / 96h 0건 — 6일 연속 무에러. 게이트웨이 10-25 22:03 기동 후 8일 7시간 27분 무재시작(예방 재시작 권장). 자기 실행 헤더 정상(11-02 FAILED 아님)
- 작업 변경 436개(요약 131): `~/.hermes/tools` cv2(5.0.0.93) 설치 17건 제외 실변경 114(AppleDouble 0) — arch-maker 36(3DM 내보내기 rhino3dm·사이트 에디터·사다리꼴 clip 수정, 커밋 9ea23ec), k-shorts-automaker 33(mzeN0BXR4e0 심해 괴생물 9컷·TTS 35.8초·접촉시트 9장·trending 05:12), my-media-agent 13(23:30 통계 배치·구독자 12), skills 13(9개 개정, underlay-trace.md·headless-interaction-test.md 신규), auto-trading 2(live_track/live_state), post1 1(fa27ff9) / git 커밋 4개 저장소 (arch-maker 9ea23ec, post1 fa27ff9, skills a7d5e20, memories 54ca86f)
- captures 3,786행·352.3MB = 본문의 82.7% — 색인 제외 승인 대기 유지(정책 변경 없음). index.db 실측 588MB
- 남은 리스크: 발행큐 11-03 21:00 AI08(백조)↔애니07 슬롯 충돌 미해소 · fallback_providers 구형 v4-flash-0731 지목(승인 대기)
- daily 페이지: concepts/daily/2026-11-03.md 생성

## [2026-11-04] daily-sync | 인덱스 +51/+51, 레지스트리 48개 폴더, 크론 에러 1건, 작업 변경 216개
- 인덱스: 신규 51 / 갱신 51 (텍스트 없음 스킵 1), 총 14,441개 (FTS 14,441, 본문 426.6MB, index.db 587.9MB). 루트별 projects 11,743 / hermes 2,151 / documents 354 / wiki 193
- 레지스트리: 48개 폴더 (git 20 / 로컬 28) — 신규·제거 0
- 크론 에러: 24h 1건 / 96h 1건 — 6일 연속 무에러 끊김. `애니판 발행`(44c14e38e9ee, 11-03 17:00) `RecursionError`(프레임워크 stdout 프록시 체인, 게이트웨이 10-25 22:03 기동 후 9일 7시간 27분 무재시작) → job 본문 미실행·재시도 미설정 → 애니판 9/10에서 하루 지연. 자기 실행 헤더 정상(11-03 FAILED 아님)
- 작업 변경 216개(요약 138, AppleDouble 0): arch-maker 46+커밋 20(제안서 63KB·proposal assets 6장, 사업성 모듈 sunCalc/revenue/costCalc/regCheck/evacCheck 신규, 건물외곽 자유 폴리곤 4/5/6각·꺾음점 드래그·실시간 건폐율, 좌표계 통일, docs/DEFAULT_PIPELINE.md 정본), k-shorts-automaker 45(tfwF3987bMI=AI14 드론쇼 완결·12:00 공개 HtAu5BFtAno·release_queue AI08 20:00 조정으로 슬롯 충돌 해소·trending 04:35 DB 482), my-media-agent 11(23:30 통계 배치), skills 20(12종 개정, lh84-key-figures·lh-case-library·datago-bldrgst 신규), auto-trading 2, post1 1(b7461f5) / git 커밋 4개 저장소 (arch-maker 20, post1 b7461f5, skills ab2251d, memories 1c91e60)
- captures 3,786행·352.3MB = 본문의 82.6% — 색인 제외 승인 대기 유지(정책 변경 없음). index.db 실측 588MB
- 조치 필요: ①게이트웨이 예방 재시작(오늘 05:30~17:00 창) ②애니판 발행 job 지연 재시도 20분 추가 ③애니10 수동 1회 실행으로 9/10→10/10 복구 · 리스크 유지: fallback_providers 구형 v4-flash-0731 지목(승인 대기)
- daily 페이지: concepts/daily/2026-11-04.md 생성

## [2026-11-08] daily-sync | 인덱스 +685/+69, 레지스트리 49개 폴더, 크론 에러 0건, 작업 변경 292개(실변경)
- 인덱스: 신규 685 / 갱신 69 (텍스트 없음 스킵 1), 총 15,374개 (FTS 15,374, 원본 합계 3,115.9MB, index.db 599.9MiB — 전일 589.4MiB, 600MiB 선 직하). 루트별 projects 12,669 / hermes 2,147 / documents 361 / wiki 197
- 레지스트리: 49개 폴더 (git 20 / 로컬 29) — 신규·제거 0, 커밋 최신화만(arch-maker 11-08, post1 11-07, k-shorts 1,847→1,960)
- 크론 에러: 24h 0건 / 96h 0건 — 11-03 `RecursionError` 이후 5일 연속 무에러. 게이트웨이 11-07 09:23:56 재기동(PID 16315, v0.21.5 갱신) → 12일 무재시작 리스크 해소(현재 20시간)
- 작업 변경 6,470개 raw / 2,759 요약 → 툴체인 2,467 제외 실변경 292, AppleDouble 0: my-media-agent 201(`소리를보는아이` EP03 12컷 생성·승인 12건·cut03 재생성 $0.4944·유사도 평균 75.9%·검토 조립 컷1-12·ep03_full.fcproj, NEWTAKE MCP 연동), arch-maker 15·커밋 33(DWG 3종→심볼 500개·DWG/DXF 변환 복구·3D 외곽 폴리곤 정합), k-shorts 28(AI18 `EwZ-mM4MBCc` 33.88초 11-07 22:00 예약·containsSyntheticMedia true), post1 b9c957c, skills 21종 개정
- captures 3,786행·352.3MB = 본문의 81.1% — 색인 제외 승인 대기 유지(정책 변경 없음)
- 리스크(모두 승인 대기): collect_work.py 툴체인 미제외(보고 수치 부풀림)·daily-sync 지연 재시도 미설정·fallback_providers 구형 v4-flash-0731 지목 · 관찰: 심해 애니판30 3.27일 0회(공개 상태 점검 후보)
- daily 페이지: concepts/daily/2026-11-08.md 생성 · log.md 11-05~11-07 항목 누락(해당일 기록은 index.md에만 존재)

## [2026-11-09] daily-sync | 인덱스 +56/+40, 레지스트리 49개 폴더, 크론 에러 0건, 작업 변경 1,177개(실변경 139)
- (11-10 실행분에서 복원 — 당시 log.md 미기록)
- 인덱스: 신규 56 / 갱신 40, 총 15,425 (원본 합계 3,116.2MB, index.db 600.3MiB). 레지스트리 49개 폴더(신규·제거 0).
- 크론 에러 24h 0건 — 11-03 `RecursionError` 이후 6일 연속 무에러. 게이트웨이 11-07 09:23:57 기동 → 2일 20시간.
- 작업 변경 1,177 raw / 요약 864 → 툴체인 `.hermes/tools` 725 제외 실변경 139, AppleDouble 0.
- 주요: 🎬 신규 시리즈 `건축-이야기` 착수·당일 EP00(원당동 상가주택 46.7MB)+EP01(에펠탑 70.9초 48.4MB) 완성, arch-maker 20커밋(헤더 2줄·기본 설정값 저장·3D 조경·계단/문 버그 4계열), k-shorts AI19 `2WtLJlDwa18`(40.25초) 22:00 예약·AI 사용 공개 미저장 재현, auto-trading 주간(KOSPI −11.71%·bear 19일·데이터 파이프라인 5주 정지 지적), post1 `894adcc`, skills 9종 개정.
- captures 3,786행·352.3MB = 본문 81.1% — 색인 제외 승인 대기 유지. daily 페이지: concepts/daily/2026-11-09.md 생성.

## [2026-11-10] daily-sync | 인덱스 +256/+47, 레지스트리 49개 폴더, 크론 에러 0건, 작업 변경 232개
- 인덱스: 신규 256 / 갱신 47 (텍스트 없음 스킵 2,113), 총 **15,682** (daily 페이지 반영 후 15,683, FTS 15,683, 원본 합계 3,118.3MB, **index.db 602.9MiB ≈632MB** — 전일 600.3MiB, 600선 재돌파). 루트별 projects 12,957 / hermes 2,162 / documents 364 / wiki 199
- 레지스트리: **49개 폴더 (git 20 / 로컬 29) — 신규·제거 0**
- 크론 에러: **24h 0건 — 7일 연속 무에러**. 게이트웨이 11-09 07:19:30 재기동(PID 906) → 가동 22시간(프록시 누적 리스크 없음)
- 작업 변경 2,122 raw → 요약 232, AppleDouble 0: my-media-agent 158(건축-이야기 EP01~EP04 4편 최종 마스터, 모션 인포그래픽 전환 67.1/74.6/74.4/73.9초, `tts_paced_ep.py`), arch-maker 17(DXF/PDF 도면 임포트 파이프라인 — 시트 분해→픽셀 워터세드, **미커밋 18건**), k-shorts 23(`sjlDbiu-RXY` 43.75초 11-09 20:00 KST 예약·AI 사용 공개 4연속 미저장·trending DB 743), auto-trading 2(11-09 15:45 bear·노출 0·4,727,432원 −5.45%), post1 `d38a4b8` / git 커밋 3개 저장소(post1 1, skills 1, memories 1 — **arch-maker 0**)
- skills 6종 개정: `dxf-plan-import` 신규, `floorplan-vector-import`(+pdf-vector-extraction·overmerge-diagnosis), `arch-maker-floor-plan`(+cad-pdf-import), `shortform-video-finishing`(+animated-infographics·scripts/anim_info.py), `korean-shorts-full-pipeline`, `stock-analysis-pipeline`(v1.8.0)
- captures 3,786행·352.3MB = 본문 435.9MB의 **80.8%** — 색인 제외 승인 대기 유지(정책 변경 없음)
- 리스크(모두 승인 대기): ①arch-maker·my-media-agent 미커밋(롤백 지점 없음) ②`collect_work.py` 툴체인 미제외 ③captures 색인 제외 ④daily-sync 지연 재시도 ⑤`fallback_providers` 구형 지목
- daily 페이지: concepts/daily/2026-11-10.md 생성 · log.md 11-09 항목 복원

## [2026-11-12] daily-sync | 인덱스 +277/+61, 레지스트리 49개 폴더(변동 0), 크론 에러 1건(재발 확정), 작업 변경 5,986개(요약 385)
- 인덱스: 신규 277 / 갱신 61 (텍스트 없음 스킵 1), 총 15,973개 (FTS 15,973, 원본합계 3,120.1MB). 루트별 projects 13,249 / hermes 2,155 / documents 368 / wiki 201. 유형별 web 4,444·code 4,017·config 3,718·doc 2,712·image 717·pptx 104. **index.db 605.7MiB(≈635MB)**, 전일 603.5MiB 대비 +2.2MiB
- 레지스트리: 49개 폴더 (git 20 / 로컬 29) — 신규·제거 0
- ⚠ 크론 에러 24h **1건 — `성과 지표 수집`(2a9822bcc83f) 2026-11-11 23:30 script failed, `KeyError: '2026-10-25'`**. 원인 확정: `my-media-agent/tools/export_stats.py` `build_trend()`에서 `daily_keys=days[-14:]`(버킷 14일)인데 `stack()` 루프가 전체 `days`를 순회 → `history.csv`가 15일치(10-25~11-11)가 된 이번 실행에서 창 밖 날짜 유입. weekly(`wks[-8:]`)·monthly(`mos[-6:]`) 동일 구조의 잠재 버그. **결정적 버그라 패치 없이는 매일 23:30 재발 — 조치 필요**. 수정안(1줄, 승인 대기): `for d in [x for x in days if key_of(x) in buckets]:`. 파급은 `summary`/`trend`만 — `stats/ko_cache.json`·`durations.json`·`work/stats_log/*`는 23:30자 부분 산출(ai06 1,077·ai10 2,034·ai11 1,007뷰)
- 게이트웨이 PID 906, 11-09 07:19:30 기동 → **2일 22시간 11분** 무재시작(3일 임계 11-12 오후~11-13). self-check: 11-11 05:33:28 실행 파일 FAILED 아님
- 작업 변경 5,986개 raw → 요약 385(AppleDouble 0): **my-media-agent 268** — 🎬 **`건축-이야기` EP05~EP10 6편 당일 렌더**(245파일, 17:45~22:33): 사그라다파밀리아 19:51·타지마할 20:06·숭례문 20:31·경회루 21:39·콜로세움 21:47·피사의사탑 22:31, 각 31~38MB `_최종`+`_모션인포`, `shots` 16컷·`motion/*.json`·`tts`·`build_overlays`; 공용 계층 `compose_anim.py`·`motion_lib.py`(22:26)·`tts_paced_ep.py`(22:04)·`tools/{motion_lint,word_times,render_sheet}`. 시리즈 EP01 `HC0WYkFu2Ng`·EP02 `oxgHghr-ZME`·EP03 `LXR1sNB6tqo`(11-11 15:19) 공개 = 3편, **EP04~EP10 7편 렌더 완료·업로드 대기**(arch_publish.json 1~3만), EP10 `publish.json` 메타 준비; **arch-maker 47파일·커밋 24건** — `tools/dxf_layers.py` 신규(4F 도면 **13실 이름 정확·문 8/8·창 3/3·110ms** vs 기존 11실·문·창 0·1740ms), 도면 보기 240dpi + `_sheets()` 폴백 + `open_doc()` 한글 인코딩(cp1252 오독) 수정, `dxf_compare.py` 검수, `docs/dxf_import_worklog.md`(남은 과제 4건); **k-shorts 31** — `8FOm5LaSicM`→**`exN9I6cD2F4`**(41.25초·1080×1920·shorts_ok·private·publishAt 11-11T11:00Z=20:00 KST), ★**`containsSyntheticMedia` true 저장 — 5연속 미저장 해소**; auto-trading 2 — 11-11 15:45 bear·노출 0·**4,716,602원(−5.67%)**·`LATEST.md` 10-02 정지 지속; post1 `ce1dd5f`; skills 13종 개정(21파일: cad-drawing-pipeline·batch-file-patching·arch-maker-floor-plan+refs5·stock-analysis-pipeline+notes·k-shorts-automaker·youtube-publish-operations·media-agent-studio-ops·cut-canvas-ops·arch-episode-production·series-episode-scripting·motion-graphics-spec·shortform-video-finishing·cron-job-maintenance) / git 커밋 5개 저장소(arch-maker 24·my-media-agent 2·post1 1·skills 1·memories 1)
- captures 3,786행·352.3MB = 본문 437.5MB의 **80.5%** — **색인 제외 승인 대기 유지(정책 변경 없음)**
- ⚠ 미커밋: my-media-agent **467**(+2)·arch-maker **17**(새벽 DXF 작업분, 롤백 지점 없음)·auto-trading 14·k-shorts 7(unborn main)
- 개선 제안: ①`export_stats.py` 14일창/전체순회 불일치 1줄 패치(승인 대기) ②건축 시리즈 EP04~EP10 발행 배치(7편 대기) ③arch-maker 새벽 작업분 커밋 ④`collect_work.py` 툴체인 미제외·captures 색인 제외(승인 대기) ⑤게이트웨이 3일 도달 전 예방 재시작 검토
- daily 페이지: concepts/daily/2026-11-12.md 생성

## [2026-11-11] daily-sync | 인덱스 +44/+52, 레지스트리 49개 폴더, 크론 에러 0건, 작업 변경 136개
- 인덱스: 신규 44 / 갱신 52 (텍스트 없음 스킵 1), 총 **15,727** (FTS 15,727, 원본 합계 3,118.7MB, **index.db 603.5MiB** — 전일 602.9MiB). 루트별 projects 12,987 / hermes 2,174 / documents 366 / wiki 200
- 레지스트리: **49개 폴더 (git 20 / 로컬 29) — 신규·제거 0**
- 크론 에러: **24h 0건 — 8일 연속 무에러**. 게이트웨이 PID 906, 11-09 07:19:30 기동 → 가동 1일 22시간 12분
- 작업 변경 195 raw → 요약 136, AppleDouble 0: arch-maker 31(도면→plan/1 JSON 규격 `dxf_to_json`·기본모델 매칭 `template_import`·이름 정규화 `room_names`·일치율 측정기 `plan_match` 27→100%, 문·창 벽 스냅 2F 17/18·21/21, CAD 변환 서비스 상시화 5스크립트, **커밋 30건**), k-shorts 59(`5F-uXBzIepA`→`aACQVKiKnVA` 38.67초 11-10 22:00 KST 예약·AI 사용 공개 5연속 미저장·trending DB 799·**커밋 0건 unborn main**), my-media-agent 11(23:30 통계 배치·ai10 2,034뷰·심해 애니판30 3뷰·**미커밋 465**), auto-trading 2(11-10 15:45 bear·노출 0·4,725,057원 −5.50%·`LATEST.md` 10-02 정지), post1 `d55eb5b` / git 커밋 4개 저장소(post1 1, arch-maker 30, skills 1, memories 1)
- skills 8종 개정: `llm-wiki`, `production-deploy-verification`, `stock-analysis-pipeline`(+session-notes), `cad-drawing-pipeline`(+2 refs), `floorplan-vector-import`(+building-outline-and-lot-fit), `korean-land-intake`(+lot-fit-verification·lot_fit_probe.py), `arch-maker-floor-plan`(+2 refs), `web-ui-verification`
- captures 3,786행·352.3MB = 본문 436.2MB의 **80.8%** — 색인 제외 승인 대기 유지(정책 변경 없음)
- 리스크(모두 승인 대기): ①**k-shorts 저장소 커밋 0건(롤백 지점 없음)** ②my-media-agent 미커밋 465 ③`collect_work.py` 툴체인 미제외 ④captures 색인 제외 ⑤daily-sync 지연 재시도 ⑥`fallback_providers` 구형 지목
- daily 페이지: concepts/daily/2026-11-11.md 생성

## [2026-11-13] daily-sync | 인덱스 +102/+68, 레지스트리 50개 폴더(신규 three-demos), 크론 에러 1건(2일 연속 확정 버그), 작업 변경 1,658개(실변경 204)
- 인덱스: 신규 102 / 갱신 68 (텍스트 없음 스킵 3), 총 16,075개 (FTS 16,075, 원본합계 3,132.6MB). 루트별 projects 13,317 / hermes 2,186 / documents 370 / wiki 202. 유형별 web 4,451·code 4,043·config 3,754·doc 2,741·image 717·pptx 104·data 74·other 72. **index.db 606.8MiB(≈636MB)**, 전일 605.7MiB 대비 **+1.1MiB**
- 레지스트리: **50개 폴더 (git 20 / 로컬 30) — 신규 1개 `three-demos`**(로컬, git 미초기화: three.js 데모 4종 + `out/EP12·EP13 3분 렌더`)
- ⚠ 크론 에러 24h **1건 — `성과 지표 수집`(2a9822bcc83f) 2026-11-12 23:30 script failed, `KeyError: '2026-10-25'`**. 전일(11-11 23:30)과 **동일 traceback = 2일 연속 확정 버그**. 원인: `my-media-agent/tools/export_stats.py` `build_trend()`가 `daily_keys=days[-14:]`로 14일 버킷만 만드는데 `stack()` 루프는 전체 `days`를 순회 → history.csv가 15일치가 된 실행부터 매번 터짐(주별 `wks[-8:]`·월별 `mos[-6:]`도 동일 구조 잠재). **패치 없이는 매일 23:30 재발 — 조치 필요**. 수정안(1줄, 승인 대기): `for d in [x for x in days if key_of(x) in buckets]:`. 파급은 `summary`/`trend` JSON만(`stats/ko_cache.json`·`durations.json`·`work/stats_log/*`는 정상 산출)
- 게이트웨이 PID 906, 11-09 07:19:30 기동 → **3일 22시간 12분 무재시작(3일 임계 초과)** — `RecursionError` 리스크, 예방 재시작 권고(승인 대기). self-check: 11-12 05:38 daily-sync 실행 FAILED 아님(창도 1일치 정상)
- 작업 변경 1,658 raw → 요약 402(**툴체인 `.hermes/tools` 198 제외 실변경 204**, AppleDouble 0): **my-media-agent 72** — 🎬 **`건축-이야기` EP11 「옛서울역」 완성**: 21:14 TTS(`build_ep11_tts.py`) → 21:21 FilmCraft 조립(`build_fc.py` 12KB)·`bgm_ep11.wav` → 21:37 모션 16컷(`build_overlays.py`) → 21:38 `composite.py` → **`final/ep11_v1.mp4` 194MB→`_30mb` 17MB, `ep11_v2.mp4` 44MB→`_30mb` 18MB**; 공용 `lint_style.py`·`make_cards.py`·`style.json`·`기획.md` 갱신; **`three-demos` 신규 22파일** — `sangga-house`(3D 조감 +`plan.json` 20KB·`app_3d_*.png` 7장·`aerial*.mp4`), `pyramid`, `sydney`, `painterly-island` + **`out/건축이야기_EP12_쿠푸의피라미드_3분.mp4`(14MB·00:54)·`EP13_시드니오페라하우스_3분.mp4`(19MB·00:58) = 3분 포맷 확장 렌더**; **arch-maker 20파일·20커밋** — 3D 조감 기본 화면(남동 3/4 시점·대지 주변 철망/녹지/보도·대지 초록 제거·바닥도면 토글 기본 OFF), 화살표 이동 시 다각형 꼭짓점 동기, 불러온 도면 다각형 방 선택·이동·크기조절, 건물 밖 글자 제외 + 상가층 예외(상가·화장실·EV·계단실만), EV·계단실 북쪽 나란히, 방 추출 4기준 + 큰 면 내부 벽선 분할(**방 54→61, 전 층 겹침 0, 문 61/68 포함**), `interior_fit.py` 78KB·`draft_layout.py` 39KB·`cad_convert_server.py` 107KB, **새벽 미커밋 17건 전량 커밋(현재 0 = 해소)**; **k-shorts-automaker 30** — AI 해외화제 「로봇 벽돌공」`2-Q2F0Fcx4A` → **`8_D4jrSwbKk`**(16.4MB·private·publishAt 11-12 20:00 KST·verify ok), ⚠ **AI 사용 공개 미저장(API 필드 없음 — 스튜디오 수동)**, `publish_short.py` 수정, trending_db 05:06 갱신; **auto-trading 2** — 11-12 15:45 daily·intraday_am/pm 정상, core `411060` / high `035420`·`005930`, cost_basis 5,000,032; **post1** `62d8025`; **skills 45파일** — `unslop-ui` 신규(CC BY 4.0·references 5종), `video-unslop`(영상판), `threejs-timeline-episode`, `arch-maker-floor-plan` references 다수(room-extraction-from-faces·overlay-site-alignment·plan-editor-internals 등), `hermes-skill-authoring`+`skill_split.py`, `batch-file-patching`, `production-deploy-verification`+`poll_deploy.sh`, `youtube-publish-operations`, `stock-analysis-pipeline` / git 커밋 4개 저장소(arch-maker 20·post1 1·skills 20·memories 1)
- captures 3,786행·352.3MB = 본문 438.1MB의 **80.4%** — 색인 제외 승인 대기 유지(정책 변경 없음)
- 새 관찰: **`index.db`에 `._*`(AppleDouble) 경로 행 2,302개 = 전체 16,075의 14%** — 파일명 잡음·검색 오염. prefix 스킵은 색인 정책 변경이라 승인 대기
- ⚠ 미커밋: my-media-agent **467**(3일째 동일 — 워킹트리에만 적재) · auto-trading 14 · k-shorts 7(unborn main) · arch-maker 0
- 개선 제안: ①`export_stats.py` 14일창/전체순회 불일치 1줄 패치(**2일 연속 재발 — 최우선 승인 대기**) ②게이트웨이 예방 재시작(3일 22시간 초과) ③my-media-agent 467건 커밋(롤백 지점 확보) ④`._*` 색인 스킵·captures 제외(승인 대기) ⑤건축 시리즈 EP04~EP10 발행 7편 + EP12·EP13 3분판 발행 계획
- daily 페이지: concepts/daily/2026-11-13.md 생성

## [2026-11-14] daily-sync | 인덱스 +160/+35, 레지스트리 50개 폴더(신규·제거 0), 크론 에러 1건(3일 연속 동일 버그 — 조치 필요), 작업 변경 672개(요약 251)
- 인덱스: 신규 160 / 갱신 35 (텍스트 없음 스킵 1), 총 **16,235개** (FTS 16,235, 원본 합계 3,133.7MB). 루트별 projects 13,460 / hermes 2,200 / documents 372 / wiki 203. 유형별 web 4,480·code 4,094·config 3,815·doc 2,760·image 717·pptx 104·data 74·other 72. **index.db 608.4MiB(≈638MB)**, 전일 606.8MiB 대비 **+1.6MiB**
- 레지스트리: **50개 폴더 (git 20 / 로컬 30) — 신규·제거 0** (날짜·커밋수만 갱신: post1→2026-11-13, k-shorts 파일 2,829→2,954행)
- ⚠ 크론 에러 24h **1건 — `성과 지표 수집`(2a9822bcc83f) 2026-11-13 23:30 script failed, `KeyError: '2026-10-25'`** — 11-11·11-12에 이어 **3일 연속 동일 traceback = 확정 버그**. 원인 불변: `export_stats.py` `build_trend()`의 `daily_keys=days[-14:]`(14일 버킷) vs `stack()` 전체 `days` 순회. 파급은 `summary`/`trend` JSON만. **수정안(1줄, 승인 대기)**: `for d in [x for x in days if key_of(x) in buckets]:`. 그 외 `RecursionError`·프로바이더 4xx·Broken pipe 0건
- 게이트웨이 PID 906, 11-09 07:19:30 기동 → **4일 22시간 10분 무재시작(3일 임계 1.9배)** — 예방 재시작 권고(승인 대기). `~/.hermes/.restart_pending.json`(11-14 00:26) 마커가 남아 있음 = 재시작 요청 미이행
- 작업 변경 672 raw → 요약 251(AppleDouble 0): **`three-demos`(로컬·비git) 166** — `원리` 시리즈 9편 체계화(`series.json` EP01~EP09) + **첫 3분 편 EP09 ABS(172초) 완성**: `ep09_abs/master.mp4` 62MB → `원리_EP09_ABS_172s.mp4` 8.4MB(02:00), `tools/{physics_abs.py,verify_abs.py,verify_scene.js,render_abs.js}` 신규, 렌더 반복 EP01 v4~v10·EP02 v5·v6·EP05 v2·v3·EP06 v2·v3·EP07 v2·v3·EP08 v2~v7 + `_cc_sample_EP01`·`쇼츠_EP13_시드니_50s`, `out/` mp4 46개; **k-shorts 40** — AI23 「엑소스켈레톤」`NCXSnIShzD0`→**`KQ2ui91NlLE`**(39.9MB·private·11-13 20:00 KST·재생목록 29개·verify ok, ⚠ **AI 사용 공개 미저장**), trending DB 928개(신규 2)·`release_queue.md`; **my-media-agent 9** — 23:30 통계 배치가 `summary`/`trend`만 실패(`history.csv` 392행·`ko_cache.json`·`durations.json`·`stats_log/latest.json` 정상); **lotto-predictor 3** — 1,249회차 예측 `20261113.json`(20:01); **auto-trading 2** — 11-13 15:45 bear·노출 0·**4,700,357원(−5.99%)**·core `411060` 19주; **post1** `9c4b4d1`; **skills 신규 `principles-series-pipeline`**(SKILL.md 114줄 + references 9종: threejs-scene-craft·motion-craft·gear-meshing·verify-patterns·post-processing-cc·detail-standards·flow-visuals·production-stack·blender-integration) / git 커밋 3개 저장소(post1 1·skills 1·memories 1)
- captures 3,786행·352.3MB = 본문 439.0MB의 **80.2%** — 색인 제외 승인 대기 유지(정책 변경 없음)
- 새 관찰: **`._*`(AppleDouble) 색인 행 2,302 → 88로 급감**(디스크 `find ~/projects -name '._*'` 0건) — `prune_missing()`이 잔재를 회수한 결과, 남은 88행은 `my-media-agent/projects/법률사례-홍보/`. `._*` 색인 스킵 정책 우선순위 하향
- 새 관찰: `series.json`의 `format.max_seconds: 60`이 172초 EP09와 **규격 충돌** — 3분 포맷 필드 분리 검토 필요
- ⚠ 미커밋: my-media-agent **467**(4일째 동일) · auto-trading 14 · k-shorts 7(unborn main) · three-demos **비git**(166파일 롤백 지점 없음) · arch-maker 0
- 개선 제안: ①`export_stats.py` 1줄 패치(**3일 연속 재발 — 최우선 승인 대기**) ②게이트웨이 재시작(4일 22시간 + 마커 미이행) ③my-media-agent 467건 커밋 ④k-shorts AI 사용 공개 수동 체크리스트 단계 추가 ⑤`series.json` 60초/3분 규격 분리
- daily 페이지: concepts/daily/2026-11-14.md 생성
## [2026-11-15] daily-sync | 인덱스 +232/+76, 레지스트리 51개 폴더(신규 ablelaw-promo 1), 크론 에러 0건, 작업 변경 3,083개(요약 344)
- 인덱스: 신규 232 / 갱신 76 (텍스트 없음 스킵 22), 총 **16,464개** (FTS 16,464, 원본 합계 3,137.3MB). 루트별 projects 13,674 / hermes 2,213 / documents 373 / wiki 204. 유형별 web 4,486·code 4,156·config 3,936·doc 2,791·image 717·pptx 104·data 77·other 72. **index.db 610.3MiB**, 전일 608.4MiB 대비 **+1.9MiB**
- 레지스트리: **51개 폴더 (git 20 / 로컬 31) — 신규 `ablelaw-promo` 1개**(로컬·63파일), post1 최근커밋 11-13→11-14, car-year-lookup 5,837→5,847행, k-shorts 2,954→3,256행
- ✅ 크론 에러 24h **0건** — 11-13 23:30 `성과 지표 수집`(`KeyError: '2026-10-25'`) 이후 첫 무에러일. `export_stats.py`가 **11-14 16:41 수정**되어(`stack()`에 `if k in buckets` 가드 + 창 키 전달) 23:30 실행이 **`silent` 정상**(`latest.json`·`history.csv` 갱신) = 11-11~11-13 3일 연속 버그 종료. `output/*/2026-11-1{4,5}*.md` 실패 마커도 0건(daily-sync 자기 실행 정상)
- 게이트웨이 PID 906, 11-09 07:19:30 기동 → **5일 22시간 무재시작(3일 임계 2.0배)**. `~/.hermes/.restart_pending.json`(11-14 12:09, via_service true) 마커 **미이행 지속** — RecursionError 재발 전 예방 재시작 권고
- 작업 변경 3,083 raw → 요약 344(유효 AppleDouble 88행, 변동 0): **my-media-agent 164** — `건축-이야기` **롱폼 02 「노트르담」** 야간 완주(8챕터 96컷 2,564자, 장면 32장 실패 0, TTS 96개 308.8초, 01:00:32→01:15:22 = build 346.5초), 마스터 **825MB → 배포본 62MB**(720p, −16.2 LUFS / peak −1.2), `_nightly.json` done·`_queue.json` 후속 5편 대기; **k-shorts 55** — 11-14 2편 발행 `IvS7YuhgJ1w`(12:00·38.3MB)·`D7ILqCf1SFo`(20:00·29MB) 둘 다 private, ⚠ AI 사용 공개 미저장 반복, `tmp_*_1114.py` 실험 스크립트 다수; **ablelaw-promo 49(신규)** — 에이블 **90초 홍보영상 v3 확정**(23MB·1920×1080·30fps·−16.0 LUFS·전구간 번인, v1 112초→v2 모션2배→v3 90초, "직접 법정"→"직접 설명" 교체) + **9:16 전용 3종**(shorts_a 12s/6.3MB·b 30s/15MB·c 18s/9.3MB, 동일 VO 재사용); **three-demos 13** — `원리` **EP10 「ESC」 172초 완성**(51체크 실패 0, master 83MB→10MB, 11:31); **car-year-lookup 13** — `standardize_rental.py`·`standardize_cnc.py`·`model_standard.py`·`verify_261107.py` + `차량모델표준.csv`·`표준매칭_검토.csv`(bak 2종); **web-craft 3** — 허브 `home.html`·`gallery.html` + `serve_hub.py`:8902(Range 지원); **auto-trading 1** — 11-14 주간(bear 24거래일째·노출 0·**4,700,357원 −5.99%**·주간 −0.48%·KOSPI −18.24% 대비 +12.3%p, 매도 0·매수 1건 미체결); **skills 22** — `youtube-publish-operations` references 4종 신규(channel-audit·longform-episode-build·oauth-console-setup·youtube-metrics-api)·content-performance-tracking·paid-batch-operations 등(커밋 26파일 +1,060/−146)
- git 커밋 3개 저장소: post1 `bd978ae` · skills `1b6b2f8`(+1,060/−146) · memories `4304a75`. **비git 3개 실측**: car-year-lookup·three-demos·ablelaw-promo `rev-parse` "not a git repository"
- captures 3,786행·352.3MB = 본문 440.0MB의 **80.1%** — 색인 제외 승인 대기 유지(정책 변경 없음)
- 새 관찰: **`path LIKE '%/._%'`는 오탐** — `_`가 LIKE 와일드카드라 `/.hermes/...`까지 잡혀 2,329행으로 집계됨. `basename(p).startswith('._')`로 재면 **88행**(전부 my-media-agent). 디스크 `._*`는 510개(색인은 88개만 포함, 변동 없음)
- 새 관찰: **롱폼 재개** — 메모리 정책은 "롱폼 보류(구독자 500/쇼츠 대박 시 재검토)"인데 `건축-이야기` 롱폼 02가 `_nightly.json`+`_queue.json` 야간 배치로 파이프라인화. 정책 문구와 실행 불일치 → BJ 확인 필요
- ⚠ 미커밋 적체 5일째 증가: my-media-agent **500**(467→500) · auto-trading 14 · k-shorts 8(unborn) — 롱폼 마스터 825MB·장면 이미지가 전부 워킹트리에만 있음
- 개선 제안: ①게이트웨이 재시작(5일 22시간 + 마커 미이행) ②my-media-agent 500건 커밋 ③k-shorts AI 사용 공개 수동 체크리스트 **차단 단계**로 승격 ④ablelaw-promo·three-demos git 초기화(롤백 지점 부재) ⑤롱폼 정책 문구 갱신 여부 결정
- daily 페이지: concepts/daily/2026-11-15.md 생성
## [2026-11-16] daily-sync | 인덱스 +135/+61, 레지스트리 51개 폴더(신규 0), 크론 에러 0건, 작업 변경 11,260개(요약 231)
- 인덱스: 신규 135 / 갱신 61 (텍스트 없음 스킵 9), 총 **16,598개** (FTS 16,598, 원본 합계 3,139.3MB). 루트별 projects 13,792 / hermes 2,228 / documents 373 / wiki 205. 유형별 web 4,486·code 4,171·config 4,011·doc 2,834·image 717·pptx 104·data 77·other 73. **index.db 611.4MiB(≈641MB)**, 전일 610.3MiB 대비 **+1.1MiB**
- 레지스트리: **51개 폴더 (git 20 / 로컬 31) — 신규·제거 0**, 날짜·최근커밋만 갱신(my-media-agent 11-16·arch-maker 11-15·post1 11-15)
- ✅ 크론 에러 24h **0건** — 실행 **148회 / 24 job**(silent 106·구형포맷 42, 실패 0). 11-13 `성과 지표 수집` KeyError 종료 후 3일 연속 무에러. 28ea…11-15 파일의 "FAILED" 매치는 프롬프트 본문 문자열
- 게이트웨이 PID 906, 11-09 07:19:30 기동 → **6일 22시간 무재시작(3일 임계 2.3배)**. `~/.hermes/.restart_pending.json` mtime이 **11-16 04:30으로 갱신**됐으나 내용 `requested_at`=**11-07 09:23** → 마커가 갱신·미이행 반복. RecursionError 예방 재시작 권고
- 작업 변경 11,260 raw → 요약 231(AppleDouble 0): **my-media-agent 162** — `건축-이야기` **롱폼 03 「파르테논」** 야간 완주(8챕터 96컷 2,594자, 장면 32 실패 0, TTS 96개 311.59초, 01:00:32→01:15:20 = build 353.07초), 마스터 **841MB(1080p·−16.2 LUFS/peak −1.2)** → 배포본 **63MB(720p·−16.3 LUFS/peak −0.7)**, `_nightly.json` done·`_queue.json` 다음 대기(성 바실리→하기아 소피아→부르즈 할리파); **골프 EP02 파이프라인 커밋 3건**(기획서 v3+96컷 대본·소재 배분 / TTS 96컷 327.5s+three.js 씬 29컷 / Blender 샤프트 13종 34컷+BGM 4구간 생성); **k-shorts 25** — 11-15 2편 발행 `8WClHBbHF4Q`(12:00·25.2MB)·`PIYPQs4AJkQ`(20:00·20.7MB) 둘 다 private 예약·verify ok, ⚠ **AI 사용 공개 미저장 4연속**, trending DB **1,021개**(신규 5·제작済 28 제외); **arch-maker 6** — 평면편집 삭제 UX 정리(커밋 4건: 전체 메뉴 삭제 버튼·계단실 버튼 복구·툴바 정리·내보낸 안 3개 남쪽2/남쪽3/동쪽수정3 추가 5층 60/60/59실); **auto-trading 1** — 11-09~13 주간 분석(bear 24거래일째·노출 0·KOSPI 5,290.53 +4.56%·고점 대비 −41.96%·MA200 −18.89%); **post1** 06:00 index.html(702KB)
- git 커밋 5개 저장소: post1 `7636110` · my-media-agent `0b25b61`·`062dcd4`·`3730043` · arch-maker `5e592d2`·`49b579b`·`24bf72d`·`7a3661b` · skills `4a8f7c3` · memories `420d438`
- captures 3,786행·352.3MB = 본문 440.5MB의 **79.9%** — 색인 제외 승인 대기 유지(정책 변경 없음). AppleDouble 색인 **88행**·디스크 `._*` 510개(변동 0)
- 새 관찰: **롱폼 야간 배치 3일 연속 무인 완주**(EP13 5:46 → EP14 5:53) — "01:00 조립 + 15분"이 표준 소요. 단 `script.json target_sec 480` vs 실제 **353초(73.6%)** 격차 = `series.json format.max_seconds 60` 충돌과 같은 뿌리(포맷 필드 분리 필요)
- ⚠ 미커밋 적체 6일째 증가: my-media-agent **517**(500→517, 롱폼 마스터 841MB가 워킹트리에만) · auto-trading 14 · k-shorts 8(unborn main)
- 개선 제안: ①게이트웨이 재시작(6일 22시간 + 마커 11-07 이후 미이행) ②my-media-agent 517건 커밋 ③k-shorts AI 사용 공개 **차단 단계** 승격 ④롱폼 `target_sec`/`max_seconds` 규격 분리
- daily 페이지: concepts/daily/2026-11-16.md 생성

## [2026-11-17] daily-sync | 인덱스 +150/+64, 레지스트리 51개 폴더(신규 0), 크론 에러 0건, 작업 변경 3,560개(요약 245)
- 인덱스: 신규 150 / 갱신 64 (텍스트 없음 스킵 9), 총 **12,961개** (FTS 12,961, 원본 합계 1,404.6MB). 루트별 projects 10,130 / hermes 2,249 / documents 376 / wiki 206. 유형별 code 4,216·config 4,073·doc 2,873·image 717·web 702·pptx 104·data 77·other 74. **index.db 152.2MiB(≈160MB)**, 전일 611.4MiB 대비 **−459.2MiB**
- 🔻 **총계 −3,637 / DB −75%는 버그 아님 = 외장 이관**: `car-year-lookup/captures`(3,786행·352.3MB) 디스크 0B, `/Volumes/My Passport/media/pc-archive/20261117/projects/car-year-lookup/captures`에 **3.8GB·11,100파일** 실존. 레지스트리 파일 수 5,847 → 296, projects 본문 352.3 → 69.0MB. `prune_missing()` 정상 회수 → **"captures 색인 제외(EXCLUDE_PATHS)" 승인 대기 항목 자연 종료**
- 레지스트리: **51개 폴더 (git 20 / 로컬 31) — 신규·제거 0**, 날짜·파일수만 갱신(arch-maker 11-17·post1 11-16·car-year-lookup 5,847→296·k-shorts 3,461→3,747)
- ✅ 크론 에러 24h **0건** — `executions.db` 실측 **801회 / 39 job** (completed 800·running 1·failed 0). 상위: 영상허브 감시 322·CAD 변환 감시 292(10분 주기 정상)·park-watch 66·인기급상승 52. `output/28ea…11-16_05-34-31.md`의 "FAILED"는 **자사 job 프롬프트 본문 문자열**(헤더로 확인) = 오탐. 11-13 KeyError 종료 후 4일 연속 무에러
- 게이트웨이 PID 906, 11-09 07:19:30 기동 → **7일 22시간 무재시작(3일 임계 2.6배)**. `.restart_pending.json` mtime 11-16 04:30이나 `requested_at`=**11-07 09:23** → 마커만 갱신·이행 9일째 없음. RecursionError 예방 재시작 권고
- 작업 변경 3,560 raw → 요약 245(AppleDouble 색인 88행·디스크 510, 변동 0): **my-media-agent 138** — `건축-이야기` **롱폼04 「성 바실리」 야간 완주(4일 연속)**: 8챕터 96컷 2,571자·장면 32 실패0·TTS 96개 321.99초, **01:00:32→01:15:24(build 355.4초)**, 마스터 **887MB(1080p·−16.2 LUFS/peak −0.8)** → 배포본 **66.9MB(720p·peak −0.2)**, `_nightly.json` done·큐 다음=노트르담; **자동차 EP01 자막 5차 반복**(타자식 0.11초/글자 → 2줄 → 54px·여백64 → 82컷 쉼표 0.30초 쉼, 94/96 검증, 358.7초); **골프 EP02** Blender 34컷→실사 스틸+팬(zoompan→crop **160배 단축**), **EP03 96컷 조립 완료**(실사36+MG 6종+인서트4, 이미지20/그래픽34/영상35); **k-shorts 46** — 11-16 2편 `j2ZbkSMNL30`(오전)·`avEqU1qkRMg`(1911 뉴욕 AI 복원·20:00·9컷 35.5초·−14.0 LUFS), 둘 다 private·재생목록·썸네일 ok, ⚠ **AI 사용 공개 미저장(6편째 — API 필드 부재로 구조적)**, trending **1,076**(+55); **arch-maker 16파일·커밋 20건** — 검토 엔진 6종(⑦배수 KDS 31 30 25 DFU→관경·⑧입면 채광 시행령 제17조·⑥구조 KDS 41 20 00 표4.2-1·평면정합 layoutCheck·창호 제안 3m 대안·⑨3D 프리셋) + **주차를 실에서 분리(`floor.parking`)** 점선4변+P·1.2m 내 벽 제거·옛형식 마이그레이션 + 판정기준 문서 6종; **auto-trading 2** — 11-16 3잡 정상·core 411060·cost_basis 5,000,032·bear_exit null; **post1** 06:00 index.html; **~/.hermes** `tools/ssd_video_sweep.py`(00:20)·`scripts/ssd_sweep_weekly.sh`(00:25)·`ssd_sweep_log.jsonl`(03:00) 신규
- git 커밋 5개 저장소: my-media-agent 16 · arch-maker 20 · post1 `c606a80` · skills `371c3dc` · memories `9dae7da`
- skills 14파일 개정: `golf-impact-blender`·`blender-physics-shot-rendering`(신규+refs)·`narration-pacing-and-captions`(+verify_pauses.py)·`longform-asset-reuse`·`photoreal-product-shots`·`ai-reference-video-swing`·`ai-vs-blender-impact`·`vertex-ai-media-generation`·`arch-maker-floor-plan`(+refs 3종)·`web-ui-verification`·`macos-media-disk-staging`
- 새 관찰: ①**captures 이관으로 색인 본문이 87MB로 축소** — 최대 기여 projects 69MB, 정책 변경 불필요 ②롱폼 야간 배치 **4일 연속 무인 완주**, build 353→355초 표준 유지 ③`script.json target_sec 480` vs 실제 **355.5초(74.1%)** 격차 3일째 = `format.max_seconds` 충돌과 동일 뿌리(포맷 필드 분리 미해결) ④arch-maker가 3D 뷰어→**인허가 검토 엔진**으로 확장(법령·KDS 표 번호 근거 문서화 정착)
- ⚠ 미커밋 적체 7일째: my-media-agent **520**(517→520) · auto-trading 14 · k-shorts 8(unborn main) · arch-maker 0 · car-year-lookup 0
- 개선 제안: ①게이트웨이 예방 재시작(7일 22시간 + 마커 11-07 이후 미이행) ②my-media-agent 520건 커밋 ③k-shorts AI 사용 공개 수동 배치/차단 단계 승격 ④롱폼 `target_sec`/`max_seconds` 규격 분리 ⑤`collect_cron_errors.py` 마커 판정을 헤더 3줄로 한정(자사 프롬프트 오탐 제거)
- daily 페이지: concepts/daily/2026-11-17.md 생성

## [2026-11-18] daily-sync | 인덱스 +123/+62, 레지스트리 52개 폴더(신규 city-timelapse 1), 크론 에러 0건, 작업 변경 5,697개(요약 213)
- 인덱스: 신규 123 / 갱신 62 (텍스트 없음 스킵 9), 총 **13,019개** (FTS 13,019, 원본 합계 1,404.5MB). 루트별 projects 10,178 / hermes 2,256 / documents 378 / wiki 207. 유형별 code 4,233·config 4,091·doc 2,882·image 717·web 705·pptx 104·other 85·data 77. **index.db 153.4MiB(≈161MB)**, 전일 152.2MiB 대비 **+1.2MiB**
- 레지스트리: **52개 폴더 (git 20 / 로컬 32) — 신규 `city-timelapse` 1개**(이틀 전 captures 이관으로 줄었던 파일 수는 유지: car-year-lookup 296)
- ✅ 크론 에러 24h **0건** — `executions.db` 실측 **477회 / 35 job** (completed 476·running 1·failed 0), 48h 비정상 0건, `cron_incidents` 3일 신규 0건. 상위: 영상허브 감시 178·CAD 변환 감시 162(10분 주기 정상)·park-watch 66·인기급상승 29. `output/28ea…11-17_05-35-24.md` 헤더 `# Cron Job: llm-wiki-daily-sync` = 자사 프롬프트 본문 오탐, 실패 아님. 11-13 KeyError 종료 후 **5일 연속 무에러**
- 게이트웨이 PID 906, 11-09 07:19:30 기동 → **8일 22시간 무재시작(3일 임계 2.97배)**. `.restart_pending.json` mtime **11-18 02:46**이나 `requested_at`=**11-07 09:23** → 마커만 갱신·이행 11일째 없음. RecursionError 예방 재시작 권고(승인 필요)
- 작업 변경 5,697 raw → 요약 213(node_modules npm 설치분 1,278 churn, AppleDouble 색인 88행 변동 0): **my-media-agent 109** — `건축-이야기` **롱폼05 「하기아 소피아」 야간 완주(5일 연속)**: 8챕터 96컷 2,434자·장면 32 실패0·TTS 96개 293.28초, **01:00:30→01:15:04(build 334.94초)**, 마스터 **835.8MB(1080p·−16.3 LUFS/peak −1.3)** → 배포본 **63.0MB(720p/peak −0.5)**, `_nightly.json` done(발행 11-19), 반전="1500년 무붕괴는 사실 아님 — 558·989년 두 번 붕괴"; **골프 롱폼 EP02 「힘 전달의 원리」 마감** 96컷 **311.3초**(20:49:05→20:52:20, master 371MB → small 45.5·720p 19.5·30mb 19.4MB, −16.6 LUFS/peak −1.0) + MG 9종(ladder·chain4·gain·seqorder·timingcost·decel·xfgauge·grf·msline), 커밋 5건; **문서 5종**(`골프_원리_제작_표준폼`·`편번호_대조`·`롱폼2편_기획_v2`·`EP02_기획_검토_v2`·`EP04_근거_데이터`); **`city-timelapse` 신규(비git, 00:02~00:17)** — OSM Overpass→three.js→mp4, 대상 서울시청 700m·인천 서구 당하동, `out/frames` **240** · `dangha_8s.mp4` 1.05MB · chk 스틸 5종, **스킬 `content-pipeline/city-timelapse-3d` 신규**(00:18); **arch-maker 12파일·커밋 15건** — **건축물대장 PNU 자동 조회**(BldRgstHubService)·**단독주택 템플릿**(1F 거실·방1·욕실1 / 2F 방2·거실·욕실1)·**주차 1대 대지 짧은 변 평행(5.0×2.5)+건폐 한도까지**·건폐/용적 한도 채우기 캘리브레이션·조회 성능(캘리브레이션 2회·층수 탐색 제거)·3D 치수 고정·기둥 레이어 숨김 시작·기본도면 원당동 1000-15·CAD 감시 ngrok 자동 재기동; **k-shorts 25** — 11-17 2편 `TJ4dlJVgBrY`(Aurora 트럭 12:00)·`0a4Tjmc8G5I`(CNH 무인 트랙터·배율 119.1x·9컷 52.5초·20:00), 둘 다 private·재생목록·썸네일 ok, ⚠ AI 사용 공개 미저장 지속, trending **1,131**(+55); **auto-trading 2** — 11-17 3잡 정상·bear_exit null·core 411060·cost_basis 5,000,032·평가액 4,694,657~4,698,557원; **post1** 06:00 `index.html`; **~/.hermes** `scripts/ssd_monthly_cleanup.sh`(07:57)·`tools/kshorts_archive.py`(08:08)·`scripts/kshorts_archive.sh`(08:10) 신규
- git 커밋 5개 저장소: arch-maker 15 · my-media-agent 5 · post1 `bc45f94` · skills `a93a755` · memories `3f8fe66` · city-timelapse 비git
- skills 15파일: `llm-wiki`·`pipeline-disk-runway`·`media-asset-retention`·`youtube-publish-operations` 등 갱신, `city-timelapse-3d` 신규
- 새 관찰: ①롱폼 야간 5일 연속 무인 완주, build 334.9초(96컷 고정 → 길이는 TTS 총량이 결정) ②`target_sec 480` vs 실제 335초(69.8%)·골프 311.3초(64.8%) — **4일째 동일 격차, 포맷 필드(`max_seconds`) 분리 미해결** ③city-timelapse가 "AI 생성 대신 코드가 실제 지도 데이터로 세운다" 축 신설(footprint·height·year 3값) ④arch-maker가 검토 엔진→**실제 필지 자동 설계**(대장 조회+단독주택 템플릿+주차)로 확장 ⑤디스크 런웨이 자동화 3종 추가
- ⚠ 미커밋 적체 8일째: my-media-agent **487**(520→487) · auto-trading 14 · k-shorts 8(unborn main) · arch-maker 1 · city-timelapse 비git(240프레임·mp4 롤백 지점 없음)
- 개선 제안: ①게이트웨이 예방 재시작(8일 22시간 + 마커 11-07 이후 미이행) ②my-media-agent 487건 커밋 ③city-timelapse git init ④롱폼 `target_sec`/`max_seconds` 규격 분리 ⑤`collect_cron_errors.py` 헤더 3줄 판정
- daily 페이지: concepts/daily/2026-11-18.md 생성

## [2026-11-19] daily-sync | 인덱스 +146/+90, 레지스트리 55개 폴더(신규 3), 크론 에러 0건, 작업 변경 5,480개(요약 256)
- 인덱스: 신규 146 / 갱신 90 (텍스트 없음 스킵 7), 총 **13,141개** (FTS 13,141, 원본 합계 1,407.4MB). 루트별 projects 10,292 / hermes 2,261 / documents 380 / wiki 208. 유형별 code 4,299·config 4,116·doc 2,896·image 717·web 707·pptx 104·other 100·data 77. **index.db 155.0MiB(≈162.5MB)**, 전일 153.4MiB 대비 **+1.6MiB**. 총계 +122 = 신규 146 − prune 24
- 레지스트리: **55개 폴더 (git 20 / 로컬 35)** — 행 67→70, **신규 3개: `ansishorts`(179파일) · `k-shorts-automator_tmp`(14) · `story-workshop`(60)**. 제거 0
- ✅ 크론 에러 24h **0건** · 96h **0건** — `executions.db` 실측 **925회 / 41 job** (completed 924·running 1·failed 0). 11-13 `성과 지표 수집` KeyError 종료 후 **6일 연속 무에러**. 자사 실행 파일 `output/28ea…11-18_05-32-57.md` 헤더 FAILED 아님(프롬프트 본문 `FAILED` 문자열은 오탐)
- 게이트웨이 PID 906, 11-09 07:19:30 기동 → **9일 22시간 무재시작(3일 임계 3.3배)**. `.restart_pending.json` `requested_at`=**2026-11-07 09:23:56**(`date -r 1794011036` 확인) → 이행 **12일째 없음**. RecursionError 예방 재시작 권고(승인 필요)
- 작업 변경 5,480 raw → 요약 256(AppleDouble 디스크 0, 색인 88행 변동 0): **my-media-agent 104** — **골프 원리 EP02 쇼츠 8편 최종 렌더**(`shorts/S1~S8_*.mp4` 17:56~17:57, 각 1.0~1.9MB, `shorts_v2/` 14:30 초안 → 최종 승격, `_endcard_v2.png`, `shorts.json`·`hooks_v2.json` 훅 재작성) + **롱폼 EP02 19:00 공개 `57hklSwuuDs`**, EP01 **S6 `BtL0tFE_jBg`(11:00)·S7 `Uq61YXpNxpE`(20:00)**, EP02 쇼츠 8편은 11-19 11:00부터; **건축이야기 EP10 「피사의 사탑」 `1ssgD_lP_KQ` 11:55 예약**(02:55Z·재생목록 PLE1EAsbjd4F8·verify ok·34.6MB·썸네일 자동선택); **AI 해외화제 2편** — 오전 핀란드 피자 자판기 `9WQGGK_w2FY`(12:00·47.17초·−14.2 LUFS·39.8MB·"굽는다"→"데운다" 정정), 오후 대만 미크론 팹 `mmN7RI226uY`(21:00·51.97초·−14.0 LUFS·36.9MB), 함정 2건(contact sheet 라벨 오독 → 번호형 시트 / 62~73s 원본 타이틀카드 → 61~72s 재조립·TTS 비용 0); **영상 지침 9계층 단일화**(`config/media_spec.json`→`docs/규격표.md` 자동생성·`지침_정본_지도.md`·`영상제작_표준과정.md` 11.5KB·`발행_표준`·`비용_기준`·`Vertex_설정`·`자격증명_지도`) + **자격증명 대장 `~/.hermes/credentials/inventory.yaml`·`credentials check`·주간 크론**; **arch-maker 23·커밋 `0e89632`** — **PDF 임포트 배치를 "빗금 최소화 최적화"로 재정의**: `tools/plan_normalize.py` `place_min_overlap()`(0.25m 격자→0.05m 미세·최소이격 최대화), **외곽=방 합집합 볼록껍질**(방이 외곽 못 벗어남 → 빗금 0), 방 이동 시 `poly`·`cells` 동기(옛 폴리곤 되돌림 버그), `pdf_plan2.py` 427줄, 원당동 1000-15 「4층평면 대안.pdf」 검증(20.02×18.64m·이격 0.5m), BJ 기준="빨간 빗금 최소화"; **story-workshop 19(비git) 신규** — **유튜브 조회수 예측 `yt-system`**(`collect.py` 03:00 크론 `7a718d7e66eb`·`predict.py` v0·`measure.py`·`report_weekly.py` 월 09:00·`server.py` :8801 P10/P50/P90·30분 헬스가드 `7fd1e93da8bc`), 채널 20 등록/17 활성, 스냅샷 366, 관측 로그 **742줄**, **채점 11-20부터**; **k-shorts-automaker 31** — AI 2편 발행·`used_videos.json`·trending **1,175(+44)**, **`docs/실험_쇼츠길이_20261114.md` 결론: "24초 정본" 미채택(22~25초 업로드 부재) → 실측 n=69로 20~35초 밴드(유지율 64%) 확정**, 다음 실험 24 vs 34초; **ansishorts 2(비git·신규)** — DOS/PC통신 텍스트모드 카드(`ansi.py` CGA 16색·CRT, `card.py` 한글 16×16=2칸/영문 8×16) → 9:16 mp4 `demo/demo2.mp4`·`beeps.wav`; **ablelaw-promo 3(비git)** — `scripts/channel_pull.py` 신규(채널 영상·통계, `.env` 키 비출력) → `out/our_channel.json`(이야기 공작소 `UCex0KfMmOjiiTr2KHSnmJIA`); **auto-trading 2** — 15:45 스냅샷(`live_track_live.csv`·`live_state_live.json`); **~/.hermes** `ssd_sweep_log.jsonl` 03:00·`scripts/{yt_collect,yt_pred_guard,yt_report,credentials_check,cad_ensure}.sh` 신규·`web-craft/video-tools.html` 18:26
- git 커밋 4개 저장소: post1 `eff7d22` · arch-maker `0e89632` · skills `877618b` · memories `07236a9` / my-media-agent 커밋 0
- skills 30여 파일: `content-pipeline/*` 11(longform-visual-mix·production-guideline-consolidation(+`spec_conflict_scan.py`)·video-packaging·k-shorts-automaker·shortform-video-finishing(+refs 2)·retro-textmode-graphics·vertex-ai-media-generation 등) · `devops/*` 7 · `arch-maker-floor-plan` 5 · `content/*` 4 · `monitoring-pipelines/content-performance-tracking` 2
- 새 관찰: ①**한 문장이 목적함수가 됐다** — BJ "빨간 빗금 최소화"가 `place_min_overlap()` 제약식이 되고, 외곽을 "방 합집합 볼록껍질"로 재정의하니 방-외곽 불일치 문제 자체가 소멸 ②**쇼츠 길이는 숫자가 아니라 밴드**(20~35초 64% vs 35~45초 55% vs 90초+ 36%, 60~90초 84%는 시리즈 고정 시청자 효과라 일반 쇼츠에 불가) ③**병목이 발행→미커밋으로 이동**(하루 5편+롱폼 1편 전량 예약·되읽기 통과) ④측정 먼저, 예측은 채점 가능 시점(11-20)까지 동결
- ⚠ 미커밋 적체 9일째: my-media-agent **518**(487→518) · arch-maker 16(PDF 디버그 스크립트) · auto-trading 14 · k-shorts-automaker 8 / **비git 신규 2**: story-workshop(yt-system)·ansishorts(롤백 지점 없음)
- 개선 제안: ①게이트웨이 예방 재시작(9일 22시간 + 마커 11-07 이후 미이행) ②my-media-agent 518건 커밋 ③story-workshop·ansishorts git init ④`collect_work.py`가 my-media-agent `_work/S*/subs` PNG를 요약 상한에 밀어내는 문제(104중 20 이미지) ⑤arch-maker PDF 디버그 스크립트(`pdf_probe*`·`pdf_rooms_proto*`) 정리 후 커밋
- daily 페이지: concepts/daily/2026-11-19.md 생성

## [2026-11-20] daily-sync | 인덱스 +220/+74, 레지스트리 57개 폴더(신규 2: golf-ball-explorer·golf-swing-repo), 크론 에러 0건, 작업 변경 7,382개(요약 322)
- 인덱스: 신규 220 / 갱신 74 (텍스트 없음 스킵 8), 총 **13,358개** (FTS 13,358, 원본 합계 1,412.3MB). 루트별 projects 10,474 / hermes 2,293 / wiki 209 / documents 382. 유형별 code 4,404·config 4,155·doc 2,944·web 724·image 717·pptx 104·other 108·data 77. **index.db 159.6MiB(≈167.3MB)**, 전일 155.0MiB 대비 **+4.6MiB**
- 레지스트리: **57개 폴더 (git 23 / 로컬 34)** — 행 70→72. **신규 2: `golf-ball-explorer` · `golf-swing-repo`**(둘 다 11-19 생성·git 등록), `web-craft`는 로컬→git 표로 이동. 제거 0
- ✅ 크론 에러 24h **0건** — `executions.db` 실측 **599회** (completed 598·running 1·failed 0). 11-13 `성과 지표 수집` KeyError 종료 후 **7일 연속 무에러**. `cron_incidents` 신규 0건. 자사 마커 `output/28ea…11-19_05-34-47.md` 헤더 3줄 정상(프롬프트 본문 `FAILED` = 오탐)
- 게이트웨이 PID 906, 11-09 07:19:30 기동 → **11일 22시간 무재시작(3일 임계 3.97배)**. `.restart_pending.json` mtime 11-19 08:21이나 `requested_at`=**11-07 09:23:56** → 이행 **13일째 없음**. RecursionError 예방 재시작 승인 필요
- 작업 변경 7,382 raw → 요약 322 (AppleDouble 색인 88행·디스크 510건, 변동 0): **my-media-agent 71** — **골프 시리즈 축 이동**: `github.com/justfly32/golf-swing`(AERO·LAB) 엔진 채택(22:44) → **EP03 「공을 고르는 기준」 폐기·「스윙의 궤도」로 교체, EP04 「클럽이 공을 미는 방식」, 구 EP04 샤프트 스크립트는 EP06 이동**(`docs/plan_swing-series.md`·`plan_ep04-06.md`) + **EP01 8/8 완결 `UaGXB8Ojh_s`**, **EP02 쇼츠 4편 예약 `YJDyYpOySso`(11-20)·`ZHVHMsLrwZo`(11-21)·`Q5eMGRDAOpk`(11-22)·`W2MZWRg2rmI`(11-23) 전부 11:00 하루 1편**, **훅 A/B 정정(제목 동결·훅만 단일변수, H1 질문/H2 수치/H3 실패, 군당 8편)**, **AI 해외화제 2편 `KNvWt1bqzGU`(항만 크레인 12:00·38.5s)·`v5gwCiYzpQ4`(MTU 48톤 엔진 21:00·45.46s·31.1MB)**, AERO·LAB 실사화 6라운드(PBR·IBL·3D 잔디·CNC 그루브·임팩트 변형·자동 초고속 슬로모), 23:30 통계 정상(구독 20); **golf-ball-explorer 73·커밋 20** — 로봇 스윙 v1→v12(빛반사 지오메트리→Blender 리그→**X-Factor 40.7° 검증 25.2→39.0°**→메타볼 v6→MPFB v10→MediaPipe IK→**2D 평면 투영 v12**), 한계 문서 4종; **golf-swing-repo 27·커밋 3** — **동적 샤프트 물리 엔진·헤드리스 프레임 캡처·서브밀리초 스텝핑(극초 슬로모)**; **k-shorts 43** — AI32 `KNvWt1bqzGU`(12:00)·AI33 `v5gwCiYzpQ4`(21:00) 발행(재생목록 40·41), **`tmp_*_1119.py` 등 일회성 디버그 26개 양산**, trending **1,217**(11-20 04:51, 신규 1·제작済 48), ⚠ main unborn 지속; **story-workshop 43·커밋 6** — 채널 31일 실측(구독 20·총 46,872뷰·쇼츠 중앙 477·롱폼 41·구독전환 0.043%)으로 **가설 2건 기각**(ㅋㅋ·숫자) → "시리즈 선택이 10배", 생산규칙 **1일 1편·11:00·30~45초**, **분석 크론 11→4**, `ops.py`+`/ops` 콕핏, 03:00 수집·채점 11-20 개시; **web-craft 1** — `a49e352` 영상허브 탭 9→5·카드 중첩 수정(video-tools.html 1건 미커밋); **auto-trading 2** — 15:45 스냅샷(총자산 4,675,967원·bear 1일·노출 0%) + **장후 코어 1주 거부 `15887`(수능일 순연으로 시간외 창구 16:40~17:00, 고정 15:45 슬롯에 캘린더 예외 없음)**; post1 `c248616`
- git 커밋 7개 저장소: golf-ball-explorer 20 · story-workshop 6 · golf-swing-repo 3 · web-craft 1 · post1 `c248616` · skills `b6ab827` · my-media-agent **0**
- skills 30여 파일(`b6ab827`): `3d-explainer-video`(SKILL+refs 1+`render_frames.py`)·`content-pipeline/threejs-scene-video`(426줄+refs 5+`serve_cap.py`)·`threejs-explainer-video`·`threejs-explainer-pages`·`video-pose-analysis`·`blender-action-staging`·`exact-fact-in-generated-image`·`ai-shorts-preproduction`·`stock-footage-sourcing`·`devops/youtube-publish-operations`·`monitoring-pipelines/content-performance-tracking`(refs 5) 등
- 새 관찰: ①**"같은 스윙에서 변수 하나만"이 시뮬레이터 채택의 실제 이유** — AI 영상·Blender 절차 생성으로는 불가능하다는 판단이 EP03 기획 교체를 강제 ②**측정이 기획을 이긴다** — 채널 실측 하나로 가설 2건 기각·자기잠식(3편 109 vs 1편 1,098)이 발행량 축소 근거 ③기각·한계 기록이 자산(golf-ball v12까지 가서야 2D 투영 리타게팅 한계 확정) ④**병목 이동: 발행 → 미커밋** ⑤디스크 여유(38Gi avail·24% 사용)
- ⚠ 미커밋 적체 10일째: my-media-agent **520**(487→518→520) · k-shorts 19(unborn main) · arch-maker 16 · golf-ball 4 · golf-swing 1 · web-craft 1 / 비git: story-workshop · ansishorts · ablelaw-promo
- 개선 제안: ①게이트웨이 예방 재시작(11일 22시간 + 마커 11-07 이후 미이행) ②my-media-agent 520건 커밋 ③story-workshop·ansishorts git init ④k-shorts `tmp_*` 스크립트 정리 후 커밋(디버그 26개) ⑤auto-trading 시간외 창구 캘린더 예외(순연일 대응)
- daily 페이지: concepts/daily/2026-11-20.md 생성

## [2026-11-21] daily-sync | 인덱스 +145/+64, 레지스트리 57개 폴더(신규 0), 크론 에러 0건, 작업 변경 3,283개(요약 229)
- 인덱스: 신규 145 / 갱신 64 (텍스트 없음 스킵 7), 총 **13,502개** (FTS 13,502, 원본 합계 1,414.1MB). 루트별 projects 10,608 / hermes 2,300 / documents 384 / wiki 210. 유형별 code 4,450·config 4,219·doc 2,958·web 726·image 717·other 126·pptx 104·data 77. **index.db 161.2MiB(≈169.0MB)**, 전일 159.6MiB 대비 **+1.6MiB** (외장 이관 후 150MB대 유지, 비대 징후 없음)
- 레지스트리: **57개 폴더 (git 23 / 로컬 34) — 신규 0**. 변동은 날짜·파일수뿐: post1 최근커밋 11-19→11-20, k-shorts 4,045→**4,388**, lotto-predictor 30→33, story-workshop 210→211
- ✅ 크론 에러 24h **0건** — `executions.db` completed **1,000** · running 1 · **failed 0**. 11-13 `성과 지표 수집` KeyError 종료 후 **8일 연속 무에러**. 자사 마커 `output/28ea…11-20_05-33-20.md` 헤더 3줄 정상(본문 `FAILED` = 오탐)
- 게이트웨이 PID 906, 11-09 07:19:30 기동 → **11일 22시간 무재시작(3일 임계 3.97배)**. `.restart_pending.json` `requested_at`=**11-07 09:23:56** → 이행 **14일째 없음**. RecursionError 예방 재시작 승인 필요
- 작업 변경 3,283 raw → 요약 229 (AppleDouble 유입 0, 디스크 `._*` 510건 변동 0): **my-media-agent 113** — **골프-과학 EP03 「스윙의 궤도」 하루 완주**: 34컷 스틸(10:52~11:04, `shots/sc01~sc34`) → `values.json`(21:29)·`script.json`(22:41)·`cuts/ep03.json`(22:41) → 참조 클립 13개(`_lab/k_*.mp4`, 22:29)·인사이트 카드 19장(`_lab/ins_*.png`, 23:29) → FilmCraft `project/long.fcproj`+`edit/ep.srt`+`edit/bgm.wav`(23:29) → `build_report.json`·`final/swing-path_archive.json`(23:32), `_lab/measure_2026-11-20/21.json` 측정 원장, EP01·EP02 `final/*_archive.json` 일괄 갱신(17:55), 건축 EP14~16 archive(17:55~56), 심해 애니판30 `_검증/analytics.json`(23:30); **k-shorts 51** — `data/audio` 6·`data/scripts` 6·`candidates` 3·`archive` 2, `tools/tmp_covab_1120am.py`·`tmp_cropsheet_1120pm.py` 일회성 2개 추가(파일수 +343); **golf-swing-repo 26·커밋 4** — `faults()/measure()` 단일변수 텔레메트리·스윙 아카이빙+영상 동기화·fault 8키 병합, EP03 측정 백엔드로 편입; **story-workshop 6**(`yt-system/data`, 비git 210→211); **lotto-predictor 3**(`predictions/20261120.json` 1,250회차 5세트); **auto-trading 2** — 15:45 총자산 **4,657,267원**(전일 4,675,967 → −18,700 / −0.40%), 현금 4,232,267·주식 425,000, bear; **post1 1**(`index.html`)
- git 커밋 4개 저장소: golf-swing-repo 4(`e60c8cf`·`7b3d881`·`cc6efdd`·`aad718e`) · post1 `d784caa` · skills `331751c` · memories `0216c5c` / **my-media-agent 0**
- skills 15파일(`331751c`): `devops/media-asset-retention`·`devops/cron-job-maintenance`·`content-pipeline/exact-fact-in-generated-image`·`content-pipeline/golf-longform-approved-assets`(+`references/asset-library.md`)·`threejs-scene-video`·`video-packaging`·`k-shorts-automaker`·`effectcraft-motion-titles`·`shortform-video-finishing`·`engine-frame-capture`·`series-episode-scripting`(+`references/simulator-shot-telemetry.md`)
- 새 관찰: ①**EP03은 하루 완주 리듬이 굳었다** — 스틸(10시대)→대본·컷시트(21~22시)→조립(23:29)→리포트(23:32), EP01·EP02도 같은 시각대(17:55) archive 갱신 = 시리즈 공통 파이프라인 안정 ②**`golf-swing-repo`가 측정 백엔드로 자리잡음** — `_lab/measure_*.json` 원장이 엔진 `faults()/measure()` 출력과 짝을 이룸 ③**인덱스 13,502(+144) 안정 성장**, index.db +1.6MiB
- ⚠ 미커밋 적체 11일째: my-media-agent **524**(487→518→520→524) · k-shorts 19(unborn main) · golf-swing 1 / 비git: story-workshop · ansishorts · ablelaw-promo
- 개선 제안: ①게이트웨이 예방 재시작(11일 22시간 + 마커 11-07 이후 14일 미이행) ②my-media-agent 524건 커밋 ③story-workshop·ansishorts git init ④k-shorts `tmp_*` 스크립트 정리 후 커밋(오늘도 2개 추가)
- daily 페이지: concepts/daily/2026-11-21.md 생성

## [2026-11-22] daily-sync | 인덱스 +115/+83, 레지스트리 57개 폴더, 크론 에러 0건, 작업 변경 8,652개(요약 218)
- 인덱스: 신규 115 / 갱신 83 (텍스트 없음 스킵 9), 총 **13,615개** (FTS 13,615, 원본 합계 1,412.5MB, **index.db 162.3MiB ≈170.2MB**, 전일 161.2MiB — +1.1MiB). 루트별 projects 10,710 / hermes 2,309 / documents 385 / wiki 211. 유형별 code 4,498 · config 4,243 · doc 2,980 · web 727 · image 717
- 레지스트리: **57개 폴더 (git 23 / 로컬 34)** — 신규·제거 0
- 크론 에러 24h **0건** · 96h **0건**. `executions.db` completed 1,000 / running 1 / failed 0 — 11-13 KeyError 이후 **9일 연속 무에러**(단 completed 수치 전일과 동일 → 집계 갱신 정지 의심). 자기 job 헤더(2026-11-21_05-33-27) 정상
- 게이트웨이 PID 906, 11-09 07:19:30 기동 → **12일 22시간 무재시작**. `.restart_pending.json` mtime 11-22 04:20이나 `requested_at`=11-07 09:23:56 = **이행 15일째 없음**
- 작업 변경 8,652 raw → 요약 218 (AppleDouble 0): **my-media-agent 96 — 🎬 골프-과학 EP04 「샤프트의 진실」 대본 96컷 확정(17:10)·측정 원장 3단, EP03 「스윙의 궤도」 마감(build 329.1초·96컷·1080p·−16.4 LUFS) + 마스터 외장 이관 542MB + 배포본 61.8MB/28MB + 쇼츠 8편 S1~S8 예약(11-25~29), 롱폼 `F3oTOhJLoR0` 11-24 19:00, 나레이션 라우팅 3커밋(Orus 기본→aoede/orus→내용 기반 남·여)**; **golf-swing-repo 25(커밋 16) — D-Plane 스핀축→공력(바람·기온·고도·습도)→기어효과+기하 임팩트→contact 프로브→임팩트 순간 접촉 보정**; **k-shorts 59 — AI 2편 `HLvYWh5hwaI`(12:00)·`f59qWm7EpmU`(21:00), `tmp_*` 38개 추가(누적 236/289 = 81%)**; story-workshop 4(비git); **auto-trading 주간 결산 −0.92% vs KOSPI −7.95%(+7.4%p 방어)·bear 29거래일·금 헤지 훼손·장후 코어 체결률 1/5**; post1 `cd02dec`
- ⚠ 미커밋: my-media-agent **2**(524→2 급감, EP04 커밋으로 11일 적체 해소) · k-shorts 19 · arch-maker 16 · golf-swing 1 / 비git: story-workshop · ansishorts · ablelaw-promo
- 개선 제안: ①게이트웨이 예방 재시작 1회(12일 22시간 + 마커 15일 미이행) ②`restart_pending` 요청 무시 시 재요청 시각을 올리지 않게 구조 점검 ③k-shorts `tmp_*` 236개를 `tools/_tmp/`로 이동(삭제는 Bear J 직접) ④EP04 스틸 96장 생성이 다음 작업 단위
- daily 페이지: concepts/daily/2026-11-22.md 생성

## [2026-11-23] daily-sync | 인덱스 +132/+62, 레지스트리 58개 폴더(+1 recon-chronicle), 크론 에러 0건(집계기)·실패 1건 발견(executions.db), 작업 변경 765개(요약 202)
- 인덱스: 신규 132 / 갱신 62 (텍스트 없음 333), 총 **13,748개** (FTS 13,748, 원본 합계 1,416.0MB, **index.db 163.7MiB ≈171.6MB**, 전일 162.3MiB — +1.4MiB). 루트별 projects 10,818 / hermes 2,333 / documents 385 / wiki 212
- 레지스트리: **58개 폴더 (git 23 / 로컬 35)** — 신규 `recon-chronicle`(580K·10파일) · k-shorts 파일 5,047→5,494 · story-workshop 212→213
- 크론: 집계기 24h·96h **0건**이나 `executions.db` 교차확인서 **failed 1건** = `영상허브 갱신(07:40)` 79717d2c6a04 · 11-22 07:40 `script failed`(YouTube Analytics 토큰 갱신 HTTP 400 → `tools/yt_analytics_setup.py` 재동의 필요, retention·daily_views만 결손·조회수 통계 정상). **미탐 원인 = `collect_cron_errors.py:84`가 `Status: script failed`(소문자) 미매칭** → 1줄 수정 제안. `.restart_pending.json` `requested_at`=11-07 09:23:56(15일) 그대로, 실제로는 게이트웨이 11-22 10:35 SIGTERM→10:51:48 재기동(가동 18h40m)
- 작업 변경 765 raw → 요약 202, AppleDouble 0: **k-shorts 76 — AI 11-22 2편 `0Y-no7b85Xk`(제당 설탕 12:00)·`ea2OE7lCIuE`(제재소 판재 21:00) private+publishAt 실측·재생목록 46→47, 컷표 2종·trending 1,367(신규 6)·배경 6종**; **my-media-agent 31 — 골프 EP03 썸네일(롱폼+쇼츠 S1~S8)·`golf_ep03_thumb.py`/`golf_short_thumbs.py` 신규·23:30 통계 109편(유지율 96편 중앙 63.6%)**; **arch-maker 29(커밋 8) — 개산↔내역서 단일 출처(대조행 0.1%)·마감 4종·외벽 면적 버그 2건·시스템에어컨 18대·자동저장 초/ms 버그, 트리 clean**; **recon-chronicle 신규(비git) 「재건천하」 7화+PDF**; auto-trading 주간(KOSPI 4,869.96 −7.95%·5,000선 붕괴·bear 29일·노출 0.0); post1 `c0ff0db`; skills `66330f4`; memories `7651fce`
- ⚠ 미커밋: k-shorts **38** · auto-trading 14 · my-media-agent 8 · golf-swing 2 / 비git: story-workshop · recon-chronicle
- daily 페이지: concepts/daily/2026-11-23.md 생성

## [2026-11-24] daily-sync | 인덱스 +194/+55, 레지스트리 58개 폴더(신규 0), 크론 에러 집계기 0건·executions.db 실패 1건(2일 연속), 작업 변경 1,638개(요약 277)
- 인덱스: 신규 **194** / 갱신 **55** (텍스트 없음 333), 총 **13,687개** (FTS 13,687, 원본 합계 1,413.1MB, **index.db 159.5MiB ≈167.2MB**, 전일 163.7MiB — **−4.2MiB**). 루트별 projects 11,003 / hermes 2,338 / documents **133** / wiki 213
- 색인 감소(−61) 정체: 신규 194 + 갱신 55 − **prune 255**. prune 255행 = `~/documents`의 일일 리포트 HTML(주식·통신·기술 브리핑) **255개를 휴지통으로 이관**(`~/.Trash` 실측 255개·11-23 23:34, 사용자 직접 정리) → documents 385→133. 디스크 잔존 색인행 누락 0건(교차확인)
- 레지스트리: **58개 폴더 (git 23 / 로컬 35)** — 신규 0 · `recon-chronicle` 파일수 **10→1,107** · k-shorts 5,494→5,939 · story-workshop 213→227 · post1 날짜 갱신
- 크론: 집계기 24h **0건** 이나 `executions.db` 교차확인 **failed 1건** = `영상허브 갱신(07:40)` `79717d2c6a04` · 11-23 07:40 `Script exited with code 1` — `analytics 토큰 갱신 실패 HTTP 400` → retention 96편·daily_views 결손(published 135·data.json 109·유지율 중앙 63.6%는 정상). **11-22 동일 유형 → 2일 연속, 조치 필요(사람 1회 `python tools/yt_analytics_setup.py` 재동의)**. 실행 통계 completed 721 / failed 1 / running 1. 미탐 원인(`collect_cron_errors.py:84` — `Status: script failed` 소문자 미매칭) 미적용 유지
- 게이트웨이: 11-23 23:29 재기동(pid 1094, 가동 18h→6h). `.restart_pending.json`은 잔존(내용 requested_at=11-07, mtime 23:29) — 이행 후에도 마커 미정리
- 작업 변경 1,638 raw → 요약 277 (AppleDouble 0): **recon-chronicle 133 — 「재건천하」 7화→14화(29,301자)+`characters.md`·`jaegun_full.pdf`(244KB)/preview 재빌드(13:08) + 튜브노벨 파일럿 `tube_s1`(FilmCraft `tube_s1_pilot.fcproj`·`tube_s1_pilot.mp4` 18.2초 1.7MB·컷 6·나레이션 wav·배경 5종·썸네일 ep01~04)**; **k-shorts 94 — AI 11-23 2편 `51NtwPRzuEs`(터빈블레이드 12:00)·`YiXZl6KStfw`(강관 21:00, voestalpine 9분34초 304.6x) private+publishAt 실측·재생목록 48→49·컷표 2종·trending 1,413(신규 6)·tmp_* 20여 종**; **my-media-agent 15 — 23:30 통계 109편 26,251뷰 👍62·유지율 96편 중앙 63.6%(40%미만 24편)·구독 23, `tts_vertex.py` +195줄(보이스 라우팅)·publish/youtube.py·policy.py 소폭(미커밋 10)**; **story-workshop 6 — 예측 주간 리포트(관측 2,209건·채점 3건·밴드 67%·로그오차 0.27)**; **auto-trading 11-23 장후 — bear·노출 0.0·자기자본 4,667,767(현금 4,211,017+411060 21주 456,750)·기준 5,000,032 대비 −6.6%**; arch-maker `cad_service_keeper.sh`; post1 `468ee14`; skills `28f3779`(tube-novel-production 신규 +158·tube-novel-longform +59·bgm-bed-mix 신규·filmcraft-project-asset-swap +22·cron-job-maintenance +24); memories `ccefab7`
- ⚠ 미커밋: k-shorts **38** · auto-trading 14 · my-media-agent 10 · golf-swing 3 · arch-maker 1 / 비git: story-workshop · recon-chronicle
- 개선 제안: ①`yt_analytics_setup.py` 재동의(사람 1회 — 유지율·일별조회 복구) ②`collect_cron_errors.py:84`에 `script failed` 매칭 1줄 추가 ③`restart_pending` 이행 후 마커 정리 구조 ④my-media-agent TTS 변경분 커밋(EP04 스틸 생성 전)
- daily 페이지: concepts/daily/2026-11-24.md 생성

## [2026-11-25] daily-sync | 인덱스 +147/+43, 레지스트리 59개 폴더(+1 ani-maker), 크론 에러 집계기 0건·executions.db 실패 1건(3일 연속), 작업 변경 4,826개(요약 219)

- 색인: 총 **13,687 → 13,822 (+135)** — 신규 147 · 갱신 43 · 스킵 1. `index.db` **161.3MiB ≈169.1MB**(전일 159.5MiB, +1.8MiB), 원본 합계 1,414.4MB(전일 1,413.1, +1.3MB). 대용량 반입·이관·prune 급변 없음 → 특이사항 없음
- 레지스트리: **59개 폴더 (git 24 / 로컬 35) — 신규 1: `ani-maker`**(PixelAnimator Studio). 파일수 급증 k-shorts 5,939→**7,108**(`tmp_*` 누적) · recon-chronicle 1,107→**4,586**(tube_s1 렌더/컷) · story-workshop 227→228
- 크론: 집계기 24h **0건** 이나 `executions.db` 교차확인 **failed 1건** = `영상허브 갱신(07:40)` `79717d2c6a04` · 11-24 07:40 `Script exited with code 1` — `analytics 토큰 갱신 실패 HTTP 400` → retention·daily_views 결손(published 137·data.json 109 정상). **11-22·11-23·11-24 3일 연속 동일 유형 → 조치 필요(사람 1회 `python tools/yt_analytics_setup.py` 재동의, 자동화 불가)**. 실행 통계(30h) completed **999** / failed 1 / running 1. 미탐 원인 동일(`collect_cron_errors.py:84` — `Status: script failed` 소문자 미매칭, 1줄 패치 승인 대기)
- 게이트웨이: 11-23 23:29 기동(pid 1094) → **가동 ~30h**. 재귀 한도 계열 에러 없음
- 작업 변경 4,826 raw → 요약 219 (AppleDouble 0): **recon-chronicle 51 — 「재건천하」 튜브노블 ep05~ep13 제작 스크립트 전량(cuts/vbuild/vrender) + 전편 Gemini TTS 재더빙(`recast_ep01~13`) + `STANDARDS.md`(TTS 보이스표·화면·말풍선 규칙 단일출처 v1) + `upload_queue.json` ep02~13 12편 pending(최종렌더 ep02·ep06만, 업로드 0건)**; **ani-maker 44(신규) — Vite+React+TS `PixelAnimator Studio`(30fps 광학흐름 워핑·Cubic Bezier 이징), 엔진 `opticalFlow`/`pixelLocomotion`/`motionChoreography`/`sheetProcessor`/`zipBuilder` + `puppetRig`+`PuppetRigStage`(00:19)**; **k-shorts 80 — 11-24 오전편 `yk1HI37gIgk`「심해 생물 머리가 투명한 물고기 발견」 12:00 예약(12.8MB·MBARI 9분54초·18.2x) / 오후편 키티맷 알루미늄 제련소(`YtOkVSKzshc`) TTS·`remix_*.fcproj`(16:44)까지·렌더 미완, trending 1,468(신규 4)**; **my-media-agent 11 — 23:30 통계 정상, 07:40 analytics 토큰 400으로 유지율·일별조회 결손(109편 26,254뷰 👍62·유지율 96편 중앙 63.6%)**; **story-workshop 4 — `snapshots/2026-11-25.json` 357건·early 05:05**; **auto-trading 11-24 장중·장후 — bear·노출 0.0·자기자본 4,669,447→4,667,977(현금 4,211,017+411060 21주 456,960)·기준 대비 −6.6%**; post1 `9402e7d`; skills `0b520c6`(tube-novel-longform·tube-novel-consistency·k-shorts-automaker·vertex-ai-media-generation `references/gemini-tts-postprocessing.md` 신규·filmcraft-caption-sticker-ops·stock-analysis-pipeline+세션노트·youtube-publish-operations, **신규 스킬 `vite-react-debug`·`web-ui-verification`**); memories `1216991`
- ⚠ 미커밋: k-shorts **38**(`.git`은 존재하나 `main` 커밋 0 — 저장소만 초기화·롤백 지점 없음) · my-media-agent 10 · ani-maker 6 / recon-chronicle·story-workshop 0
- 개선 제안: ①`yt_analytics_setup.py` 재동의(3일 연속 — 유지율·일별조회 복구) ②`collect_cron_errors.py:84`에 `script failed` 매칭 1줄 추가 ③k-shorts 첫 커밋으로 롤백 지점 확보
- daily 페이지: concepts/daily/2026-11-25.md 생성

## [2026-11-26] daily-sync | 인덱스 +175/+54, 레지스트리 59개 폴더(신규 0), 크론 에러 집계기 0건·executions.db 실패 1건(4일 연속), 작업 변경 2,635개(요약 262)

- 색인: 총 **13,822 → 13,961 (+139)** — 신규 175 · 갱신 54 · 스킵 8 · **prune 36**. `index.db` **163.2MiB ≈171.1MB**(전일 161.3MiB, +1.9MiB), 원본 합계 1,428.7MB(전일 1,414.4, +14.3MB). 루트별 projects 11,270 / hermes 2,339 / wiki 215 / documents 137. 대용량 반입·이관 없음 → 특이사항 없음
- 레지스트리: **59개 폴더 (git 24 / 로컬 35) — 신규 0**. 파일수 k-shorts 7,108→**7,981**(+873, `tmp_*`·컷시트) · recon-chronicle 4,586→4,591 · story-workshop 228→229 · ani-maker 커밋일 11-26
- 크론: 집계기 24h **0건** 이나 `executions.db` 교차확인 **failed 1건** = `영상허브 갱신(07:40)` `79717d2c6a04` · 11-25 07:40:31→07:40:39 `Script exited with code 1` — `[retention]/[daily_views] analytics 토큰 갱신 실패 HTTP 400` → `yt_analytics_setup.py` 재동의 필요. **11-22·23·24·25 4일 연속 동일 유형 → 조치 필요(사람 1회 재동의, 자동화 불가)**. 07:47 재시도는 exit 0으로 기록됐으나 `retention.csv`를 **3행(1~2뷰)으로 덮어써** `ret_summary.count = 0` → **유지율 0편**(직전 96편 스냅샷 소실), `daily_views.csv` 2일치만. 실행 통계(40h) completed **979** / failed 1 / running 1. 미탐 원인 동일(`collect_cron_errors.py:84` — `Status: script failed` 소문자 미매칭, 1줄 패치 승인 대기 4일째)
- 게이트웨이: 11-23 23:29 기동(pid 1094) → **가동 ~54h**. 재귀 한도 계열 에러 없음. `.restart_pending.json` `requested_at` = **11-07 09:23**(19일째 그대로), mtime만 11-26 04:20 갱신 → 마커만 재작성·이행 없음
- 작업 변경 2,635 raw → 요약 262 (AppleDouble 0): **ani-maker 108(커밋 20) — 앵커 규격을 문서가 아닌 검사기로 고정(`anchor-spec.md`·`check_anchor.ts`: 캔버스 통일·팔 분리 4px·부츠 4%·관절 13개), 3D 단일 연속 메시+깊이 필드(`2268b43`), IK 걸음으로 발 미끄러짐 제거(`f293ff5`), chibi 6종·LEGO 손(`887cfce`), 30초 광고 5안 컷데이터(`f0d3c57`), 턱워프 립싱크(`f227855`), 모션 5종·장면 JSON 데이터화(22:33~22:42)`**, **k-shorts 84 — AI 해외화제 11-25 2편 `If_hF-RuwKw`(히드로 5터미널 수하물, 40.85초·−14.0 LUFS·재생목록 52) 12:00 / `JqBr98tUdSw`(사우전드오크스 하수처리, 47.29초·재생목록 53) 21:00, 둘 다 private+예약 실측, 캡션 패널 오염으로 컷 재조립 3회 기록, trending 1,527(신규 3·제작 65 제외)`**, **recon-chronicle 3 — 🎬 튜브노블 첫 업로드 EP02 `KOWPgtHUeoQ`(11-25 19:00)·EP03 `VE29RVVP7U4`(11-26 19:00), upload_queue ep02/03 done·ep04 이후 pending** — 11-24까지 업로드 0건이던 단계 돌파**, **my-media-agent 16 — 23:30 통계 정상(109편 26,254뷰 👍62), 07:47 재시도가 retention 3행·daily_views 2일치로 지표 결손**; **story-workshop 6 — `snapshots/2026-11-26.json` 357건(비git)**, **auto-trading 11-25 장중·장후 — bear·노출 0.0·자기자본 4,655,587(현금 4,211,017+411060 21주 444,570)·기준 5,000,032 대비 −6.89%**, post1 `d32df67`; skills `a7b4654`(**`cutout-character-rig` 신규 325줄 + references 9종**·**`ani-maker-rig-pipeline` 신규**·cutout-puppet-animation·ai-character-sheet·simulation-calibration·youtube-publish-operations), memories `fb47fe0`
- ⚠ 미커밋: k-shorts **38**(`.git`은 있으나 `main` 커밋 0 — 롤백 지점 없음) · auto-trading 14 · my-media-agent 11 · ani-maker 1 · arch-maker 1 · skills 1 / 비git: story-workshop · recon-chronicle
- 개선 제안: ①`yt_analytics_setup.py` 재동의(4일 연속 — 유지율·일별조회 복구) ②`collect_cron_errors.py:84`에 `script failed` 매칭 1줄 추가 ③analytics 실패 시 `retention.csv` 덮어쓰기 금지(백업 후 교체 — 96편→3행 리셋 방지) ④k-shorts 첫 커밋으로 롤백 지점 확보
- daily 페이지: concepts/daily/2026-11-26.md 생성

## [2026-11-27] daily-sync | 인덱스 +155/+44, 레지스트리 59개 폴더(신규 0), 크론 에러 집계기 0건·executions.db 실패 0건(기능 결손 1건 5일째), 작업 변경 663개(요약 234)

- 색인: 총 **13,961 → 14,110 (+149)** — 신규 155 · 갱신 44 · 스킵 1. `index.db` **164.5MiB ≈172.5MB**(전일 163.2MiB, +1.3MiB), 원본 합계 1,429.5MB(전일 1,428.7, +0.8MB). 루트별 projects 11,404 / hermes 2,351 / wiki 216 / documents 139. 대용량 반입·이관·prune 급변 없음 → 특이사항 없음
- 레지스트리: **59개 폴더 (git 24 / 로컬 35) — 신규 0**. 파일수 k-shorts 7,981→**8,435**(+454, `tmp_*`·컷시트) · story-workshop 229→**230** · recon-chronicle 4,591 · ani-maker 최신 커밋일 11-27
- 크론: 집계기 24h **0건**, `executions.db` 30h **completed 1,000 / failed 0 / running 1**(이 job) — 순수 실패 0. **단 기능 결손 1건 지속**: `영상허브 갱신(07:40)` `79717d2c6a04` 11-26 07:41 `completed`지만 `retention` 1편 수집 → `retention.csv` **3행(1~2뷰)** 그대로 = **유지율 0편**(96편 스냅샷 소실). **11-22~11-26 5일 연속 동일 증상 → 조치 필요(사람 1회 `python tools/yt_analytics_setup.py` 재동의, 자동화 불가)**. 미탐 원인 동일(`collect_cron_errors.py` — `text[:200]`의 `FAILED`만 보고 소문자 `Status: script failed` 미매칭, 패치 승인 대기 5일째). 이 job 자기 산출물은 프롬프트 본문의 `FAILED` 문자열로 오탐(11-26 05:34) — 무시
- 게이트웨이: 11-23 23:29 기동(pid 1094) → **가동 ~78h**. 재귀 한도 계열 에러 없음. `.restart_pending.json` mtime 11-26 23:18 갱신이나 `requested_at` = 11-07 09:23 그대로(**20일째 미이행**)
- 작업 변경 663 raw → 요약 234 (AppleDouble 0): **ani-maker 107(커밋 20) — 2분 퍼펫 필름(`make_puppet_2min.py`)·previz v3/v4(소파 앉기·군중 샷 분할) + 리그 물리(성인 소파·가구 솔리드·앉기 접촉·손맞잡기 수치 IK·누운 자세 버그 4종·벙어리장갑 2피스) + 블렌더 브리지 신설(`export_bake.py`→`blender_build.py`, three.js 월드변환 bake만 받는 규약, `docs/blender-export.md`) + `docs/render-and-clean.md`(프레임 캐시 41GB 실측 → mp4 검증 후 즉시 삭제), **k-shorts 70 — AI 11-26 2편 발행 `RxzGYHYr85g`(수력 양수발전·경사터널, 12:00·44.33초·−14.05 LUFS)·`R9HLXAPi8Es`(스위스 치즈, 21:00·40.08초·−14.27 LUFS), 둘 다 GATE PASS·private+publishAt 실측·재생목록 54→55·trending 1,581(신규 4)·seam 수치 오탐은 확대판독으로 통과 규칙 정착**, **recon-chronicle 2 — 「재건천하」 EP04 `hRWSjBeAeRE` 11-27 19:00·EP05 `e3-StcpiTl0` 11-28 19:00 예약, EP06~13 pending**, **my-media-agent 14 — 23:30 통계 정상(latest 14행 4,345뷰·history 갱신), 07:40 retention 3행 유지**, **story-workshop 6 — `snapshots/2026-11-27.json` 357건·early 05:05**, **auto-trading 11-26 장중·장후 bear·노출 0.0·자기자본 4,660,837(현금 4,211,017+411060 21주 449,820)·기준 5,000,032 대비 −6.78%**, post1 `1b780a3`; skills `f77172b`(doll-rig-previz+refs 2·ani-maker-previz·ani-maker-rig-pipeline+`references/character-acting.md`·chibi-clay refs·weekly-disk-hygiene, 20파일), memories `b578d7e`
- ⚠ 미커밋: k-shorts **38**(`.git`은 있으나 `main` 커밋 0 — 롤백 지점 없음) · auto-trading 14 · my-media-agent 11 · ani-maker 1 / 비git: story-workshop · recon-chronicle
- 개선 제안: ①`yt_analytics_setup.py` 재동의(5일 연속 — 유지율·일별조회 복구) ②`collect_cron_errors.py`에 `script failed` 소문자 매칭 1줄 추가 ③analytics 실패 시 `retention.csv` 덮어쓰기 금지(기존 96편 백업 후 교체) ④k-shorts 첫 커밋으로 롤백 지점 확보
- daily 페이지: concepts/daily/2026-11-27.md 생성

## [2026-11-28] daily-sync | 인덱스 +195/+66, 레지스트리 59개 폴더(신규 0), 크론 에러 집계기 0건·executions.db 실패 0건(기능 결손 1건 6일째), 작업 변경 2,420개(요약 287)

- 색인: 총 **14,110 → 14,300 (+190)** — 신규 195 · 갱신 66 · 스킵 2. `index.db` **165.8MiB ≈173.9MB**(전일 164.5MiB, +1.3MiB), 원본 합계 1,430.3MB(전일 1,429.5, +0.8MB). 루트별 projects 11,577 / hermes 2,364 / wiki 217 / documents 142. 대용량 반입·이관·prune 급변 없음 → 특이사항 없음
- 레지스트리: **59개 폴더 (git 24 / 로컬 35) — 신규 0**. ani-maker 최신 커밋일 11-27 · story-workshop 230파일 · recon-chronicle 4,591파일
- 크론: 집계기 24h **0건**, `executions.db` 30h **completed 1,000 / running 1**(이 job) / **failed 0** — 순수 실패 0. **미해결 기능 결손 1건 지속**: `영상허브 갱신(07:40)` `79717d2c6a04` 11-22~11-27 **6일 연속** `completed`지만 `retention.csv` **3행(1~2뷰)** = **유지율 0편**(96편 스냅샷 소실). 11-27 실행분 헤더도 `유지율 0편 (중앙 None%)` → **Analytics OAuth 재동의 필요(사람 1회, 자동화 불가) → 조치 필요**. 미탐 원인 동일(`collect_cron_errors.py` 소문자 `script failed` 미매칭, 패치 승인 대기 6일째). 이 job 자기 산출물은 프롬프트 본문 `FAILED` 문자열로 오탐 — 무시
- 게이트웨이: 11-23 23:29 기동(pid 1094) → **가동 4일 6시간**. 재귀 한도 계열 에러 없음. `.restart_pending.json` mtime 11-27 20:37 갱신이나 `requested_at` = 11-07 09:23:56 그대로(**21일째 미이행**)
- 작업 변경 2,420 raw → 요약 287 (AppleDouble 0, 디스크 `._*` 510건은 창 밖): **ani-maker 129(커밋 23) — 「인형의 나라」 EP01~03 씬·대본(`scenes/dc01|ep02|ep03` 24개씩) + 피노키오 파일럿 `624bc0e` 24컷·192.6초·true-doll 엔딩 + 퍼펫 문법 수치화(`00dcc46` 6초당 제스처 사다리·머리 클릭) + 리그 물리 버그 4종(머리-헤어쉘 관통·가구 텔레포트·천 관성·달리기 발 접지), `viewer_ad.html` 11회 수정**, **k-shorts 71 — AI 11-27 2편 `XZUFuF5mowI`(LP 레코드 12:00·38.89초·−13.93 LUFS·재생목록 56)·`AZ-WHcJ7ipQ`(실크 21:00·39.46초·−14.07 LUFS·재생목록 57), 둘 다 GATE PASS·private+publishAt 실측·trending 1,581→1,627(신규 46)·tmp_* 검증툴 31개 추가**, **recon-chronicle 2 — 「재건천하」 EP06 `U1jC7I7yEkA` 11-29 19:00·EP07 `2KbwPswOkuM` 11-30 19:00 예약(EP04 11-27 송출)**, **my-media-agent 39 — 23:30 통계 정상(14행 4,352뷰)·「음악-원리」 화음 편 착수(`PLAN_화음의원리.md`+`chorale4_voicing.py`·`chorale4_render.py`)·SFX 수집기(`fetch_sfx_library.py`), retention 3행 유지**, **story-workshop 6 — snapshot 2026-11-28 356건·early 05:05**, **lotto `predictions/20261127.json` 5세트(1,251회차)**, **auto-trading 11-27 bear·노출 0.0·자기자본 4,671,022(현금 4,211,017+411060 21주 460,005)·기준 대비 −6.58%**, post1 `4aa1ea8`; skills `d25cb51`(**`synthesized-choral-audio`·`ani-maker-doll-episode` 신규**, ani-maker-previz+refs 3·doll-rig-previz refs·k-shorts-automaker·threejs-scene-video refs, 20파일 +1,156/−86), memories `f718c42`
- ⚠ 미커밋: k-shorts **38**(`.git`은 있으나 `main` 커밋 0 — 롤백 지점 없음) · my-media-agent 15 · auto-trading 14 · ani-maker 1 / 비git: story-workshop · recon-chronicle
- 개선 제안: ①`yt_analytics_setup.py` 재동의(6일 연속 — 유지율·일별조회 복구, 최우선) ②`collect_cron_errors.py`에 `script failed` 소문자 매칭 1줄 추가 ③analytics 실패 시 `retention.csv` 덮어쓰기 금지(96편 백업 후 교체) ④k-shorts 첫 커밋으로 롤백 지점 확보 ⑤`.restart_pending.json` 21일 미이행 → 게이트웨이 예방 재시작 시점 결정
- daily 페이지: concepts/daily/2026-11-28.md 생성

## [2026-11-29] daily-sync | 인덱스 +221/+121, 레지스트리 59개 폴더(신규 0), 크론 에러 집계기 0건·기능 결손 1건 7일째, 작업 변경 5,210개(요약 848)

- 색인: 총 **14,300 → 14,508 (+208)** — 신규 221 · 갱신 121 · 스킵 1. `index.db` **168.4MiB ≈176.6MB**(전일 165.8MiB, +2.6MiB), 원본 합계 1,432.0MB(전일 1,430.3, +1.7MB). 루트별 projects 11,741 / hermes 2,406 / wiki 218 / documents 143. 대용량 반입·이관·prune 급변 없음
- 레지스트리: **59개 폴더 (git 24 / 로컬 35) — 신규 0**. k-shorts 10,592→**13,647** · recon-chronicle 4,591→4,532 · lotto 38→39 · story-workshop 231→232. 최신 커밋일 golf-swing-repo 11-29 · ani-maker/my-media-agent 11-28
- 크론: 집계기 24h **0건**, `output/` 교차확인 최근 24h 44파일 **FAILED 헤더 0건**(검출 FAILED 2건은 10-27·09-19 과거 잔존). **미해결 기능 결손 1건 7일째**: `영상허브 갱신(07:40)` `79717d2c6a04` 11-22~11-28 연속 `completed`지만 `retention.csv` **4행(데이터 3행)·daily_views 4행** = 유지율 0편(96편 소실) → **Analytics OAuth 재동의 필요(사람 1회) → 조치 필요**. 미탐 원인 `collect_cron_errors.py` 소문자 `script failed` 미매칭(`grep -c` 0, 패치 대기 7일째). 오늘 07:40 실행은 이 크론 이후
- 게이트웨이: 11-23 23:29 기동(pid 1094) → **가동 5일 6시간**. 재귀 한도 계열 에러 없음. `.restart_pending.json` mtime 11-29 04:32 갱신되나 `requested_at` = 11-07 09:23:56 그대로(**22일째 미이행, mtime만 도는 루프**)
- 작업 변경 5,210 raw → 요약 848 (AppleDouble 0): **ani-maker 102(커밋 29) — 프리비즈 큐브 파이프라인 정착: 캔버스 set/floor→큐브 매핑(`53aa5ab`)·마네킹 뷰어+프레임 렌더러·평면도 생성기(`c8a8d6f`)·세트 드레싱+리그 숨김(`d925acc`)·벽 BackSide+카메라 통과 가드(`6e10ba2`)·소품 5종 유모차/우산/네온간판/사물함/아기신발(`75c604f`)·영상모델 클린 레퍼런스 팩 540x960(`082cf01`)·끝프레임+배경 플레이트(`34945d9`)**, **my-media-agent 102(커밋 10) — 기본 엔진 cube 전환(BJ 결정·`51eeb6c`)·`--engine cube`(`2732ec7`)·레퍼런스 강도 라벨·플레이트 요약 덮어쓰기 버그(`345963d`)·실내 자동 벽체+furniture/space(`ed8602e`)·EP02 props.json(`baf8592`)·레퍼런스 게이트 4종(`2e5c598`)·23:30 통계 14행 4,352뷰 👍19**, **k-shorts 66 — AI 11-28 2편 `h3Yck-AFD-0`(자전거 12:00)·`b2gh_7oF2iU`(전기기타 Deviser 174.0x·33.56초·−13.97 LUFS·TP −3.43·GATE PASS·재생목록 59·40키워드 스윕 127건·EC 7자 훅 잘림 함정), 미커밋 38 유지**, **golf-swing-repo 43(커밋 13) — 클립 소싱 기준·포즈 추출기(어깨너비 정규화)·템포 측정기(타격음 임팩트 고정·슬로모 보정)·다중 검출 중앙값·리타겟 검증 게이트·24.6만뷰 패키징 분석·물리 merge `c6f9f2a`**, **recon-chronicle 2 — 「재건천하」 EP08 `LF16hgNPew0` 12-01 19:00·EP09 `I-oOCrLxGhU` 12-02 19:00 업로드**, **story-workshop 6 — snapshot 2026-11-29 356건·early 05:05·analytics_daily**, **auto-trading 1 — 11-28 주간 총자산 4,671,022(+13,755/+0.30%)·bear 34거래일·노출 0.0·시그널 30건 전량 차단·손익 전부 금 411060 21주 +3.08%·기준 대비 −6.58%**, lotto 예측 1건 추가; post1 `69d2d56`; skills `d5ae42f`(백업)+`7ccfb5b`(legal-marketing-copy vendor 4종)+`d92cb4d`(korean-humanizer im-not-ai v2.4.8 vendor), memories `23a7a21`
- ⚠ 미커밋: k-shorts **38**(`main` unborn — `git log` "does not have any commits yet", 7일째 롤백 지점 없음) · my-media-agent 14 · auto-trading 14 · ani-maker 4 / 비git: story-workshop · recon-chronicle
- 개선 제안: ①`yt_analytics_setup.py` 재동의(7일 연속 — 최우선, 사람 1회) ②`collect_cron_errors.py` 소문자 매칭 1줄 ③analytics 실패 시 `retention.csv` 덮어쓰기 금지 ④`retention.csv` 데이터 < 50행이면 경보(무음 결손 감지) ⑤k-shorts 첫 커밋으로 롤백 지점 확보 ⑥`.restart_pending.json` 22일 미이행 → 예방 재시작 시점 결정
- daily 페이지: concepts/daily/2026-11-29.md 생성


## [2026-11-30] daily-sync | 인덱스 +409/+75, 레지스트리 59개 폴더(신규 0), 크론 에러 집계기 0건·소문자 script failed 1건 미탐, 작업 변경 5,858개(요약 516)

- 색인: 총 **14,508 → 14,580 (+72)** — 신규 409 · 갱신 75 · 스킵 2. **prune ≈337**(스킬 재편으로 삭제된 SKILL.md 반영). `index.db` **166.7MiB ≈174.8MB**(전일 168.4MiB ≈176.6MB, −1.7MiB), 원본 합계 1,431.4MB(전일 1,432.0). 루트별 projects 11,898 / hermes 2,320 / wiki 219 / documents 143
- 레지스트리: **59개 폴더 (git 24 / 로컬 35) — 신규 0**. k-shorts 13,647→**19,050**(cutsheet_1129pm2 494·edit 185·thumbs 66) · recon-chronicle 4,532→4,534 · story-workshop 232→233. 최신 커밋일 golf-swing-repo·my-media-agent·post1 11-29~30
- 크론: 집계기 24h **0건**, `output/` 교차확인 24h FAILED 헤더 0건. **다만 소문자 `Status: script failed` 1건 미탐** = `튜브소설 유튜브 매일 2편 예약` `0166672b49e0` 11-29 17:07 — `UPLOAD_FAIL EP10/EP11: /tmp/ep1N_desc.txt 없음`. `/tmp` 메타 소실이 원인이고 EP12·EP13도 같은 경로라 연쇄 실패 예정 → **조치 필요**. 미탐 원인 `collect_cron_errors.py`가 `"FAILED"` 대문자만 매칭(패치 대기 8일째)
- 기능 결손 지속: `영상허브 갱신(07:40)` `79717d2c6a04` — `retention.csv` 4행(데이터 3)·`daily_views.csv` 4행 = **유지율 0편 8일째**. 조회수 통계는 정상(14행 4,353뷰 👍19). `yt_analytics_setup.py` 재동의 필요(사람 1회)
- 게이트웨이: 11-23 23:29 기동(pid 1094) → **가동 6일 6시간**. 재귀 한도 계열 에러 없음. `.restart_pending.json` mtime 11-29 23:24이나 `requested_at`=11-07 09:23:56 그대로(**23일째 미이행**)
- 작업 변경 5,858 raw → 요약 516 (AppleDouble 0): **golf-swing-repo 112(커밋 20) — EP2 「해외 톱10」 착수: 자막 정본→문장별 나레이션(Charon 48kHz·5.6자/초)+느린문장 자동검출·클립 움직임 전수 판정 73(스윙56/약함8/정지9, 축소평균 폐기)·프로그램 나란히보기 헤드리스 캡처(capSplit)·3분할 panels(실사+3D 1920x960)·포즈 판정 기준 정정·`docs/STATE.md` 신설·EP1 최종 332MB+업로드 도구(11-30 20:00 KST 예약)**, **skills 11커밋 — content-pipeline 69개 → 6 카테고리 분해·T0 라우터 4개 routers/ 승격·20KB 초과 34개 references 분리(1,118KB→444KB, −60%)·이름 클러스터 24→8 병합·루트 허브 10개 강등·FilmCraft 3스킬 병합**, **my-media-agent 21(커밋 1 `b29fead`) — skill_drift_check·shrink_skills 도구·영상제작_표준과정 갱신·골프 업로드 도구 2종·23:30 통계 14행 4,353뷰 👍19·retention 3행 유지**, **k-shorts 91 — 전부 `tmp_*_1129am/pm` 소재발굴·후보diff·컷시트 검증(cutsheet_1129pm2 494)·trending 04:56 갱신, 단 11-29 발행 0건 → AI 해외화제 11-28 2편 이후 2일 공백**, **recon-chronicle — EP10/EP11 업로드 실패, EP12/13 pending(전부 `/tmp` desc)**, **story-workshop 6 — snapshot 2026-11-30 356건·early 05:05·observations 03:00**, **auto-trading 1 — 11-28 주간: KOSPI 4,915.68(+0.94%)·코스닥 +9.81%·총자산 4,671,022(+13,755/+0.30%)·bear 34거래일·노출 0.0·금 21주 9.85%·기준 대비 −6.58%**, post1 `fec7701`, memories `826b650`
- ⚠ 미커밋: k-shorts **38**(`main` unborn 8일째) · auto-trading 14 · ani-maker 4 · my-media-agent 3 / 비git: story-workshop · recon-chronicle
- 개선 제안: ①`tube_upload_daily.py` desc/thumb를 `/tmp` → `tube_s1/meta/` 영구 경로(또는 queue 인라인) + 실패 시 status pending 유지, EP10~13 재생성 후 재시도 ②`yt_analytics_setup.py` 재동의(8일째, 사람 1회) ③`collect_cron_errors.py` 소문자 `Status: script failed` 매칭 추가 ④k-shorts 첫 커밋 ⑤`.restart_pending.json` 23일째 → 예방 재시작 시점 결정
- daily 페이지: concepts/daily/2026-11-30.md 생성

## [2026-12-01] daily-sync | 인덱스 47/47(총 14,734, +154), 레지스트리 59개 폴더(신규 0), 크론 에러 집계기 0건·실패 1건 미탐 확인, 작업 변경 1,684개(요약 272)

- 색인: 신규 47 / 갱신 47 / 스킵 1, 총 **14,734**(전일 14,580 → **+154**), 원본 합계 **1,432.6MB**, **index.db 168.4MiB ≈176.6MB**(전일 166.7MiB, +1.7MiB). 루트별 projects **12,027**(+129) / hermes 2,332 / wiki 229 / documents 146. 유형별 code 5,077 · config 4,719 · doc 3,239 · image 721 · web 495 · pptx 104
- 레지스트리: **59개 폴더 (git 24 / 로컬 35) — 신규·제거 0**. 변경은 날짜·파일수 갱신뿐(k-shorts 19,050→20,462 · lotto 39→40 · story-workshop 269→270 · recon-chronicle 4,534→4,536). 정렬 순서 변경(golf-swing-repo 최상단)
- 크론: 집계기 24h **0건**, 36h 헤더 교차확인 결과 **실패 1건** = `튜브소설 유튜브 매일 2편 예약` `0166672b49e0` 11-30 17:10 `Status: script failed` · `UPLOAD_FAIL EP12: '/tmp/ep12_desc.txt' 없음` · `EP13` 동일. **11-30 페이지가 예고한 연쇄 실패가 그대로 실현** — 큐 12항목 중 EP10~13 **4편 전부 `status=error`**, 재시도 경로 없음
- 미탐 원인 **9일째 동일 코드**: `collect_cron_errors.py` `is_failed = "FAILED" in text[:200] or "## Error" in text or "Traceback" in text` — 소문자 `script failed`·`UPLOAD_FAIL` 미매칭. 1줄 수정으로 닫힘
- 기능 결손 **9일째**: `영상허브 갱신(07:40)` `79717d2c6a04` — `retention.csv` 3행(데이터)·`daily_views.csv` 4행 = 유지율 0편. 조회수 통계는 정상(my-media-agent 23:30 14행 4,355뷰 👍19). `yt_analytics_setup.py` 재동의 필요(사람 1회)
- 게이트웨이: 11-23 23:29 기동(pid 1094) → **가동 7일 6시간**, 재귀 한도 계열 에러 없음. `.restart_pending.json` `requested_at` 11-07 09:23 그대로(**24일째 미이행**, mtime 만 12-01 04:11 갱신)
- 작업 변경 1,684 raw → 요약 272(AppleDouble 0): **🗺 프로젝트 지도 3층 구조 신설 — `~/projects/AGENTS.md`(151줄)·`SKILL_MAP.md`(60줄) + 7개 프로젝트 진입점 AGENTS.md(ani-maker 2커밋·my-media-agent 2·arch-maker·enterprise-search·auto-trading·craft-clis·golf), 규칙 4줄·기록 4종(summary/decisions/facts/lessons)·착수 4결정·신뢰 순위 7단계·인벤토리는 registry 로 위임**, **🎬 golf-swing-repo 111(커밋 3 `8977254` 11-30 21:57 · `35fc5eb` 22:35 · `c3512f8` 12-01 00:26) — 2편-A 재구성: 3D 덜덜 떨림(스테일 프레임 제거·포즈 60fps 업샘플·3분할 3D 장수 기준)·앱 원값 텔레메트리·마크를 포즈에서 계산·3D 카메라 videoMatch·문단 내 같은 선수 유지·대본 v11「정답 스윙은 없다」, STATE: 프리뷰 v12/v7 완료·나레이션 Charon 68문장 ≈130원 승인 대기·2편 마감 보류**, **k-shorts 77 — 11-30 발행 2편 정상(12:00 크레용 `MWYiZqr2qnM`·21:00 안경렌즈 `j4RHumDDkzE`) → 11-29 보고한 'AI 해외화제 2일 공백' 해소, 축구공 리믹스 `gJuScKSgvGM`(31.50s·−14.05 LUFS·TP −0.61·GATE PASS·export 40.0MB)·렌즈 `build_1130pm.log`, 단 `main` unborn 9일째·미추적 42**, **recon-chronicle — EP12/13 실패 굳음(upload_queue.json·upload_log.txt)**, **my-media-agent 19(커밋 2 `eeba868`·`43074bd`) — 23:30 통계 14행 4,355뷰(+2) 👍19·has_stats 14/14·심해 애니판30/ai06/ai10/ai11 analytics·STATE/HISTORY**, **auto-trading(커밋 `00a538b`) — 11-30 총자산 4,668,187(11-27 4,671,022 → −2,835/−0.06%)·bear 유지·노출 0.0·금 411060 21주 457,170(9.79%)·기준자본 대비 −6.64%·신호 3건 체결 0**, **story-workshop 8 — snapshot 2026-12-01(03:00)·early 05:05·observations 03:00·yt_pred_weekly**, post1 `888b107`(06:00)
- ⚠ 미커밋: k-shorts **42** · auto-trading 17 · my-media-agent 8 · ani-maker 4 · arch-maker 2 · enterprise-search 2 / 비git: story-workshop · recon-chronicle
- 개선 제안: ①`tube_upload_daily.py` desc/thumb `/tmp` → `tube_s1/meta/`(또는 queue 인라인) + 실패 시 `pending` 유지, EP10~13 재생성 후 재시도 ②`collect_cron_errors.py` 소문자 `script failed`·`UPLOAD_FAIL` 매칭 추가(9일째 대기) ③`yt_analytics_setup.py` 재동의(9일째, 사람 1회) ④k-shorts 첫 커밋(9일째 unborn) ⑤`.restart_pending.json` 24일째 → 예방 재시작 시점 결정
- daily 페이지: concepts/daily/2026-12-01.md 생성 · index.md Learnings 5→**9건** 자동 재생성(누락 4건 복구: 정규화좌표·측정기오탐·카드조판·캐시)

## [2026-12-02] daily-sync | 인덱스 +2,428/+72(총 16,835), 레지스트리 60개 폴더(신규 1 = comfy-local), 크론 에러 집계기 0건·실패 0건, 작업 변경 2,545개(요약)

- 색인: 신규 **2,428** / 갱신 72 / 스킵 50, 총 **16,835**(전일 14,734 → **+2,101** = 신규 2,428 − prune 327). 원본 합계 **1,490.5MB**, **index.db 201.2MiB ≈211MB**(전일 176.6, **+24.6MB**). 루트별 projects 14,111 / hermes 2,346 / wiki 230 / documents 148. 유형별 code 6,855 · config 4,952 · doc 3,357 · image 721 · web 502 · pptx 104
- 증가의 정체: **comfy-local 신규 설치**(12-01 23:44 ComfyUI 클론 13GB·models 10GB·upstream `3b91771`)가 2,128행 = 신규의 **87%**. 작업 성과가 아닌 **툴체인 설치** — EXCLUDE_PATHS 정책 후보(승인 대기로만 기록, 스크립트 미변경)
- 레지스트리: **60개 폴더 (git 24 / 로컬 36) — 신규 1 `comfy-local`**. 파일수 변동 k-shorts 20,462→2,052 · recon-chronicle 4,536→113 = **12-01 22:15 외장 이관**(`/Volumes/My Passport/ssd_archive_20261201/`) 반영
- 크론: 집계기 24h **0건**. 36h 헤더 교차확인 후보 2건(`28ea…` 자기 실행파일 · `a65fb… `daily-memory-to-notion` 12-02 00:05) **모두 프롬프트 문자열 오탐**. 72h `Status:` 스캔 실제 실패 = 11-29 17:07 · 11-30 17:10 **2건뿐**, 82개 job 전부 `last_status=ok`
- ⚠ **예방 경보**: `튜브소설 2편 예약`(`0166672b49e0`) 큐 폴더 `recon-chronicle/tube_s1` 이 외장 이관으로 소실 → 오늘 17:00 `QUEUE.read_text()` `FileNotFoundError` **실패 확정**. 보관 큐 done 8 / error 4(EP10~13) — `error` 는 재시도 대상 아니라 경로 복구해도 자동 재개 없음
- 작업 변경 3,339 raw → **2,545**(AppleDouble 0), 커밋 8저장소 35건: **golf-swing-repo 20**(2편 A `9eZ7ml5F6TQ` 12/02 20:00 · B `KRahd5SoH3E` 12/04 20:00 예약, 2편-B 첫 조립 568.7초·오디오 정본 533.8초) · **my-media-agent 9**(할로윈 단편 ep01 43컷 프리비즈 124.0초 + `tools/gen` 지역별 inpaint 로 인물 생존 32/43, 전부 로컬 0원, EVIDENCE.md) · **ani-maker 3**(다인원·소품·CUBE_SIZE·three 자동 복구) · post1 1 · ComfyUI 1 · web-craft 1
- 미커밋: k-shorts **43**(`main` unborn 10일째) · auto-trading 17 · ani-maker 4 · arch-maker 2 · enterprise-search 2 / 디스크 여유 **44Gi**(직전 12GB → 회복) / 게이트웨이 11-23 23:29 기동 **8일 6시간** · `.restart_pending.json` 25일째 미이행 · 유지율 0편 **11일째**(retention 3행)
- daily 페이지: `concepts/daily/2026-12-02.md` 생성 · index.md Learnings 9건 재생성 · Daily 카탈로그 추가 · git 백업

## [2026-12-03] daily-sync | 인덱스 +203/+132(총 17,029), 레지스트리 60개 폴더(신규 0), 크론 에러 1건(튜브소설 script failed · 조치 필요), 작업 변경 375개(요약)
- 인덱스: 신규 **203** / 갱신 132 / 텍스트 없음 스킵 9, 총 **17,029**(전일 16,835 → **+194** = 203 − 9, prune 0). 원본 합계 **1,508.2MB**(전일 1,490.5), **index.db 205.0MiB ≈215MB**(전일 201.2, **+3.8MiB**). 루트별 projects 14,290 / hermes 2,358 / wiki 231 / documents 150. 유형별 code 6,865 · config 5,061 · doc 3,426 · image 721 · web 508 · pptx 104
- 레지스트리: **60개 폴더 (git 24 / 로컬 36) — 신규 0**. 어제 편입된 `comfy-local` 유지
- 크론: 집계기 24h **1건** = `튜브소설 유튜브 매일 2편 예약`(`0166672b49e0`) · 12-02 17:00 `**Status:** script failed` — `tube_upload_daily.py:28` `QUEUE.read_text()` → `FileNotFoundError: ~/projects/recon-chronicle/tube_s1/upload_queue.json`(큐 폴더 12-01 22:15 외장 이관). **12-02 페이지의 "17:00 실패 확정" 예고 그대로 실현**. 36h 교차확인 실제 실패 이 1건뿐(`28ea…` 자기 실행파일 오탐 제외), 82 job = ok 75 / error 1 / 미실행 6
- ⚠ **조치 필요(2일째)**: job 은 enabled(17:00) → **오늘 17:00 재실패 예정**. 큐 원본은 외장에만(`/Volumes/My Passport/ssd_archive_20261201/recon-chronicle/tube_s1`), 상태 **done 8 / error 4(EP10~13, `/tmp/ep1N_desc.txt` 소실)** — `error` 는 재시도 대상 아니라 경로 복구로도 4편 자동 재개 없음. 해결책은 사람 결정: `TUBE` 경로 갱신 또는 job pause(스크립트 임의 수정 금지)
- 미탐 패치 **12일째**: `collect_cron_errors.py` `is_failed` 가 소문자 `script failed`·`UPLOAD_FAIL` 미매칭(오늘 건은 Traceback 이 있어 잡혔을 뿐)
- 작업 변경 9,478 raw → **375**(AppleDouble 0), 커밋 3저장소 3건: **🎬 my-media-agent 260파일(커밋 0 · 미커밋 13) — 새 클레이 단편 「반쪽-식탁」 ep01 착수(807MB · 기획 v1 = Changing Batteries 277초 해부 · 나레이션 43구간/160초 · 9비트 · 실화소재 3편/1안 「삼백 킬로」 돌아온 백구) + **파이프라인 캔버스 3종 신설**(`pipeline_canvas.py` 캐릭터시트1회→첫이미지1장→마지막프레임 승계→장소변경만 신규→승인게이트 · `clip_canvas.py` 배경 연속=클립1개 · `fill_set_blockout.py` 장소별 벽·바닥·소품 용적), `cut_canvas.py` 수정 — 컷 단위 → 클립 단위·프레임 승계로 이동**, 할로윈 ep01 43컷 모델 렌더 + `script_prev_1202.json`, 심해 애니판30 `3e-gZp54FHY` **4뷰**/28.27일, **k-shorts 45 — meta1202am 3·meta1202pm 14·`ai_candidates_kw20pm`·AI오전 09:00 ok·AI오후 16:00 ok, `main` unborn 11일째·미커밋 46**, **comfy-local 22 — SVD-XT 4.5G·AnimateDiff 1.7G·CLIP-Vision 2.4G 유입(13→18GB)**, story-workshop 6 · auto-trading 2(live_track 12-02 15:45) · post1 `bb5900c` · skills `cb16d77` · memories `77fa5c1`
- 미커밋: k-shorts **46**(unborn 11일째) · auto-trading 17 · my-media-agent **13** · ani-maker 4 · arch-maker 2 (story-workshop 0)
- 디스크 여유 **25Gi**(전일 44Gi, **−19Gi**): `/private/tmp` **15G** 중 golf `ep2_preview` 7.5G + `ep2_players_v2` 2.5G = 10G + comfy 모델 +5G. tmp 스테이징 정리는 BJ 판단(자동 삭제 금지)
- 게이트웨이 11-23 23:29 기동(pid 1094) **9일 6시간** · 재귀 한도 계열 에러 없음 · `~/.hermes/state.db` 3.3GB · 유지율 0편 **12일째**(retention 12-02 3행, Analytics 재동의 사람 1회)
- daily 페이지: `concepts/daily/2026-12-03.md` 생성 · index.md Learnings 9건 재생성(`카드-조판` frontmatter title 보강) · Daily 카탈로그 추가 · git 백업
## [2026-12-04] daily-sync | 인덱스 +153/−2(총 17,181), 레지스트리 60개 폴더(신규 0), 크론 에러 1건(튜브소설 script failed · 조치 필요), 작업 변경 285개(요약)
- 인덱스: 신규 **153** / 갱신 60 / 텍스트 없음 스킵 2, 총 **17,181**(전일 17,029 → **+152** = 153 − 2 스킵 + prune 1). 원본 합계 1,509.1MB(전일 1,508.2), **index.db 206.4MiB ≈216MB**(전일 205.0, +1.4MiB). 루트별 projects 14,426 / hermes 2,371 / wiki 232 / documents 152. 유형별 code 6,930 · config 5,095 · doc 3,475 · image 721 · web 512 · pptx 104
- 레지스트리: 60개 폴더(git 24 / 로컬 36) — 신규 0, 날짜·최근커밋일만 갱신
- 크론: 24h 1건 = `튜브소설 유튜브 매일 2편 예약`(0166672b49e0) 12-03 17:00 `script failed` — `tube_upload_daily.py:28` `FileNotFoundError`(큐 폴더 12-01 22:15 외장 이관). 3일 연속 동일. 36h 교차확인 실제 1건(daily-sync 자기 실행파일 오탐 제외). 82 job = ok 75 / error 1 / 미실행 6. 큐 done 8 / error 4(EP10~13, `/tmp` desc 소실). **오늘 17:00 재실패 예정 → 경로 갱신 또는 pause 는 사람 결정**
- 작업 변경 2,400 raw → 285(AppleDouble 0), 커밋 4저장소 9건: my-media-agent 6(단편 3편 — 우산 147.6초 12-05 20:00 `OF_DQ6nQUe8` · 시간을 사는 노인 153.0초 12-07 20:00 `qTzg1XQR0nc` · 반쪽-식탁 131.1초 업로드 전 / Lyria 3 Pro BGM 전환 $0.16 / 2.5D 클레이 정본), post1 `a53599d`, skills `e2d67fe`, memories `5eec903`
- 미커밋: k-shorts 46(unborn 12일째) · auto-trading 17 · ani-maker 4 · arch-maker 2 · my-media-agent **0**
- 디스크 여유 53Gi(25→53Gi, +28Gi · /private/tmp 14G 유지) · 게이트웨이 10일 6시간 · state.db 3.3GB · 유지율 3행 13일째
- daily 페이지: `concepts/daily/2026-12-04.md` 생성 · index.md Learnings 9건 재생성 · git 백업

## [2026-12-05] daily-sync | 인덱스 +160/−3,041(총 14,300), 레지스트리 60개 폴더(신규 0), 크론 에러 1건(튜브소설 script failed · job paused), 작업 변경 250개(요약)
- 인덱스: 신규 **160** / 갱신 53 / 텍스트 없음 스킵 14, 총 **14,300**(전일 17,181 → **−2,881** = 신규 160 − prune 3,041). 원본 합계 1,499.4MB, **index.db 189.9MiB**(전일 206.4MiB, −16.5MiB). 루트별 projects 11,525 / hermes 2,388 / wiki 233 / documents 154
- **★ 총계 급감 원인 = 외장 이관(버그 아님)**: 12-04 16:19~17:49 `ssd_archive_20261204` 생성 — **46GB / 116,853파일**. `series/` 9편 **24,441파일**(건축-이야기 10,380·소리를보는아이 4,284·반쪽-식탁 3,870·심해 2,435·할로윈 1,641·기억복원 805·자동차-원리 689·비오는날의우산 190·시간을사는노인 147) + `MI8/lawyer-promotion-agent` 27,189 + `Movies/golf` 87. rsync 검증 후 **git 추적분(kept_tracked 1~95)만 남기고 로컬 삭제** → 색인 projects 14,426→11,525(−2,901)
- 레지스트리: 60개 폴더(git 24 / 로컬 36) — 신규 0, 날짜·최근커밋일만 갱신
- 크론: 24h 1건 = `튜브소설 유튜브 매일 2편 예약`(0166672b49e0) 12-04 17:00 `script failed` — `tube_upload_daily.py:28` `QUEUE.read_text()` `FileNotFoundError`(12-01 외장 이관). **4일 연속 동일 원인.** 단 **job 이 이제 `enabled:false`**(state scheduled·last_status error) → 오늘 17:00 재실패 없음. 큐 done 8 / error 4(EP10~13, 재개 경로 없음 — 재활성화 시 즉시 재실패). 36h 교차확인 실제 1건(daily-sync 자기 실행파일 오탐 제외). **81 job 중 24h 실행 35 = ok 34/error 1, 미실행 46**. 미탐 패치 14일째
- 작업 변경 2,336 raw → 250(AppleDouble 31, comfy-local 31건 전량 `._`), 커밋 4저장소 5건: my-media-agent 2(수취인불명 ep01 23컷·282초·$10.32·클립 33·mp4 96·최종 v1~v5 / 기획 「하루를 반복하는 소년」 12컷 150초), post1 `2af52a9`, skills `5758d75`, memories `d5252db`
- ⚠ **새 리스크**: 「반쪽-식탁」 ep01(업로드 전)의 로컬 자산이 이관으로 전부 외장행 — 로컬엔 `script.json`만. 업로드·썸네일 교체는 외장 마운트 필수(「우산」은 12-05 20:00 예약 `OF_DQ6nQUe8` 유튜브측 완료)
- 미커밋: k-shorts 46(unborn 13일째) · my-media-agent 10 · auto-trading 17 · ani-maker 4 · arch-maker 2
- 디스크 여유 64Gi(53→64Gi, +11Gi · /private/tmp 15G 유지) · 게이트웨이 11일 6시간 · state.db 3.3GB · 유지율 3행 14일째
- daily 페이지: `concepts/daily/2026-12-05.md` 생성 · index.md Learnings 9건 유지(변동 없음) · git 백업
