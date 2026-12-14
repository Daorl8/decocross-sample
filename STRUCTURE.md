# STRUCTURE — design-decocross-sample (데코크로스디자인 DECO x design)

> 배포 주소(예정): https://design-decocross-sample.lgt3232.workers.dev/ · 레포 Daorl8/design-decocross-sample(**비공개**) · v0.1.0

## 파일
| 파일 | 역할 | 배포 |
|---|---|---|
| index.html | 단일 페이지(뼈대 sample_base + CSS · JS 인라인) · 「Gallery White」 | ✅ |
| dc-hero.webp · dc-hero-m.webp | 히어로 사진 PC 1440×960 · 모바일 720×900(652662300 거실) | ✅ |
| dc-w01~w13.webp | 시공 사례 갤러리 · 화면 폭 1440×960(w01 · 02 · 05 · 08 · 11) + 두 장 묶음 720×900(나머지) | ✅ |
| dc-p1.webp · dc-p2.webp | 진행 방식 판 사진 1440×960(현장 · 목재) | ✅ |
| dc-logo.png · dc-logo-w.png | 프로필 로고 투명 PNG 560×146(밝은 바탕용 · 어두운 바탕용) | ✅ |
| dc-pretendard.woff2 | Pretendard 300–700 서브셋(화면 글자 + ASCII) | ✅ |
| dc-archivo.woff2 | Archivo wght 300–600 · wdth 100–125 ASCII + 기호 서브셋 | ✅ |
| og-dc.jpg | 공유 이미지 1200×630(히어로 사진 + 흰 로고) | ✅ |
| favicon-dc.png | 아이콘 180×180(로고 D) | ✅ |
| wrangler.toml | name = design-decocross-sample | 설정 |
| .assetsignore | 뼈대 assetsignore.txt 그대로 | 설정 |
| CHANGELOG.md · STRUCTURE.md | 문서(배포 제외) | ❌ |
| img/ | 사장님 원본 이미지 · _원문.md (배포 제외) | ❌ |

## 페이지 구조
헤더(sticky 흰색 · 로고 · 메뉴 6 · 견적 문의 / 900 미만 로고 + 견적 문의 + 한글 섹션 링크 줄) → 히어로(화면 가득 사진 + 아래 그라데이션 · Since 1994 · h1 「DECO x design 데코크로스디자인」 · 집의 온도를 디자인합니다 · 견적문의 / 시공 사례 보기) → #about(소개 2문단 + 숫자 4칸) → #works(갤러리 13장 크게 + 최근 블로그 시공 사례 10줄 + 블로그 · 오늘의집 버튼) → #process(어두운 판 · 우리는 다릅니다 · 5단계 · 현장 · 목재 사진) → #design(디자인 소개 + 후기 3줄 + 오늘의집) → #trust(약속 4줄 · 잘하는 분야 5) → #video(유튜브 임베드 + 채널) → #links(링크트리 6개 전부) → #branches(부천 상동점 · 인천 계양점 각 주소 · 찾아가는 길 · 영업시간 · 전화 · 지도) → 마무리(어두운 판 · 견적문의) → 푸터(사업자 정보 · 지점 전화) → 모바일 하단 바(견적 문의 · 상동점 전화 · 계양점 전화)

## 토큰
흰 #FFFFFF · 판 #F2F2F2 · 먹 #151515 · 본문 #3A3A3A · 연한 #5C5C5C · 선 #DCDCDC · 어두운 판 #1B1B1B · 탄 #C0AD95(로고 「DECO」 · 선 · 점만) · 모서리 2px · --head PC 76 / 모바일 104
