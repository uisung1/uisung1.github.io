# 리소스 출처 (v0.6)

v0.5부터 이 게임은 **직접 그린 도트 그래픽만** 사용합니다.
v0.4에서 쓰던 외부 CC0 스프라이트(Kenney Tiny Town · Tiny Ski · Tiny Dungeon)는
게임의 자체 도트 화풍과 어울리지 않아 모두 걷어냈습니다.

- 지형 · 건물 · 캐릭터 · 소품 · 아이콘: 이 게임을 위해 직접 그린 픽셀 아트
- 외부 이미지 · 사운드 파일 없음 (효과음은 WebAudio로 실시간 합성)

## v2.1 (2026-12-25) — 버드 도트 에셋 팩
- 타이틀 배경 일러스트 · 주인공 2명 · 주민 18명(4×4 걷기 시트, 64×64 셀 · 1.3배 비율) · 마을 건물 9동: `assets/v21/` (WebP)
- 제작: 백의성 님이 버드로 생성해 전달한 이미지를 투명 분리·정리해 사용
- **v2.1 2단계 (같은 날)** — 남은 분리 자산 137장(wired 159파일)을 게임에 연결:
  - `tiles/` 27 (바닥 타일 17 + 길 연결용 파생 타일 `_fill/_l/_r/_t/_b` 10) · `lava_tiles/` 20 (황토·화산 타일 8 + 파생 12)
  - `symbols/` 21 (당산나무 · 돌담 · 새벽 비석 · 나무 · 갈대 · 광맥 등) · `props/` 13 (평상 · 게시판 · 진열대 · 화로 · 약초 건조대 등)
  - `spirits/` 29 (정령 6형태×5속성 중 땅 항아리 1종 제외) · `bosses/` 7 (사방신 5 + 던전 보스 2) · `dragons/` 3 (해룡 · 홍룡 · 서리 수호자)
  - `skills/` 11 (전투 스킬 이펙트) · `items/` 16 (아이템 · 장비 아이콘) · `interior/` 12 (실내 마루 · 회벽지 · 가구)
  - 배지(`AI 생성`)가 그림을 덮은 자산 5종(flowerbush_pink · herb_patch · fx_dust_cloud · spirit_trap_earth · boss_frost_guardian)은 싣지 않고 깨끗한 대체본을 사용. 배지가 구석에만 살짝 겹친 dye_tubs · lamp_stand · berries_ore 는 배지 픽셀만 지워 정리.
  - 파생 타일(`_fill/_l/_r/_t/_b/_h`)은 위 타일에서 길 가운데 부분을 잘라 만든 것.
- 원본 분리 자산(143장, 손대지 않은 원본): `downloads/bird-sprites/v21-assets/` (게임 폴더 밖 작업 공간).

## v2.2.2 (2026-12-25) — 의성 님 새 파스텔 에셋 66장
- 제작: 백의성 님이 버드로 생성해 전달한 이미지(화이트 배경 → 가장자리 플러드필 투명화, 초록 화면 2장은 크로마키)를 무손실 WebP로 변환해 `assets/v21/`에 추가 (기존 159 + 66 = 225장).
- `tiles22/` 24 — 새 바닥 타일 6종(초원·모래·눈·황토·흙길·물) × 4변형, 64×64 무손실. 좌표 해시(2×2 블록마다 4변형 한 번씩)로 골라 깜빡임·반복 없음.
- `flora/` 15 — 풀 포기 · 덤불 · 파랑/빨강 열매 덤불 · 둥근 나무 · 소나무 · 버드나무 · 눈 둥근 나무 · 눈 소나무 · 분홍/흰 꽃 · 분홍/흰 수련 · 갈대 A/B.
- `walls22/` 9 — 모듈 돌담 7조각(가로 · 세로 · 기둥 · 코너 4방향) + 나무다리 가로/세로. 이웃을 보고 조각을 고르는 오토타일.
- `landmarks/` 11 — 나무 표지판 · 새벽 비석(닫힘/열림) · 위험도 돌기둥 · 유적 비석 · 유적 석상(켜짐/꺼짐) · 모닥불(켜짐/꺼짐) · 장승 · 나룻배.
- `rocks/` 7 — 분홍 수정 · 일반 바위 · 화산 바위 · 광맥 4색(파랑·금색·보라·민트).
- 투명 PNG 원본: `downloads/v22-flora-preview/`(5장) · `downloads/v22-flora-preview/batch2/`(37장) — 작업 공간. 변환 스크립트 `work_tmp/v22/build_v22_assets.py`.

## v2.2.3 (2026-12-25) — 새 타일 7 · 식생/울타리 6 · 4방향 정령 시트 15장 (총 253장)
- 제작: 백의성 님이 버드로 생성해 전달한 이미지(초록 화면 #00ff00 → 크로마키, 크림 배경 3×2 배치 → 테두리 정리)를 WebP로 변환해 `assets/v21/`에 추가 (기존 225 + 28 = 253장). 변환 스크립트 `work_tmp/v223/build_v223_assets.py`.
- `tiles23/` 7 (64×64 무손실) — 돌바닥 `cobble` · 잿빛 돌산 자갈 `rocky` · 잔디 얹힌 물가 절벽 `cliff_grass` · 설원 얼어붙은 강 `ice` · 화산 균열 용암 `lava` · 돌계단 `stairs_stone` + 파생 `cliff_face`(cliff_grass 에서 물 부분을 떼어 남쪽 절벽면으로 만든 것). 용암 타일 아래 걸친 AI 생성 배지 흔적은 위쪽 줄을 거울 반사해 덮음.
- `flora23/` 6 — 가을 노란 단풍나무 `tree_autumn` · 붉은 화산 나무 `tree_volcano` · 새 당산나무 `dangsan_new` · 나무 울타리 `fence_h`/`fence_v`/`fence_post`.
- `spirits4/` 15 (384×384 · 96px 칸 4×4, 160색 팔레트 무손실) — 5계열(숲 `forest` · 물 `water` · 설원 `snow` · 돌산 `rock` · 화산 `volcano`) × 3모양(동그라미 `circle` · 세모 `triangle` · 네모 `square`). 4행 = 아래·왼쪽·오른쪽·위, 4열 = 걷기 프레임. 칸마다 발밑 가운데 정렬 · 배지 영역(y≥936, x≥820) 제외.

## v2.2.4 (2026-12-25) — 차분한 자갈 · 9-slice 나무다리 · 풀포기 4종 · 새 가을 나무 (총 259장)
- 제작: 백의성 님이 버드로 생성해 전달한 이미지(베이지 자갈 바닥 1장 · 초록 화면 #00ff00 3장)를 변환해 `assets/v21/`에 반영 (기존 253 + 6 = 259장). 변환 스크립트 `work_tmp/v224/build_v224_assets.py`.
- `tiles23/rocky_calm` (64×64 무손실) — 차분한 베이지 자갈 바닥. 오른쪽 아래 'AI 생성' 배지 자리는 원본의 깨끗한 자갈·자갈돌(612,168 부근)을 14px 페더로 덮어 지움. 돌산(rock) 권역 바닥·능선과 새벽 게이트·비석을 두른 절벽 능선에 사용(잿빛 `rocky` 는 먼 설원 산줄기 652칸에 유지).
- `walls22/bridge_h_new` (253×256 아틀라스 = 9-slice) — 새 물가 나무다리. 초록 화면 제거(배지 상자 [820:,780:] 마스크). [왼쪽 기둥+끝보 54px][널판 2장 반복 단위 144px][오른쪽 끝보+기둥 55px]로 나눠 지도 폭(8·12·13칸)에 맞춰 가운데를 정수 번 반복 — 양쪽 끝 둥근 기둥이 땅에 딱 맞물린다. 다리 남쪽 물에는 부드러운 물그림자.
- `flora23/tuft_1..4` (77~87×64 무손실 · 같은 눈금) — 초록 화면 풀 시트에서 4포기 분리(3번 포기의 떠 있는 잎 조각 2개 포함). 초원·숲·길가·게이트 풀포기를 좌표 해시로 4종 중 골라 그린다(옛 `flora/grass_tuft` 는 로드 전 폴백으로 유지). 이동 판정과 무관한 배경 장식.
- `flora23/tree_autumn` 교체 (215×256 무손실) — 새 가을 나무. 둥근 나무(48px)·소나무(52px)와 어울리는 높이 48px · 같은 접지 그림자.

## v3.0 테스트 (`rpg/v3/`) — 완성 지도 10구역 + 세계 지도 (2026-12-25)
- 별도 폴더 `rpg/v3/` 의 독립 프로토타입(v2.2.4 `/rpg/index.html` 과 코드·세이브 분리). 백의성 님이 버드로 생성해 전달한 90° 탑다운 지도 10장(1536×1024) + 세계 지도 1장(1024×1024)을 사용.
- 모든 지도의 오른쪽 아래 'AI 생성' 배지를 지워 `assets/zone-<id>.webp`(1280×853 · 품질 82) · `assets/world.webp`(1024×1024 · 품질 84)로 저장. 처리: 글자 배지는 예제 기반 패치 인페인팅(town·cotton·forest·lake), 눈밭 배지는 위쪽을 세로 반사(snow), 반투명 알약 배지는 주변 바다/암반을 색조 맞춰 페더로 덮음(river·ruins·volcano·port·world·mine). 스크립트 `build_v30/tools/patch_badges.py` · `build_v30/tools/build_assets.py`.
- 주인공 걷기 시트는 v2.1 의 `hero-boy.webp` · `hero-girl.webp`(256×256 · 64px 칸 4×4)를 그대로 복사.
- 구역 데이터(`zones.js`: 스폰 · 충돌 사각형 · 열림 사각형 · 포탈 · 세계 지도 핀)는 `build_v30/tools/make_zones.py` 가 지도 그림에서 자동 생성.

## v2.2.5 (2026-12-25) — 시안 색감 적용 · 마을 화단 · 들꽃 흩뿌림 · 수양벚꽃 (총 262장)
- 제작: v3.0 시안 지도(1000032109 · 1000032120)에서 뽑은 색감을 백의성 님이 승인 → 기존 에셋을 무손실 WebP 그대로 다시 칠했다(재색칠 · 변환 스크립트 `work_tmp/v225/build_v225_assets.py`, 원본 백업 `work_tmp/v225/orig_v224/`).
- `tiles22/` 20장 재색칠 — 초원 `#c0e38c→#afd45e` · 황토 `#e5ac7e→#efd17c` · 흙길 `#d6ba93→#e6c580` · 물 `#6eb8dd→#4ab0ec` · 모래 `#f4de8c→#f4db86` (기준색 아핀 이동 + 질감 배율 — 픽셀 격자·가장자리·투명도 보존).
- `flora/` 8장 재색칠 — 둥근 나무·소나무·버드나무·덤불·열매덤불 2종은 잎(초록 픽셀만)을 짙은 초록 램프(`#22563a→#3c8048→#5ea84e→#92cc62→#b2e07a`)로, 분홍/흰 꽃 2종은 꽃잎만 새 꽃잎색으로. 줄기·외곽선·열매·받침은 그대로.
- 신규 3장 — `flora/flower_yellow`(노란 들꽃 · 흰 꽃 파생) · `flora/tree_sakura`(둥근 나무 파생) · `flora/tree_sakura_willow`(버드나무 파생 · 벚꽃 분홍 램프 `#be7094→#d88cad→#f0b2cb→#fad0e2→#ffe8f2`).
- 게임 적용(모두 배경·그림만 · 충돌·이동은 v2.2.4 그대로): 초원 타일 30%(좌표 해시)에 흰·노랑·분홍 들꽃 흩뿌림 · 당산나무(79..81, 79..81) 둘레 1칸 화단 + 수련장 한옥 발치 잔디(88·93열 76..78행, 79행 89·90·92·93열 · 문 앞 91열은 흙길 유지) · 은빛 강 나무다리 옆 버들 2그루 `(102,84)`·`(104,84)`를 수양벚꽃으로 교체.
- 경계 프린지(초원 `rgba(175,212,94,…)`)와 물가 흙둑(ochre `#d8b25e` · dirt `#d6b369` · sand `#e8c672` · grass `#a98d55`)을 새 잔디·황금 황토 팔레트에 맞춤.

## v2.3.3 (2026-12-26) — Suno BGM 5곡 · HD 한옥 건물 10동 · 붉은 당산나무 · 나루터 세트 4종 · 화산 분화구 · 대화창 초상 12명 (원본 자산 281장 유지 + v2.3.3 사본 40장 + BGM 5곡)
- **Suno BGM 5곡** — `assets/v21/bgm/{title,village,cabin,forest_ruins,river_pier}.mp3`. 백의성 님이 Suno로 만든 원곡 5개(합 18.2MB)를 ffmpeg로 44.1kHz 스테레오 96kbps joint-stereo(합 9.5MB)로 변환하고 앞뒤 무음만 다듬음(길이 119.8·171.6·176.2·204.0·119.3초). 스크립트 `work_tmp/v233/build_bgm.py`. 재생: `bgm.js`(첫 터치에 잠금 해제 · 장면마다 0.6초 크로스페이드 · 설정 🎵 토글 연동 · 수동 loop).
- **HD 한옥 건물 10동** `buildings_v233/` — 버드로 뽑은 1024×1024 초록 화면(#00ff00) 단독 건물 9장(`chiefhouse`·`hall`·`market`·`herbhut`·`mill`·`cabin`·`tavern`·`weaver`·`forge`) + 보조 초가 창고 `shed`. 우하단 'AI 생성' 배지 상자([820:,935:]~[1024,1024])를 먼저 지우고 크로마키(`key_rgb`) · 테두리 정리 → 가로 846~1021px WebP(q90, 112~225KB). 기존 `buildings/*.webp`(283~368px)는 롤백용으로 그대로 두고 `BLD_URL_OVERRIDE`로 우선 로드(실패 시 기존 폴백). 오브젝트 칸·문 위치·그리기 공식 불변.
- **붉은 단풍 금줄 당산나무** `flora_v233/dangsan_red.webp` (884×870, 94KB) — 1024×1024 초록 화면 원본을 크로마키. `flora23/dangsan_new` 레코드 주소만 `V233_ASSET_OVERRIDE`로 바꿔 마을 한가운데(79..81,79..81)에 그림(높이 98px · 밑변 −2 그대로).
- **나루터/부두 세트 4종** `harbor_v233/` — 1024×1024 2×2 시트(배지와 안 겹침)를 네 칸으로 갈라 `dock.webp`(490×307) · `boat.webp`(487×196) · `stairs.webp`(486×394) · `oars.webp`(473×267). `symbols/dock_boat` → dock · `landmarks/boat` → boat 로 주소만 교체. `harborstairs`(117,112) · `harboroars`(116,110 · 101,148)는 장식 오브젝트(충돌 없음).
- **화산 분화구** `landmarks_v233/volcano_crater.webp` (680×514, 48KB) — 초록 화면 원본 크로마키. `volcanocrater` 장식 오브젝트(17,130 · 4×4)로 불의 땅 화산 광산 입구 서쪽에 그림(충돌 변화 0).
- **대화창 상반신 초상 12명** `portraits_v233/` — 버드 3×1 시트 3장(윤나래·박민·강돌쇠 / 조남이·한이슬·송가인 / 서실비·백별하·최범수) + 주인공/촌장 3×1 시트(`downloads/v233-hero-chief-portraits-v2.png`: hero_m · hero_f · kim_jeongung). 칸 경계는 초록 틈 Viterbi DP(`seam_for`)로 나눠 이웃 잘림 없이, 배지 위(허리 y<886)에서 자르고 · 높이 640px로 정규화 · 아랫단 8.5% smoothstep 알파 페이드 · WebP(q88, 53~91KB). 대화를 여는 이름(`PORTRAIT_KEYS`/`PORTRAIT_ROLE_KEYS`)으로 찾아 한지 대화 상자 위 왼쪽/오른쪽 모서리에 세운다(`v233.js`). 주인공 초상은 캐릭터 선택 원형 틀에도 사용.
- **새 타이틀 배경** `title/title_bg_v233.webp` (1536×1024, q86, 264KB) — 백의성 님 버드 생성 일러스트. 화면을 `cover`로 채우고 우하단 'AI 생성' 배지는 종료 버튼 + 뒤 나무판(`.tbtn.exit`)이 덮는다. 타이틀 로고·버튼과 하단 조작부(십자키·SELECT/START·ABXY)는 한지+목재+매화 스타일로만 다시 칠함(히트박스·ABXY 색·라벨 그대로).
- 변환 스크립트 `work_tmp/v233/build_assets.py` · 검증 `work_tmp/v233/verify233.py` · `build_v21/tests/t_v233.js` · 미리보기 `previews/rpg-v233/`.

## v2.3.4 (2026-12-26) — Suno BGM 2곡(설원·화산 · 지형 7/7 완성) · 당산나무 앞 황동 놋단지 · 촌장 마을 창고 · 동쪽 고대 유적 아치 · 화산 숯검정 테 (원본 자산 281장 유지 + v2.3.4 사본 1장 + BGM 7곡)
- **Suno BGM 2곡** — `assets/v21/bgm/snow.mp3` (Winter's Quiet Bloom · 178.6초) · `assets/v21/bgm/volcano.mp3` (Magma Cavern Ostinato · 119.6초). v2.3.3 과 같은 ffmpeg 설정(44.1kHz 스테레오 96kbps joint-stereo · 앞뒤 무음 정리 · 합 3.58MB). 스크립트 `work_tmp/v234/build_bgm.py`. `world.js` 의 `bgmSceneFor()` — 설원(frost) → snow · 잿빛 돌산·불의 땅(rock) → volcano (전투·던전·게이트는 기존 신스 오르골 유지 — 전투 Suno 곡은 2027년 1월 교체 예정).
- **타이틀 음악 알약** `#tBtnMusic` (한지·목재, 오른쪽 위) — 자동재생이 막히면 `🔊 음악 켜기`, 재생 중이면 `🔇 음악 끄기`. `bgm.js` 에 `tryAutoplay()`(첫 조작 전 조용히 재생 시도) · `state()` 에 playing/paused/autoplay 추가 · 타이틀 시트가 열리면 알약 숨김.
- **당산나무 앞 황동 놋단지** `props_v234/bank_jar.webp` (454×584 · 무손실 WebP · 237KB) — 백의성 님 버드 생성 1024×1024 초록 화면(#00ff00) 원본(`attachments/2026-12-26/1000032246-…jpg`)을 크로마키(`key_rgb`, v2.3.3 과 같은 알고리즘). 우하단 'AI 생성' 배지(820,935..)와 잘라낸 영역([285,213,738,796])이 겹치지 않는다. 마을 (81,83) — 당산나무(79..81, 79..81) 바로 앞, 촌장 김정웅(80,82) 옆. `bankjar` 오브젝트(높이 30px · 충돌 변화 0 — 옛 항아리 자리 그대로). A → 골드 맡기기·찾기 (기존 `bank.gold` 데이터 그대로).
- **촌장 김정웅 마을 창고** — 물건 보관(`storage` · `storageMax` 그대로)을 촌장 대화 메뉴 `📦 물건 맡기기 · 찾기 (마을 창고)` 로 옮겼다. 다락방 · 광장 '신비로운 항아리' 통합 보관 · 오두막 보관함 궤짝(`homechest`) · 은행 건물 그림(`drawBankBuilding`) 제거. 세이브의 `storageMax` 를 `storage` 보다 먼저 복원하도록 고쳐 80칸 창고의 세이브가 40칸으로 잘리지 않게 했다.
- **동쪽 고대 유적 아치 4개** — `props_v232/ruin_arch_prop` 를 광장(122..133 × 74..83)에 `ruinarch` 장식으로 배치(충돌 변화 0 · 맵 문자 그대로): 북 (126,73 4×1 · hpx 46) · 서 (122,78 2×1) · 동 (132,78 2×1) · 남 (126,83 4×1) — 모두 hpx 40.
- **화산 광산 다듬기** — `v234PaintVolcanoRim()`(청크 배경)으로 불의 땅 용암 절벽(`tiles23/lava`) 가장자리에 숯검정 화산재 테 · 둥근 모서리 · 검은 화산 바위를 구워 넣었다(충돌 변화 0). `화산 던전 입구` 표지판을 용암 타일(31,131) 위에서 입구 오른쪽 황토 바닥(32,133)으로 내렸다. HD 동굴 그림(`props_v232/dungeonmouth_*`)이 뜨면 `🕳 동굴 입구` 글씨 이름표를 띄우지 않는다.
- **당산나무 정령 빛무리** — `drawTreeSpirits()` 의 네모 반짝이를 동그랗고 은은한 원형 빛무리로 바꿨다.
- 변환 스크립트 `work_tmp/v234/build_assets.py` · `build_bgm.py` · 검증 `work_tmp/v234/verify234.py` · `build_v21/tests/t_v234.js` · 미리보기 `previews/rpg-v234/`.

## v2.3.8 (2026-12-30) — 버드 아이템 아이콘 48종 · 두루마리 나무 막대 (원본 자산 281 + 48 = 329장 + ui/scroll_rod 1장)
- 제작: 백의성 님이 버드로 받아 전달한 `downloads/bird-v238/` 4장(초록 #00ff00 배경 · 우하단 'AI 생성' 배지)을 크로마키 + 초록 번짐 제거(de-spill) → 4×4 칸 분리 → 128×128 정사각형(내용 104px · 12px 여백) 무손실 WebP로 저장. 스크립트 `work_tmp/v238/build_assets.py`.
- `items/` 48종 — 시트 1(채집·재료·음식 16): mushroom root wood hardwood sap bark wheat flour dough starch wool shell sea_salt sand_glass flint pebble · 시트 2(정령·광물·모자 16): ball bead shard cube relic star_dust hex_core reson fur_hat hat_leaf hat_leather hat_iron hat_ancient hat_star hat_spirit hat_gat · 시트 3(의복·장신구·신발 16): hat_sakkat neck_bead neck_rune neck_silver neck_dragon scarf bottom_pants bottom_scale bottom_iron bottom_wind shoes_moss shoes_wind shoes_snow shoes_hike shoes_kkot shoes_gale.
- 배지 처리: 1024² 시트 3장의 우하단 4×4 칸(`pebble` · `hat_gat` · `shoes_gale`)에 같은 자리(둥근 알약 x829..998 · y937..998)로 겹쳐 있다. 알약은 20% 흰색 반투명이라 `(c−51)/0.8` 로 되돌려 아래 그림을 살리고, 불투명 흰 잉크(별 + 'AI 생성')만 템플릿 마스크로 지워 RGB·알파 인페인트했다. 새 아이콘 48장 반투명 가장자리 초록 번짐 0.
- `ui/scroll_rod.webp` (140×913) — `sheet1-gather.png`(1536×1024)의 왼쪽 두루마리 나무 막대만(배지 없음). 두루마리 시작 연출은 아직 승인 전이라 에셋만 준비.
- 게임 적용: `V21_ITEM_ICON` 에 48종 전원 매핑 → 남은 아이템 118종 100% 아이콘(글자 타일 폴백 0건). `V21_ASSET_LIST.items` 27 → 75(전체 329장). 검증 `work_tmp/v238/verify238.py` · `build_v21/tests/t_v238.js` · 미리보기 `previews/rpg-v238/`.

## v2.4.0 (2026-12-30) — 한지 두루마리 지도 · 돌산 절벽 투명 벽 수정 · 새 풀포기 (원본 자산 330장 = 기존 329 + ui/hanji_scroll_bg)
- **한지 두루마리 바탕** `ui/hanji_scroll_bg.webp` (1536×1024, q95 WebP, 251KB) — 백의성 님이 버드로 받아 전달한 `downloads/bird-v238/hanji-scroll-bg.png`의 우하단 'AI 생성' 배지를, 좌우 대칭인 좌하단 모서리를 좌우 반전해 덮어(경계 26px 페더) 배지 흔적 0px로 정리. 스크립트 `work_tmp/v240/build_hanji.py`. `V21_ASSET_LIST.ui` 에 등록.
- **새 풀포기** `flora23/tuft_1..4.webp` (44·44·49·40 × 64, 무손실 WebP) — 백의성 님이 보낸 흰 배경 풀 이미지(`attachments/2026-12-30/1000032293-…jpg`, 우하단 배지는 풀과 멀리 떨어져 크롭 밖)를 외곽 플러드필 + 밝은 가장자리 정리로 흰 배경을 완전히 제거하고, 투명 픽셀 RGB를 이웃 색으로 채워(디프린지) 흰빛 번짐을 없앤 뒤 4종(기본 · 좌우 반전 · 살짝 넓게 ×1.12 · 반전+살짝 좁게 ×0.90)으로 저장. 흰/분홍 잔여 0px · 모서리 alpha 0. 스크립트 `work_tmp/v240/build_tufts.py`.
- **돌산 절벽 투명 벽 수정** — `v22TilePick` 에서 돌산(불의 땅 제외) R 절벽 칸이 남쪽이 R 이더라도 걸을 수 있는 칸·물과 맞닿으면 절벽 그림(cliff_face → cliff_moss 벽)으로 그리게 했다. 예전에는 rocky_calm 바닥으로 그려져 절벽 덩어리 윗면·옆면이 투명 벽이었다(절벽 가장자리 51칸이 보이는 절벽으로 바뀜 · 충돌 변화 0).
- 검증 `work_tmp/v240/verify240.py` · `build_v21/tests/t_v240.js` · 미리보기 `previews/rpg-v240/`.

## v2.4.1 (2026-12-30) — 던전 5종 한지·보드게임 UI · 나무·돌 채집 전/후 4종 · 약초 말풍선 크림 채움 (원본 자산 330 → 352장 = +22)
- **나무·돌 채집 전/후 4종** `gather/{tree_before,tree_after,stone_before,stone_after}.webp` — 백의성 님이 버드로 받아 전달한 `downloads/bird-gather-v241/*.png`(1024² · 자홍 #ff00ff 배경 · 우하단 'AI 생성' 배지, 그림과 겹침 0)을 자홍 크로마키(강도 `min(r,b)-g`, t0 40 / t1 200 · 부분 알파 복원 · 번짐 despill) → 배지 영역 마스킹 → 짝끼리 같은 프레임·같은 밑변·같은 가로 중심으로 정렬해 무손실 WebP로 저장. tree 240×256 (원본 640×682 프레임 × 0.375) · stone 264×231 (528×462 × 0.5). 전/후 밑변·중심이 같아 같은 높이(벌목 44px · 채광 21px)로 그리면 점프·흔들림 0. 자홍 번짐 0px · 모서리 alpha 0. 스크립트 `work_tmp/v241/build_gather.py`.
- **던전 칸 아이콘 8종** `dgicons/{chest,rest,trap,swords,question,portal,altar,dice}.webp` — `downloads/bird-dungeon-v241/dungeon-icons-sheet.png`(4×2 · 384×512 칸 · #00ff00)을 초록 크로마키(t0 90 / t1 200) → 칸별 크롭 → 긴 변 192px로 무손실 WebP. 주사위 칸은 우하단 배지(전역 1235..1470 × 900..)를 배지 영역으로 잘라냄(주사위 그림은 y≤891 에서 끝남 · 겹침 0). 초록 번짐 0~6px(그림 속 반짝임) · 모서리 alpha 0.
- **던전별 보드 칸 블록 5종** `dgblocks/{forest,coast,snow,volcano,hub}.webp` — `dungeon-blocks-sheet.png`(3+2 · 512×512 칸 · 숲·해저·얼음 / 화산·새벽 게이트)을 같은 크로마키로 칸별 192px 무손실 WebP.
- **가로 배경 띠 5종** `dgbg/{forest,coast,snow,volcano,hub}.webp` (1024 폭 · 289~341px · WebP q88) — 버드 생성 1536×512 5장. 우하단 'AI 생성' 배지(1302..1470 × 403.. + 바깥 꼬리)와 바깥 여백을 지우려고 x≥1292 · y≥392 오른쪽 부분을 같은 줄 왼쪽(x<1292)의 거울 대칭으로 복원(배지 흔적 0px)하고, 하단 단색 여백을 크롭(새벽 게이트 494 · 숲 454 · 얼음 438 · 화산 433 · 해저 512행). 스크립트 `work_tmp/v241/build_dungeon.py`.
- **약초 말풍선 속 채움** `bubbles_v232/sprout.webp` (315×318 · 무손실 WebP) — v2.3.2 에서 흰 바탕을 걷어 낸다며 말풍선 안쪽까지 뚫리고 초록 크로마키에 잎 속이 반투명으로 먹혔던 것을, 원본 시트 `attachments/2026-12-25/1000032020-…jpg` 왼쪽 아래 칸에서 다시 따서 말풍선 속을 크림색 **#fcf9f2**(fish·axe·pickaxe 말풍선 속색과 동일)로 꽉 채우고 바깥만 투명하게 정리(잎 속 크로마 = 전부 불투명 · 외곽선 테두리 먹색 정리 · 안쪽 투명 구멍 0px). 스크립트 `work_tmp/v241/build_bubbles.py`.
- **게임 적용** — `V21_ASSET_LIST` 에 `gather`(4) · `dgicons`(8) · `dgblocks`(5) · `dgbg`(5) 등록(330 → 352장). `v21TownObjectSprite` 의 벌목 나무(woodtree)·광맥(orerock) 전/후를 새 그림으로 교체(그림이 없으면 옛 폴백). `gate.js` 던전 화면 재작성 — 캔버스 960×252(2배 · 좌표 480×126)에 테마 배경 띠 + 46×46 보드 블록 16칸 + 칸 아이콘(입구 없음 · 물음표 · 쌍검(강적 포함) · 상자 · 모닥불 · 가시 · 포탈(축복의 샘) · 제단(수호자)) + 금빛 현재 칸 테두리 + 주인공 + 마지막 주사위 칩. 무대 밖: 한지·목재 `.hwpanel` · 제목 아이콘(테마 블록)+이름 · 한지 기록 상자 · 황금 「주사위 굴리기」(주사위 아이콘) · 크림 「나가기」. 주사위/보상/전투/나가기/팝업 스택 로직 불변.
- 검증 `work_tmp/v241/verify241.py` · `live241.py` · `build_v21/tests/t_v241.js` · 미리보기 `previews/rpg-v241/`.

## v2.4.2 (2026-12-30) — 마을 대정비 · 새 버드 에셋 24종 · 전 월드 투명 절벽 0칸 (원본 목록 352장 그대로 + 추가 에셋 24장 `V242_EXTRA_ASSETS`)
- **원본**: 백의성 님이 버드로 받아 전달한 `downloads/bird-v242/{hanok-wall-sheet, village-props-sheet, fish-before, fishing-rod, fish-ripple-after, ruins-props-sheet, dawn-stele, cotton-lake-forest-sheet, harbor-snow-sheet}.png` (전부 `#00ff00` 초록 크로마키 · 우하단 'AI 생성' 배지). 초록 크로마키(t0 90 / t1 200 · 부분 알파 복원 · 초록 번짐 despill) → 칸별 크롭 → 배지 영역 마스킹(그림과 겹친 `harbor242/snow_peak` 는 밑변을 좌우 대칭으로 복원) → 긴 변 기준 무손실 WebP. 스크립트 `work_tmp/v242/build_assets.py` · 치수표 `work_tmp/v242/assets_meta.json`.
- **기와 돌담 4종** `walls242/{wall_h 340×102, wall_v 106×428, wall_post 160×296, wall_end 403×218}.webp` — `hanok-wall-sheet.png`. 마을 돌담 `stonewall`(140칸)을 이 4종으로 전면 교체(`v242.js v242WallDraw` — 가로·세로 줄을 맵 기준으로 이어 붙이고 모서리·끝에 기둥/끝 마무리 담, 그림이 없으면 예전 `walls22` 조각으로 폴백). 광장을 가로지르던 내부 세로 담은 제거.
- **마을 소품 4종** `props242/{signboard 270×228, scarecrow 244×320, stone_lantern 192×300, flowerbed 290×222}.webp` — `village-props-sheet.png`. 옛 `T`자 표지판(`sign`·`dangerpost`) → 기와 팻말 · 수련장 허수아비(`shopprop dummy`) → 새 목재/짚 허수아비 · 불 켜진 돌등(`stonelantern` 6개 · 막힘) · 들꽃 나무 화단(`planter` 10개 · 장식).
- **고대 유적 4종** `ruins242/{wall_moss 330×125, haetae 181×300, pillar 154×320, stele 171×320}.webp` — `ruins-props-sheet.png`. 유적 `statue` → 해태 석상 · `monolith` → 문양 비석 · `ruinpillar` → 원형 돌기둥 · 새 `ruinwall` → 이끼 낀 돌담(유적 북·남 가장자리 4곳).
- **새벽 게이트 새 비석** `landmarks242/dawn_stele 186×420.webp` — `dawn-stele.png` (별·달 황금 문양 기와 비석). `gatenotice` 전면 교체(게이트 열림/닫힘 같은 그림 하나).
- **들판·호수·숲 4종** `flora242/{cotton 290×231, hay 300×215, cart 300×179, lotus 290×245}.webp` — `cotton-lake-forest-sheet.png`. 목화밭 11그루(마을 동남 들판 88..94, 99..101) · 짚단 2 · 짐수레 1 · 호숫가 연꽃·부들 9곳(물 칸 위 장식).
- **항구·설원 4종** `harbor242/{fish_rack 270×239, cargo 280×210, crane 290×272, snow_peak 312×320}.webp` — `harbor-snow-sheet.png`. 남쪽 나루터 생선 건조대(102,147) · 화물 더미(99,147 · 115,112) · 부두 기중기(103,148) · 설원 절벽 능선 배경 눈 덮인 봉우리 10곳(못 가는 절벽 R 칸 위 배경).
- **낚시 3종** `fish242/{fish_before 250×174, fish_after 250×173, fishing_rod 133×420}.webp` — `fish-before.png` · `fish-ripple-after.png` · `fishing-rod.png`. `drawFishSpot` 낚시 전 물고기 → 잡은 뒤(gone) 잔물결 · 낚시 미니게임 패널 오른쪽 `#gtRod` 낚싯대 연출 · 물가 낚시터에 낚시 중이면 낚싯대를 필드 위에 함께 그림.
- **게임 적용** — 새 에셋은 기존 목록을 건드리지 않도록 `v242.js` 의 `V242_EXTRA_ASSETS`(7묶음 24장)로 따로 불러온다(`V21_ASSET_LIST` 352장 그대로). 마을 배치(정북 중앙 촌장집 · 광장 가운데 당산나무·앞 놋단지·양옆 돌등 · 좌우 대칭 9동 한옥 · 건물 둘레 잔디 `v242GardenGrassAt` · 보조 초가 창고 shed 제거 · 꼬맹이 (83,82) · 주민 문 앞 비켜 배치 · 다리 그림 높이 `vh:2` · 수양벚꽃 2그루 제거 · 노·바구니 (98,148)·나룻배 (100,149)) · 전 월드 투명 절벽 0칸(`v22TilePick` — 걸을 수 있는 칸·물과 맞닿은 절벽 R 635칸 전부 `cliff_face`/`cliff_grass` · 불의 땅 용암 90칸은 `lava` 유지) · 돌산·화산 나무 `rockdry`(`flora23/tree_volcano` + `tree_autumn`, 초원 경계 2칸 안쪽만 초록 유지) · 얼음 폭포↔강물 색·경계 보정(`v242PaintTerrain`).
- 검증 `work_tmp/v242/verify242.py` · `live242.py` · `build_v21/tests/t_v242.js` · 미리보기 `previews/rpg-v242/`.

## v2.4.3 (2026-12-31) — 심리스 바닥 타일 4종 · 바닥 장식 소품 4종 · 전투 배경 일러스트 12종 (추가 에셋 20장 `V243_EXTRA_ASSETS` + 지연 로드 `battlebg243`)
- **원본**: 백의성 님이 버드로 받아 전달한 `attachments/2026-12-30/1000032351~54` (심리스 타일 4장, 1024²) · `attachments/2026-12-30/1000032356` (소품 시트 1장, 초록 #00ff00) · `attachments/2026-12-31/1000032360~74` (전투 배경 12장, 1536×1024). 스크립트 `work_tmp/v243/build_assets.py` · 치수표 `work_tmp/v243/out/assets_meta.json`.
- **심리스 바닥 타일 4종** `tiles243/{grass 256² 38.2KB, dirt 256² 20.5KB, water 256² 28.5KB, snow 256² 12.6KB}.webp` (WebP q90) — 우하단 'AI 생성' 배지 알약을 같은 줄 왼쪽 512px 주기 결로 페더 복원(흔적 0) → 반 칸 굴려 가운데 십자 이음매를 좁은 띠 보간으로 봉합(가장자리 연속성: grass 22.8/20.9 · dirt 6.2/5.6 · water 8.5/7.8 · snow 3.0/4.2 — 맞닿은 칸 차이와 같은 수준) → 256² 다운샘플(LANCZOS + 약한 언샤프). 게임에서는 1px = 논리 1px, 16칸(256 논리 px) 주기로 이어 그려 타일 경계 없이 월드 전체가 한 장의 천처럼 이어진다(청크 16칸과 주기 일치). 매핑: grass→초원 · dirt/ochre→따뜻한 황토길(마을 마당·들판 길·화산 황토) · water→강·호수·바다 · snow→설원 눈밭·눈길.
- **바닥 장식 소품 4종** `props243/{flower_clump 96×74, pebbles 96×66, petal_pile 96×71, moss_rock 96×69}.webp` (무손실 WebP · 9~14KB) — `1000032356` 사분면 4칸(들꽃 무더기 · 길가 조약돌 세트 · 벚꽃/단풍잎 더미 · 이끼 주먹돌+숲버섯)을 초록 크로마키(t0 70 / t1 230 · 부분 알파 복원 · 초록 despill) → 배지 영역(812,918~) 제거 → 긴 변 96px 프리멀티플라이드 리샘플. 청크를 구울 때 초원 5.6%·길가 2.2% 해시 확률로 흩뿌린다 (충돌 0).
- **전투 배경 일러스트 12종** `battlebg243/{plain, water, rocky, desert, snow, volcano, ruin, forest_dungeon, ice_dungeon, sea_dungeon, volcano_dungeon, dawn_gate}.webp` (896폭 · 47~183KB · q84 · 합 1.1MB) — 우하단 모서리(340×180)를 좌하단 모서리 좌우 거울로 페더 복원(배지 흔적 0) · `volcano_dungeon` 은 아래 단색 여백을 잘라 896×523. 전투 시작 때 그 배경 한 장만 지연 로드하고, 아직 안 왔으면 기존 절차 배경(v235)으로 폴백. 전장 띠(위 논리 100px)에 바닥 시작 줄이 논리 y 76(새벽 게이트 80)에 오도록 그림별 top 값을 정해 잘라 그린다.
- **게임 적용** — `v243.js`: `V243_EXTRA_ASSETS`(tiles243·props243 8장) · `V243_BG_ASSETS` 12장 · `v243PaintMacroTile`(16칸 주기 이어 그리기) · `v243PaintGroundDecors` · `v243BattleBgKey/v243DungeonBgKey/v243PaintBattleBg`. 경계 번짐 띠(`v230PaintTerrainTrims`)는 새 타일이 있으면 단색 대신 그 지형의 텍스처를 잔물결로 잘라(clip) 이어 그리고, 모서리 둥글기·절벽 발치 블레이드·설원 번짐 색도 새 타일 색에 맞췄다. 기존 들꽃 흩뿌림은 30%→10%·풀포기 15%→8.5%로 낮춰 새 초원 타일과 겹치지 않게 했다. 들판 조우는 돌산 권역을 자리 따라 rocky/desert(남쪽 해변)/volcano(불의 땅)로, 던전 5종·새벽 게이트는 `battle.bgKey` 로 각 던전 그림을 쓴다.
- 검증 `work_tmp/v243/verify243.py` · `live243.py` · `build_v21/tests/t_v243.js` · 미리보기 `previews/rpg-v243/`.

## v2.5.0 (2026-12-31) — 탐색 지도 · 버드 수채화 룰렛 본게임 이식 · 남은 랜드마크 3종 연결
- **새 에셋 묶음 `assets/v25/` (60파일 · 888KB)** — `hotspot-demo` 에서 검증한 버드 그림을 본게임 자산 폴더로 옮겨 hotspot-demo 경로 의존을 없앴다. 내용은 그대로(재인코딩 없음, md5 동일).
  - `assets/v25/map_clean.webp` (1248×832 · 276,430B) — 새벽골 전체 탐색 지도(마을 광장·사당·당산나무·약초밭·폭포·연못·던전 입구).
  - `assets/v25/wheel/` (59파일) — 칸 그림 55장(`w_<key>_<30|45|60|75|90>.webp` · 11종 이벤트 × 5각도) + 테두리 `ring.webp` · 중심 배지 `hub.webp` · 화살표 `arrow.webp` + `manifest.json`.
- **게임 적용** — `build_v21/hotspot_mode.js`(신규): `#ovHotspot` 오버레이(mode `hotspot` · uiStack), Y 지도 `🧭 탐색 지도 · 룰렛` 버튼 · HUD `🧭 탐색` 칩으로 진입, 6개 핫스팟(마을 광장 안전 메뉴 — 만물상·촌장·숙박 회복·저장 / 나머지 5곳 버드 수채화 룰렛 → 실제 `partner.hp`·`gold`·`addItem`·`gainExp` 연동 + `saveGame()`). 75°/90° 칸의 깎인 모서리 틈은 같은 그림을 1.18배/1.34배로 뒤에 한 장 더 깔아 채운다(클립 원 밖은 테두리 아래로 숨음). 룰렛 slices 는 15° 배수·합 360°·같은 아이콘 중복 0.
- **랜드마크 3종** — v2.4.4 까지 정의만 있고 열리지 않던 `bridge`(지름길 다리) · `pier`(비밀 낚시터) · `cache`(비밀 금고)를 던전 정화(`clear_forest` → 다리, `clear_coast` → 낚시터, `clear_volcano` → 금고)로 열리게 연결(`v250CheckLandmarkTriggers`). 기존 `LANDMARKS.apply`·`openLandmark`·`openCache`·`fieldTarget` 를 그대로 쓴다.
- 검증 `build_v21/tests/t_v250.js` · `work_tmp/v250/run_tests.sh` · `work_tmp/v250/probe_reach.js`(BFS 도달성).

## v2.6.0 (2026-12-31) — 버드 8구역 통짜 배경 월드 뷰(기본 메인 화면) · 징검다리 트레일 · 거리 단계별 함정 룰렛 · 시간대 사이클
- **새 에셋 묶음 `assets/v26/` (15파일)** — 백의성 님이 버드로 받아 전달한 1536×1024 수채화 13장(구역 배경 8 · 초원 노을 1 · 밤 4) + 금빛 원 테두리 1 + 나무 명패 배너 1.
  - **구역 배경 8장** `map_{village, meadow, forest, lake, shrine, tree, snowfield, ruins}.webp` (1536×1024 · WebP q87 · 536~718KB) — 원본 `downloads/bird-hotspot-maps/*.png`(마을·유적지) 와 `attachments/2026-12-31/1000032560·1000032562~65·1000032573`(숲·호수·사당·설원·당산나무, 초원 1000032563). 우하단 'AI 생성' 알약 배지를 exemplar(Criminisi) 인페인팅으로 주변 질감(풀·눈·돌·물)으로 복원(잔여 백색 0) → 스크립트 `work_tmp/v260/criminisi.py` · `work_tmp/v260/clean_all.py`.
  - **시간대 변형 5장** `map_meadow_sunset.webp`(초원 노을 · `1000032572`) · `map_{meadow, forest, lake, tree}_night.webp`(밤 · `1000032577·1000032575·1000032574·1000032576`) — 같은 방식으로 배지 제거.
  - **`ring_gold.webp`** (435×435 RGBA · 30.6KB · `1000032405`) — 연베이지 배경을 투명 크롭, 땅 위 핫스팟의 납작하게 눕힌 금빛 타원 링(`scaleY(.42)`)과 현재 위치 마커로 사용.
  - **`plaque_banner.webp`** (877×338 RGBA · 43.2KB · `1000032404`) — 나무·달·별 명패 배너를 투명 크롭, 상단 현재 구역 이름표와 룰렛 제목 명패로 사용.
- **게임 적용** — `build_v21/v260_stage.js`(신규): `#v26Stage`(z-index 2, 픽셀 화면 위·대화/메뉴/지도/조작부 아래). 타이틀에서 '처음부터/불러오기'로 시작하면 `v26EnterStage()` 가 기본 메인 화면으로 띄운다(mode/base `stage` · uiStack). 상단 슬림 바(명패+HP/골드+가방·메뉴·도트), 시간대 배지+구역 칩 8개(마을·초원·숲·호수·사당·당산나무·설원·유적지), 3:2 비율 프레임에 배경을 채우고 그 위에 징검다리 노드(구역당 13~18개 · 지형 태그 water/grass/tree/open/ruin) · 금빛 원 장소(구역당 5~8곳) · 현재 위치 마커를 % 좌표로 얹는다.
- **랜덤 이벤트 스폰** — 마을을 뺀 7구역에서 구역에 들어오거나 룰렛을 마치면 2~4곳에 이벤트 아이콘이 뜨는데, 지형 태그 규칙(물고기=water · 약초=grass · 목재=tree · 보물/정령/음식/포션/두루마리=어울리는 태그)에 맞는 노드에만 뜬다. 아이콘 노드를 누르면 그 노드까지 징검다리를 따라 마커가 걸어가고, 선택 아이콘을 가장 큰 칸(90°/75°/60°)에 놓은 동적 룰렛이 열린다. 거리(구역 대각선 대비 0~1)에 따라 trap 칸이 30°→60°→90°로 커진다(가까운 길·안심 / 중간 거리·함정 조심 / 먼 길·함정 위험). 중복 아이콘 0 · 합 360° · 15° 배수. 결과는 실제 `partner.hp`·`gold`·`addItem`·`gainExp`·`updateHud()`·`showToast()`·`saveGame()` 에 반영하고 그 노드는 소진·리롤된다.
- **장소 동작** — 촌장댁(`chiefDialog`) · 만물상(`marketDialog`) · 당산나무(회복+저장) · 우물(HP·ST 회복+저장) · 쉼터(가득 회복 `hunger≥60`+저장) · 물레방아(`questBoard`) · 초원으로/설원으로 이동 · 구역별 룰렛(벌목·정령·채광·낚시·보물·버섯약초·고목 동굴 비밀 상자·나루터·벚나무 제단·조약돌·호수 모험·계곡 낚시·산길 모험·눈속 돌탑·얼음 낚시·빙결 보물·바위 약초·석주·유적 제단·등불·동쪽 석등·빛바랜 기둥) · 선택 시트(폐광 채굴↔얼음 던전 · 비밀 상자↔새벽숲 던전 · 사당 기도↔새벽 게이트 · 유적 아치→던전 4종) · 비석(하루 1회 EXP+고대 조각).
- **시간대 사이클** — 아침→낮→노을→밤. 마을 밖에서 룰렛/탐험을 마치고 다른 구역으로 떠날 때 한 칸 흐른다. 초원은 노을에 `map_meadow_sunset.webp`, 초원·숲·호수·당산나무는 밤에 `_night.webp` 를 띄우고, 나머지(마을·사당·설원·유적지)는 CSS 틴트 폴백.
- **기존 유지** — 도트 필드 토글(상단 '도트' 버튼 ↔ HUD '🧭 탐색' 칩), 저장 schema 13 · layout 13 불변, v2.5.0 탐색 지도(`#ovHotspot`, Y 지도 버튼) · 룰렛 자산(`assets/v25/wheel/`) 그대로 재사용, 던전 보드 원본 선명 렌더 유지.
- 검증 `build_v21/tests/t_v260.js` · `work_tmp/v260/run_tests_par.py` · 미리보기 `previews/v260/`.

## v2.6.1 (2027-01-01) — 숲·호수·설원 시간대 9장(아침·점심·저녁) · 시간대 5단계(새벽·아침·점심·저녁·밤) · 마을 화면 정리
- **원본**: 백의성 님이 버드로 받아 전달한 1536×1024 JPG 9장(`attachments/2027-01-01/1000032586~94`). 숲(아침·점심·저녁) · 호수(아침·점심·저녁) · 설원(아침·점심·저녁).
- **배지 제거**: v2.6.0 과 같은 방식 — 우하단 'AI 생성' 알약(1238,884)-(1504,984) 마스크 + 글자 검출 마스크 ∪ → Criminisi exemplar 인페인팅(patch 11 · `work_tmp/v261/criminisi.py` · `work_tmp/v261/clean9.py`) → 잔여 백색/고스트 0 확인 → WebP q87.
- **에셋 9장 (`assets/v26/`)** — 새 파일 6: `map_forest_morning.webp`(648KB) · `map_forest_sunset.webp`(582KB) · `map_lake_morning.webp`(500KB) · `map_lake_sunset.webp`(483KB) · `map_snowfield_morning.webp`(555KB) · `map_snowfield_sunset.webp`(497KB) / 교체 3: `map_forest.webp`(점심) · `map_lake.webp`(점심) · `map_snowfield.webp`(점심). 설원 밤 그림은 없어 기존 달빛 틴트 유지.
- **시간대 5단계** — `V26_TIMES` `새벽(🌄) → 아침(🌅) → 점심(☀️) → 저녁(🌇) → 밤(🌙)` · `v26ZoneSrc`/`v26ZoneHasRealTime`: 아침 `morningSrc` · 저녁 `sunsetSrc` · 밤 `nightSrc` 는 전용 그림(data-real=1), 새벽은 아침 그림(없으면 기본) + 새 푸른빛·연분홍 여명 틴트(data-real=0), 점심은 기본 그림(틴트 opacity 0). 전환은 마을/이전 구역에서 다른 구역으로 새로 나갈 때 +1, 모험을 마치고 마을로 복귀할 때 +1(중복 전진 없음, `v26Explored` 정리).
- **마을 화면 정리** — 마을(안전 구역)에서는 현재 위치 도넛 원(`#v26Marker`) · 장소 금빛 원(`.v26-ring`) · 징검다리 동그라미(`#v26Trail`)를 숨긴다(`data-safe="1"` CSS + HTML 미출력). 대신 방향키(▲▼◀▶)로 장소를 고르는 `.is-focus` 하이라이트(밝은 금빛 테두리·그림자·1.18배)를 쓰고, A(Enter/Space)로 포커스된 장소를 실행한다. 마을 출구는 `마을 밖으로` 한 곳으로 정리해 초원·설원·숲·호수 4방향 선택창으로 나간다.
- **저장** — `saveGame` 에 `stage:{zone,time}` 을 적고 `applySave` 에서 `v26RestoreStage` 로 복원(옛 저장은 마을·새벽 그대로 · schema 13/layout 13 불변).
- 검증 `build_v21/tests/t_v260.js` · `work_tmp/v261/run_tests_par.py` · 미리보기 `previews/v261/`.

## v2.6.2 (2027-01-01) — 전 8구역 시간대 13장(빈 칸 전부) · 아침·점심·저녁·밤 32장 완성
- **원본**: 백의성 님이 버드로 받아 전달한 1536×1024 JPG 13장(`attachments/2027-01-01/1000032598~611`). 마을(아침·저녁·밤) · 초원(아침) · 설원(밤) · 당산나무(아침·저녁) · 사당(아침·저녁·밤) · 유적지(아침·저녁·밤) — v2.6.1 까지 비어 있던 시간대 칸을 전부 채웠다.
- **배지 제거**: v2.6.0·v2.6.1 과 같은 방식 — 우하단 'AI 생성' 알약(1238,884)-(1504,984) 마스크 ∪ 글자 검출 마스크 → Criminisi exemplar 인페인팅(patch 11, `map_meadow_morning`·`map_tree_sunset` 은 patch 9 로 가장자리 이음매 최소 · `work_tmp/v262/criminisi.py` · `work_tmp/v262/clean13.py`) → 잔여 백색/고스트 0 확인 → WebP q87.
- **에셋 13장 (`assets/v26/` · 신규 · 합계 6,904,432B)**
  - 마을: `map_village_morning.webp` (598,946B · `1000032605`) · `map_village_sunset.webp` (551,226B · `1000032600`) · `map_village_night.webp` (445,690B · `1000032601`)
  - 초원: `map_meadow_morning.webp` (531,280B · `1000032598`)
  - 설원: `map_snowfield_night.webp` (435,308B · `1000032599`)
  - 당산나무: `map_tree_morning.webp` (569,354B · `1000032603`) · `map_tree_sunset.webp` (581,050B · `1000032602`) — 기존 `map_tree.webp` 와 구도가 조금 다르다(큰 당산나무가 화면 가운데, 마을 한옥·우물 곁 풍경).
  - 사당: `map_shrine_morning.webp` (610,848B · `1000032604`) · `map_shrine_sunset.webp` (593,204B · `1000032608`) · `map_shrine_night.webp` (459,164B · `1000032609`)
  - 유적지: `map_ruins_morning.webp` (593,618B · `1000032607`) · `map_ruins_sunset.webp` (512,800B · `1000032606`) · `map_ruins_night.webp` (421,944B · `1000032611`)
- **연결** — `V26_ZONES` 8구역 모두 `morningSrc`(아침) · `src`(점심) · `sunsetSrc`(저녁) · `nightSrc`(밤) 보유(8×4=32장). 새벽은 그대로 아침 그림 + 여명 틴트. `game_meta.js` v2.6.2.
- 검증 `build_v21/tests/t_v260.js`(구역×시간대 40케이스) · `work_tmp/v262/run_tests_par.py` · 미리보기 `previews/v262/`.

## v2.6.3 (2027-01-01) — 새 마을 5시간대(새벽·아침·점심·저녁·밤) · 마을 시설 15곳 연결 · 한옥 현판 이름표
- **원본**: 백의성 님이 버드로 받아 전달한 1536×1024 JPG 5장(새 마을 5시간대, 라벨 없는 그림) + 한옥 창살 현판 1장.
  - 새벽 `map_village_dawn.webp` ← `attachments/2027-01-01/1000032615` (보라·분홍 여명 + 불빛)
  - 아침 `map_village_morning.webp` ← `1000032617` (밝은 아침 해)
  - 점심 `map_village.webp` ← `1000032619` (맑은 한낮)
  - 저녁 `map_village_sunset.webp` ← `1000032622` (짙은 황금 노을 · 같은 날 더 진한 노을로 교체분)
  - 밤 `map_village_night.webp` ← `1000032618` (보름달 + 등불)
- **배지 제거**: 우하단 'AI 생성' 알약(1238,884)-(1504,984) ∪ 글자 검출 마스크 → Criminisi exemplar 인페인팅(patch 9 · `work_tmp/v263/crim_restricted.py` · `work_tmp/v263/clean5r.py`). 마당 허수아비가 도로에 복제되지 않도록 소스 후보를 담벽 아래 흙·풀·덤불로 제한했고, 잔여 백색/고스트 0 확인 → WebP q87.
- **에셋 6장 (`assets/v26/`)** — `map_village_dawn.webp` (394,542B) · `map_village_morning.webp` (499,306B · 교체) · `map_village.webp` (523,374B · 교체) · `map_village_sunset.webp` (497,530B · 교체) · `map_village_night.webp` (340,378B · 교체) · `sign_plate.webp` (1503×485 RGBA · 113,620B · `1000032624` 의 흰 배경을 알파로 떼고 'AI 생성' 마크를 잘라낸 한옥 창살 현판).
- 미리보기 `previews/v263/badge_before_after_5.jpg` · `previews/v263/contact_sheet_5.jpg` · `previews/v263/sign_plate_preview.jpg`.
- 검증 `build_v21/tests/t_v260.js` (21항목) · `work_tmp/v263/run_tests_par.py` · 미리보기 `previews/v263/`.

## v2.6.4 (2027-01-01) — 징검다리 동그라미·이벤트 아이콘 제거 · 마을 밖 룰렛 '?' 배지 · 빈 땅 거리 3단계 룰렛
- 길 위 징검다리 동그라미(`#v26Trail`)와 랜덤 이벤트 아이콘을 화면에서 걷어내고, 마을 밖 룰렛 장소 27곳을 물음표 배지(빨강 ? = 극단 확률 9곳 · 노랑 ? = 보통 18곳)로 통일.
- 빈 땅 탭 → 지금 선 자리에서의 거리 3단계 룰렛(5칸 미만 빈땅 · 5~10칸 노랑 · 10칸 이상 빨강), 룰렛 결과를 마치면 터치한 자리로 금빛 마커가 부드럽게 이동.
- 사당 아이콘을 (80.5,20.5)로 내려 상단 잘림을 없앴다. 새 그림 파일 없음(코드·CSS 만).

## v2.6.5 (2027-01-01) — 룰렛 모달 z-index · 다시 돌리기 제거 · 현장 좌우키 구역 전환 제거 + 마을로 돌아가기 · 흙길 발판 복원 · 채집/벌목/낚시/채광 타이밍 게이지 · 픽셀 물음표
- **원본(물음표 2장)**: 백의성 님이 전달한 1024×1024 JPG — 노랑 `attachments/2027-01-01/1000032633` · 빨강 `1000032632`.
  가짜 체크무늬 배경(밝은 회색 208 / 흰색 248 두 톤)을 성분 분석으로 검출해 알파 0 으로 지우고(외곽선 안쪽 고리 구멍까지), 우하단 'AI 생성' 마크는 타이트 크롭으로 제외. 내부 흰 하이라이트는 두 톤이 섞이지 않아 배경으로 오인되지 않게 처리(`work_tmp/v265/qfin.py`).
- **에셋 2장 (`assets/v26/`)** — `q_yellow.webp` (2,402B · 50×72 RGBA) · `q_red.webp` (2,136B · 49×72 RGBA). 배경 원 없이 스프라이트만 `drop-shadow` 로 띄우고 높이 27px×`--vs` 로 표시.
- **룰렛 모달 스태킹** — `#v26Wheel` z-index 20 · `#v26Sheet` 19 (무대 안 발판 3 · 장소 4 · 마커/포커스 6 보다 항상 위). 모달이 열린 동안 `#v26Stage[data-modal="1"]` 로 발판·장소·마커를 `visibility:hidden` 처리해 뒤 요소가 1px 도 뚫지 않는다.
- **결과 버튼 정리** — 스테이지 룰렛·v2.5.0 탐색 지도 룰렛 모두 결과 화면은 한 번만: '확인 (구역으로)' / '지도로' 하나. `다시 돌리기`(`v26AgainBtn`·`hsAgainBtn`) 제거.
- **현장 이동** — 마을 밖에서 좌우 방향키 구역 전환 제거(부트 `pressDir`), 상단에 `🏘 마을로 돌아가기` 버튼(`#v26HomeBtn`)을 두고 마을 밖에서는 구역 칩 바를 감춘다. 복귀 시 모험 후 시간대 +1 규칙 유지.
- **흙길 발판 복원** — 7구역 발판 좌표를 새 배경 그림의 흙길에 맞춰 다시 재고(구역당 9~10개, 이웃 간 5.2~11.2%, 장소와 4.0% 이상), 납작한 반투명 돌(`.v26-stone`, scaleY .68 · 따뜻한 돌/한지 톤 · 아래 그림자 · 저녁/밤 톤 다운)로 표시. 마을은 숨김 유지, 발판 탭은 룰렛 없이 걸어가기.
- **채집 게이지** — 룰렛에서 약초·목재·물고기·광석이 나오면 아이템을 바로 주지 않고 `gatherTimingBegin`(v2.2.7 한지 패널 타이밍 게이지)을 띄운다. 확인 버튼 → 게이지 → 성공 1개·대성공 2개·실패 0개. 룰렛 자리 자체가 도구 역할을 하므로 게이지에는 도구 요구를 걸지 않는다(`skipTool`).
- 검증 `build_v21/tests/t_v260.js`(27항목) · `work_tmp/v265/run_tests_par.py` · 미리보기 `previews/v265/`.

## v2.7.0 (2027-01-02) — 수채화 90장(실내 11×5 · 야외 이벤트 5×5 · 던전 5×2) · NPC 초상화 8명 · 대화/선택지 UI 틀 4종 · 상점 전용 파츠 · 전체 화면 대화 스킨(A안) · 한지 상점 창 · 하단 패드 숨김 · 맵 이름 우상단
- **원본 배경 90장**: `attachments/2027-01-01/1000032636~1000032749` 1536×1024 JPG — 마을 시설 실내 11곳 × 5시간대(새벽·아침·점심·저녁·밤) = 55장, 야외 이벤트 5곳 × 5시간대 = 25장, 던전 5종 × 입구/내부 = 10장.
  시간대 매핑은 평균 RGB·하늘 밝기 통계와 5장 나란히 시각 검수로 다시 확인해 교정(옷방 dawn/morning·밤, 병영 5장, 약초밭 5장, 산길 5장, 해저·용암 던전 입구/내부 — 초기 목록과 순서가 다름). 우하단 'AI 생성' 알약(1238,884)-(1504,984)을 Criminisi exemplar(patch 11 · margin 140)로 인페인팅하고 1536×1024 WebP(q85 · method 6)로 저장 (`work_tmp/v270/build_bg.py`).
- **에셋 배경 90장 (`assets/v27/`)** — `int_<loc>_<time>.webp` 55장(방앗간·만물상·대장간·약방·옷방·주막·수련장·촌장댁·서당·병영·약초밭) · `ev_<site>_<time>.webp` 25장(숲 이정표 꽃길·숲 속 오솔길·초원 들꽃 흙길·산길·사당 오름길·사당 앞마당) · `dg_<id>_<entrance|inside>.webp` 10장(새벽숲·얼음·해저·용암·새벽 게이트). 총 32.5MB.
- **NPC 초상화 9명 전원 (`assets/v27/portraits/`)**: 초록 크로마키(#00FF00) 8명 — `attachments/2027-01-02/1000032777·2780·2781·2782·2783·2784·2785·2787`(언믹스 알파·디스필·크롭, 우하단 마크 인페인트, 높이 640 RGBA WebP + 아래 9% 페이드 · `work_tmp/v270/build_ui_assets.py`) + 촌장 김정웅 `1000032789`는 세이지 그린(110,143,87) 단색 배경을 네 귀퉁이 색 샘플 → 테두리 flood-fill + 색거리 기반 부드러운 알파·언믹스로 제거(`work_tmp/v270/build_kim.py`).
  배역 — 김정웅(2789, 촌장) · 윤나래(2777) · 강돌쇠(2780) · 조남이(2781) · 한이슬(2782) · 송가인(2783) · 서실비(2784) · 백별하(2785, 서당 훈장) · 최범수(2787, 수련장·병영 경비대장). 시선 방향은 눈동자 확인: 오른쪽을 봄 = 김정웅·조남이·윤나래·송가인·서실비·백별하 / 왼쪽을 봄 = 강돌쇠·한이슬·최범수.
- **대화·선택지 UI 틀 4파츠 (`assets/v27/ui/`)**: 이름표 탭(`nameplate.webp` ← 1000032760) · 빈 한지 대사창(`box_dialog.webp` ← 1000032759) · 선택지 버튼 기본/강조(`choice_btn.webp` / `choice_btn_on.webp` ← 1000032761 위/아래).
- **상점 전용 파츠 6종 (`assets/v27/ui/`)**: 품목 행 기본/선택(`row_item.webp` / `row_item_on.webp` ← 1000032764) · 세로 한지 프레임(`shop_frame.webp` ← 1000032763) · 비활성/활성 탭(`tab_off.webp` / `tab_on.webp`) · 수량 바(`qty_bar.webp`) · 구매 버튼(`btn_brown.webp`) · 닫기 버튼(`btn_close.webp`) ← 1000032765.
- 코드 `build_v21/v27_scene.js`(신규) · `v260_stage.js` · `reuse_dialog.js` · `v233.js` · `ui.js` · `gate.js` · `reuse_bag.js` · `title.js` · `boot.js` · `shell_head.html` · `game_meta.js`.
- 검증 `build_v21/tests/t_v270.js`(42항목) · `work_tmp/v270/run_tests_par.py` · 미리보기 `previews/v270/`.

## v2.7.1 (2027-01-02) — 촌장댁 의뢰 게시판 · 새 수채화 타이틀 · 인게임 테두리/시계/메뉴
- **원본**: `attachments/2027-01-02/` 의뢰 아이콘 5(`1000032802·2803·2804·2807·2808`) · 난이도 한지 3(`1000032801·2799·2800`) · 나무 게시판/한옥 프레임/배너 6(`2812·2814·2809·2813·2810·2811`) · 기와 상세 창(`2791`) · 타이틀 세트 16(`2835~2849·2854·2855`) · 인게임 나무 테두리(`2858`) · 시계 프레임(`2871`) · 메뉴 버튼(`2872`) · 숫자 0~9(`2873`) · 한지 메뉴 6버튼(`2863` — '불러오지' 오타를 '돌아가기'의 '기' 글자로 패치해 '불러오기'로 교정).
- **에셋**: `assets/v27/quest/` 15 · `assets/v27/title/` 22(타이틀 16 + `menu_*` 6) · `assets/v27/ui/` 13(`game_border` · `clock_frame` · `btn_menu` · `digit_0~9`). 모두 배경/크로마키 제거 + 'AI 생성' 마크 제거 + WebP 변환 (`work_tmp/v271/extract.py` · `extract_title.py` · `fix_menu.py` · `extract_hud.py`).
- 검증 `build_v21/tests/t_v271.js`(62항목) · `work_tmp/v271/run_tests_par.py` · 미리보기 `previews/v271/` 14장 · `rpg/manifest.json` · `rpg/preview-frame.html`.
