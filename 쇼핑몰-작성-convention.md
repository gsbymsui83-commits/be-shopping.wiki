Welcome to the be-shopping wiki!
GitHub Wiki는 팀원들이 프로젝트의 구조와 규칙을 한눈에 파악할 수 있게 돕는 중요한 도구입니다. 쇼핑몰 프로젝트는 상품 데이터 관리, 장바구니 로직, 결제 프로세스 등 복잡한 요소가 많으므로 다음과 같은 목차로 구성하는 것이 좋습니다.

📂 쇼핑몰 프로젝트 GitHub Wiki 목차 구성
1. Home (프로젝트 개요)
가장 먼저 보이는 대문 페이지입니다.

프로젝트 이름 및 한 줄 소개: (예: 커피 원두 및 굿즈 판매 쇼핑몰)

핵심 기능: 상품 목록, 상세 페이지, 장바구니, 주문/결제 프로세스, 로그인/회원가입 등.

기술 스택: HTML5, CSS3, JavaScript (Vanilla JS 또는 특정 라이브러리).

2. Coding Convention (협업 규칙)
팀원 간 코드 스타일을 맞추는 필수 페이지입니다.

Naming Convention: * CSS: BEM 방식 (예: .cart-list__item--active)

JS: camelCase (예: addToCart)

Git Rules: 커밋 메시지 컨벤션 (예: feat:, fix:, docs:) 및 브랜치 전략.

3. Directory Structure (폴더 구조)
파일 위치를 정의하여 혼선을 방지합니다.

Plaintext

project-root/
├── assets/          # 이미지, 폰트, 아이콘
├── css/             # 스타일시트 (reset, common, layout, pages)
├── js/              # 스크립트 (api, utils, pages)
├── data/            # 상품 정보 등 (JSON 파일)
└── pages/           # 서브 페이지 (product-detail, cart, login)
4. UI/UX Design Guide
쇼핑몰의 브랜드 이미지를 일관되게 유지하기 위한 가이드입니다.

Color Palette: 메인 컬러, 포인트 컬러, 텍스트 컬러 (Hex 코드).

Typography: 사용 폰트 및 제목/본문 크기 가이드.

Design Tool: 피그마(Figma) 또는 디자인 시안 공유 링크.

5. Data Schema (데이터 구조)
상품 정보가 어떤 형태로 관리되는지 정의합니다. (JavaScript 객체나 JSON 형태)

Product Object 예시:

id: 상품 고유 번호

name: 상품명

price: 가격

category: 카테고리

stock: 재고 수량

6. Functional Specification (기능 명세)
각 페이지별 주요 로직을 설명합니다.

장바구니: 로컬 스토리지(LocalStorage)를 활용한 상품 저장 및 수량 변경 로직.

필터링/검색: 상품 카테고리별 필터링 및 이름 검색 기능 구현 방식.

결제: 주문서 작성 및 결제 완료 시뮬레이션 과정.

7. Deployment (배포 가이드)
배포 방법 (예: GitHub Pages, Netlify 등).

최종 배포 URL 링크.

💡 작성 팁
Sidebar(사이드바) 활용: Wiki 관리 페이지에서 _Sidebar를 생성해 위 목차들을 링크로 걸어두면 클릭 한 번으로 이동할 수 있어 매우 편리합니다.

체크리스트 활용: 기능 구현 현황을 Wiki에 체크리스트(- [ ])로 만들어 두면 전체 팀원이 진행 상황을 공유하기 좋습니다.

코드 스니펫: 공통으로 자주 쓰이는 함수(예: 천 단위 콤마 찍기 toLocaleString) 등은 Wiki에 미리 적어두고 공유하세요.