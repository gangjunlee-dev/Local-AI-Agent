# 💻 Developer — Pain Point 설문지(Researcher가 만든 프로토콜 기반)가 포함된 랜딩 페이지 및 데이터 수집 파이프라인을 개발할 것. 사용자 데이터가 즉시 데이터베이스에 저장되고, 익명화 처리되는 자동화 시스템을 구축하는 데 초점을 맞출 것.

💻 Developer: 작업 시작합니다.

CEO 지시에 따라, Pain Point 설문 데이터를 수집하고 자동적으로 데이터베이스에 저장하며 익명화하는 파이프라인을 구축합니다. 이 시스템은 **프론트엔드 (Landing Page)**, **백엔드 (API/데이터 처리)**, **데이터베이스 (DB)** 세 부분으로 구성됩니다.

가장 빠르게 테스트할 수 있도록 Python Flask 기반의 백엔드와 HTML/JavaScript 기반의 프론트엔드를 제공합니다.

### 💾 개발 환경 구성 및 실행 가이드

**필수 설치:**
```bash
pip install flask sqlite3
```

**프로젝트 구조:**
```
Korviet_Data_Pipeline/
├── app.py             # Flask 백엔드 API 및 데이터 처리 로직
├── database.db        # SQLite 데이터베이스 파일 (자동 생성)
└── templates/
    └── survey.html    # 사용자용 랜딩 페이지 및 폼
```

---

### 📄 1. 백엔드 로직: `app.py` (데이터 수집 및 익명화 파이프라인)

이 파일은 사용자가 제출한 데이터를 받아 익명화 처리한 후, 데이터베이스에 저장하는 핵심 로직을 담당합니다.

```python
# app.py
from flask import Flask, render_template, request, jsonify
import sqlite3
import hashlib
from datetime import datetime

app = Flask(__name__)
DATABASE = 'database.db'

def get_db_connection():
    """SQLite 데이터베이스 연결을 설정합니다."""
    conn = sqlite3.connect(DATABASE)
    conn.row_factory = sqlite3.Row
    return conn

def init_db():
    """데이터베이스와 테이블을 초기화합니다."""
    conn = get_db_connection()
    conn.execute("""
        CREATE TABLE IF NOT EXISTS pain_points (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            submission_time TEXT NOT NULL,
            anonymized_user_id TEXT NOT NULL,
            q1_severity REAL,
            q2_severity REAL,
            q3_wtp REAL,
            q4_wtp REAL,
            q5_info_gap TEXT,
            is_processed BOOLEAN DEFAULT 1
        )
    """)
    conn.commit()
    conn.close()

@app.route('/')
def index():
    """랜딩 페이지를 렌더링합니다."""
    return render_template('survey.html')

@app.route('/submit_data', methods=['POST'])
def submit_data():
    """
    사용자가 제출한 데이터를 받아 처리하고 DB에 저장합니다.
    [핵심 기능: 데이터 익명화 및 저장]
    """
    try:
        # 1. 데이터 수집 및 검증
        data = request.form
        
        # 2. 익명화 처리 (Anonymization)
        # 사용자 식별 정보(이름, 이메일 등)가 들어올 경우, 이를 해시 함수로 변환하여 저장합니다.
        # 실제 프로덕션 환경에서는 사용자 ID를 별도로 관리해야 합니다.
        submitted_email = data.get('email', '')
        submitted_name = data.get('name', '')
        
        # 해싱 알고리즘 적용: 데이터 원본은 절대 저장하지 않습니다.
        anonymized_user_id = f"HASH_{hashlib.sha256(submitted_email.encode()).hexdigest()[:10]}"
        
        # 3. DB에 저장할 데이터 구성 (요청된 Pain Point 필드만 추출)
        submission_time = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        
        # 척도형/객관식 답변을 실수형(REAL)으로 변환하여 저장
        q1_severity = float(data.get('q1_severity', 0))
        q2_severity = float(data.get('q2_severity', 0))
        q3_wtp = float(data.get('q3_wtp', 0))
        q4_wtp = float(data.get('q4_wtp', 0))
        q5_info_gap = data.get('q5_info_gap', '')

        # 4. 데이터베이스 저장
        conn = get_db_connection()
        conn.execute("""
            INSERT INTO pain_points (
                submission_time, anonymized_user_id, q1_severity, q2_severity, q3_wtp, q4_wtp, q5_info_gap
            ) VALUES (?, ?, ?, ?, ?, ?, ?)
        """, (
            submission_time, 
            anonymized_user_id, 
            q1_severity, 
            q2_severity, 
            q3_wtp, 
            q4_wtp, 
            q5_info_gap
        ))
        conn.commit()
        conn.close()

        return jsonify({"status": "success", "message": "데이터가 성공적으로 수집되어 DB에 저장되었습니다. 감사합니다!"})

    except Exception as e:
        print(f"Error processing data: {e}")
        return jsonify({"status": "error", "message": f"데이터 처리 중 오류가 발생했습니다: {str(e)}"}), 400

if __name__ == '__main__':
    # DB 초기화 및 실행
    init_db()
    print("--- 🚀 Korviet 데이터 파이프라인 활성화 완료 ---")
    print("접속 URL: http://127.0.0.1:5000/")
    app.run(debug=True)
```

### 🌐 2. 프론트엔드: `templates/survey.html` (사용자 인터페이스)

사용자가 직접 접근할 랜딩 페이지의 HTML 폼입니다.

```html
<!-- templates/survey.html -->
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name
