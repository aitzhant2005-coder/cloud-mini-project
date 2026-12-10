# Cloud Mini Project — Тапсырмалар тізімі

Шағын Flask веб-қосымшасы. Пайдаланушыға тапсырмалар қосу, орындалды деп белгілеу және жою мүмкіндігін береді.

## Технологиялар

- Python 3 + Flask
- Jinja2 шаблондары
- Gunicorn (өндірістік орта)
- Render (PaaS орналастыру)

## Жергілікті іске қосу

```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Браузерде ашыңыз: http://127.0.0.1:5000

## Орналастыру (Render)

1. Build Command: `pip install -r requirements.txt`
2. Start Command: `gunicorn app:app`

## Автор

Зертханалық жұмыс №15 — Бұлтты есептеулер
