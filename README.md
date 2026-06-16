# ЗээлАнализ — Дансны хуулга шинжилгээний систем

ББСБ болон финтек компанид зориулсан AI-д суурилсан дансны хуулга шинжилгээний вэб систем.

## Системийн бүтэц

```
loan-analyzer/
├── backend/          # Python FastAPI
│   ├── main.py       # API endpoint-ууд
│   └── requirements.txt
└── frontend/         # React + Vite
    ├── src/
    │   ├── App.jsx
    │   ├── pages/
    │   │   ├── UploadPage.jsx   # Файл оруулах хуудас
    │   │   └── ResultPage.jsx   # Шинжилгээний үр дүн
    └── package.json
```

## Суулгах заавар

### 1. Backend (Python)

```bash
cd backend

# Virtual environment үүсгэх
python -m venv venv
source venv/bin/activate        # Mac/Linux
# эсвэл
venv\Scripts\activate           # Windows

# Хамаарлуудыг суулгах
pip install -r requirements.txt

# Anthropic API түлхүүр тохируулах
export ANTHROPIC_API_KEY="your-api-key-here"   # Mac/Linux
# эсвэл
set ANTHROPIC_API_KEY=your-api-key-here        # Windows

# Серверийг ажиллуулах
uvicorn main:app --reload --port 8000
```

### 2. Frontend (React)

```bash
cd frontend

# Хамаарлуудыг суулгах
npm install

# Хөгжүүлэлтийн серверийг ажиллуулах
npm run dev
```

### 3. Нээх

Хөтөч дээр: **http://localhost:3000**

---

## API түлхүүр авах

1. https://console.anthropic.com бүртгүүлэх
2. API Keys → Create Key
3. Түлхүүрийг `ANTHROPIC_API_KEY` environment variable-д тохируулах

---

## Боломжууд

- ✅ PDF дансны хуулга уншина
- ✅ Excel (.xlsx/.xls) дансны хуулга уншина
- ✅ CSV файл уншина
- ✅ Орлого, зарлага ангилна
- ✅ Зээлийн зөвлөмж гаргана (ЗӨВШӨӨРӨХ / БОЛГООМЖТОЙ / ТАТГАЛЗАХ)
- ✅ DTI (Debt-to-Income) харьцаа тооцооно
- ✅ Эрсдэлийн үзүүлэлт гаргана
- ✅ Монгол хэлээр дүгнэлт бичнэ

## Аюулгүй байдал

- Файл нь зөвхөн таны серверт боловсруулагдана
- Гуравдагч этгээдэд дамжуулагдахгүй
- Anthropic API-д зөвхөн файлын текст илгээгдэнэ

## Цаашид нэмж болох боломжууд

- [ ] Хэрэглэгчийн нэвтрэлт (login)
- [ ] Шинжилгээний түүх хадгалах (PostgreSQL)
- [ ] PDF тайлан татах
- [ ] Олон хэрэглэгчийн эрх (admin / analyst)
- [ ] Хаан банк, Голомт банкны форматад тусгайлан тохируулах
