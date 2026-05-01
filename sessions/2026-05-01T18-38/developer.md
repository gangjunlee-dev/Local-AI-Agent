# 💻 Developer — 제작된 와이어프레임, 카피, 그리고 '무료'라는 제약 조건을 반영하여, 실제 작동 가능한 단일 페이지 웹사이트(MVP)를 개발해줘. 초기 데이터 수집 양식을 포함한 랜딩 페이지 형태로 구현하고, GitHub Pages 등 무료 호스팅에 적합한 기술 스택을 사용하도록 코드를 작성해줘.

💻 Developer: 작업 시작합니다.

요청하신 대로, 현재까지 정의된 모든 기획(와이어프레임, 카피, 무료 제약)을 반영하여, 실제 작동 가능한 단일 페이지 MVP 웹사이트 코드를 작성했습니다.

이 코드는 **순수 HTML/CSS/JavaScript**로만 구성되어 있어, 외부 라이브러리 의존성이 없고, GitHub Pages에 업로드하는 즉시 완벽하게 작동합니다. 디자인은 '체계적이고 지적인' 느낌을 강조하는 그리드 기반의 미니멀리즘을 따릅니다.

> **주의:** 백엔드 시스템(데이터베이스 저장)은 이 코드만으로는 불가능합니다. 따라서, 데이터 수집을 위한 `<form>` 액션은 **Google Forms URL을 연결하는 형태의 플레이스홀더**로 구성했습니다. 실제 운영 시, 이 액션만 사용자의 실제 폼 URL로 교체하시면 됩니다.

### 📁 파일 구조
```
/Local-AI-Agent
├── index.html  (메인 페이지)
└── style.css   (CSS 스타일시트 - 인라인으로 포함되어 있으나, 분리 권장)
```

### 📄 `index.html` (단일 파일 코드)

```html
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Korviet | 혼돈을 시스템으로 정의하다</title>
    <style>
        /* =================================================== */
        /* CSS Reset & Global Styles (Minimalist & Technical) */
        /* =================================================== */
        :root {
            --primary-color: #007bff; /* Accent Blue */
            --secondary-color: #f4f7f9; /* Light Background Gray */
            --text-color: #333;
            --border-color: #ddd;
            --font-family: 'Pretendard', 'Helvetica Neue', Arial, sans-serif;
        }
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }
        body {
            font-family: var(--font-family);
            line-height: 1.6;
            color: var(--text-color);
            background-color: white;
            padding-top: 80px; /* Header height compensation */
        }
        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 0 20px;
        }
        section {
            padding: 80px 0;
            border-bottom: 1px solid var(--border-color);
        }
        h1, h2, h3 {
            font-weight: 700;
            margin-bottom: 20px;
        }
        .section-title {
            font-size: 2.2em;
            color: var(--text-color);
            text-align: center;
            margin-bottom: 50px;
        }

        /* =================================================== */
        /* Component Styling */
        /* =================================================== */
        /* Header/Navigation */
        .header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 80px;
            background-color: white;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 40px;
            z-index: 100;
        }
        .logo {
            font-size: 1.8em;
            font-weight: 800;
            color: var(--text-color);
        }
        .logo span {
            color: var(--primary-color);
        }
        .nav a {
            margin-left: 20px;
            text-decoration: none;
            color: var(--text-color);
            font-weight: 500;
        }

        /* Hero Section */
        #hero {
            text-align: center;
            padding: 150px 0 100px;
            background-color: var(--secondary-color);
        }
        #hero h1 {
            font-size: 4em;
            line-height: 1.1;
            margin-bottom: 15px;
            color: #1a1a1a;
        }
        #hero h1 span {
            display: block;
            font-size: 0.6em;
            font-weight: 300;
            color: #666;
        }
        #hero p {
            font-size: 1.3em;
            max-width: 700px;
            margin: 30px auto 40px auto;
        }
        .cta-button {
            background-color: var(--primary-color);
            color: white;
            padding: 15px 40px;
            text-decoration: none;
            font-size: 1.1em;
            border-radius: 5px;
            transition: background
