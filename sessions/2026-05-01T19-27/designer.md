# 🎨 Designer — 이번 24시간 스프린트에서 필요한 모든 비주얼 에셋을 기획합니다. (1) 모바일 Funnel의 성공적인 UI/UX 가이드라인, (2) 모든 채널(유튜브, 인스타, 블로그)에 통일성 있게 적용할 'Korviet' 브랜드 톤의 배너 및 그래픽 팩, (3) '시스템 사고'를 시각화하는 인포그래픽 요소를 3가지 이상 제작합니다.

🎨 Designer: 작업 시작합니다.

CEO님의 지시에 따라, Korviet의 성공적인 MVP 론칭 및 지속적인 콘텐츠 확산을 위한 **'Korviet Visual Design System (K-VDS)'**를 구축합니다. 이 시스템은 모든 에셋의 일관성을 보장하며, 브랜드 톤인 '데이터 기반의 신뢰성'과 '체계적 사고방식'을 시각화하는 데 초점을 맞춥니다.

---

## 📐 I. Korviet Brand Visual System (K-VDS) 정의

### 1. 컬러 팔레트 (Color Palette)
| 역할 | 명칭 | HEX 코드 | RGB | 사용 원칙 |
| :--- | :--- | :--- | :--- | :--- |
| **Primary** | Kor-Blue (핵심 신뢰) | `#004D99` | (0, 77, 153) | 헤더, 주요 버튼 배경, 로고. (신뢰성) |
| **Secondary** | Accent-Gold (행동 유도) | `#FFC72C` | (255, 199, 44) | CTA 버튼, 강조 포인트, 핵심 데이터 수치. (주의 집중) |
| **Neutral 1** | Deep Grey (배경/텍스트) | `#222222` | (34, 34, 34) | 본문 텍스트, 제목. (가독성 최상) |
| **Neutral 2** | Light Grey (보조) | `#F0F2F5` | (240, 242, 245) | 배경 분리, 카드 배경. (여백 강조) |
| **Success** | Green (긍정 피드백) | `#4CAF50` | (76, 175, 80) | 데이터 제출 성공, 완료 상태. |

### 2. 타이포그래피 시스템 (Typography System)
*   **메인 폰트:** Pretendard (산세리프 계열, 웹 최적화)
    *   *이유:* 가독성이 높고, 모바일 및 데스크톱 환경 모두에서 구조적인 느낌을 잘 살립니다.
*   **폰트 계층 구조 (Hierarchy):**
    *   **H1 (메인 제목):** Pretendard Bold, 32px, Line Height 1.2
    *   **H2 (섹션 제목):** Pretendard SemiBold, 24px, Line Height 1.3
    *   **Body Text (본문):** Pretendard Regular, 16px, Line Height 1.6 (가장 중요)
    *   **Caption (보조 텍스트):** Pretendard Regular, 12px, Line Height 1.4

### 3. 디자인 요소 및 컴포넌트 가이드 (Component Guide)
*   **그리드 시스템:** 12-Column Grid (반응형 웹 기준). 모든 요소는 48px 또는 24px의 배수로 정렬되어야 합니다.
*   **모서리(Border Radius):** 6px (모든 카드, 버튼, 폼 요소에 적용하여 부드러운 '시스템' 느낌을 부여합니다.)
*   **아이콘:** Feather Icons 또는 Line-based SVG 사용. (지적이고 간결한 느낌 유지)

---

## 📱 II. 모바일 Funnel UI/UX 가이드라인 (Pain Point Collector)

**목표:** 사용자가 '데이터를 제공하는 지적 활동'에 참여한다는 느낌을 받게 설계.

### 1. 레이아웃 및 플로우
*   **전체 구조:** Single-Page Scroll Funnel (단일 페이지 스크롤 형태).
*   **단계 구분:** '1/5 Step'과 같은 명확한 단계 표시와 함께, 섹션마다 배경색을 `Light Grey (#F0F2F5)`로 변경하여 흐름을 시각화합니다.
*   **핵심 컴포넌트:**
    *   **Progress Bar:** 상단에 `Kor-Blue`로 채워지는 진행률 바를 배치합니다.
    *   **Input Field:** `border: 1px solid #CCCCCC; border-radius: 6px;`를 기본으로 하며, 포커스 시 `border-color: #004D99;`로 변경됩니다.
    *   **Question Card:** 각 질문을 독립적인 '데이터 블록'처럼 보이게 디자인합니다. (제목 + 설명 + 입력창)

### 2. 액션 버튼 (CTA Button)
*   **스타일:** Primary Button (`Kor-Blue` 배경, `White` 텍스트, 6px Radius).
*   **상태 변화:**
    *   *Disabled:* 배경색을 `#AAAAAA`로 변경하고, 커서 포인터(Pointer)를 비활성화합니다.
    *   *Hover:* 배경색을 `#0066CC`로 미묘하게 어둡게 변경합니다.
    
