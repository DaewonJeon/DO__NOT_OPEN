# DO__NOT_OPEN

🚫 Git에 올리지 말아야 할 파일 목록 (Best Practice)카테고리이유예시 

파일명/패턴🔑 보안 및 설정비밀번호, API 키 등 민감한 정보 포함.env, local_settings.py, secrets.json, *.key

⚙️ 가상 환경/의존성용량이 크고 시스템 간 호환성 문제 발생venv/, env/, .venv/, node_modules/

📦 런타임/캐시자동으로 생성되는 임시/컴파일 파일__pycache__/, *.pyc, *.o, build/, dist/

💾 데이터베이스/로그대용량 데이터, 로컬에서만 필요한 파일db.sqlite3, *.log, media/, staticfiles/

🖥️ IDE 및 OS 잡파일개인 설정이나 운영체제가 생성하는 불필요 파일.vscode/, .idea/, .DS_Store, Thumbs.db, *.swp

<가장 중요한 3가지:.env / local_settings.py (비밀키)venv/ db.sqlite3 (로컬 데이터베이스)>

---
## <Django 프로젝트 처음 클론 후 실행 순서 >

python -m venv venv

venv\Scripts\activate     # 또는 source venv/bin/activate

pip install -r requirements.txt

python manage.py migrate

python manage.py createsuperuser

python manage.py runserver
