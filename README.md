# 📝 Daily Reflection Bot (n8n)

Automatyczny system autorefleksji, który codziennie zadaje pytania o sens działań, zapisuje odpowiedzi i analizuje je za pomocą sztucznej inteligencji.

## 🚀 Jak to działa?

### 1. Codzienne pytanie (Telegram)
* Codziennie o **09:37** bot wysyła wiadomość na Telegram: 
  > *"Gdyby dzisiaj był ostatni dzień mojego życia, czy chciałbym zrobić to, co zamierzam dzisiaj zrobić?"*
* Odpowiedź użytkownika jest automatycznie zapisywana w **Google Sheets** wraz z aktualną datą.

### 2. Miesięczne podsumowanie (AI)
* Raz w miesiącu o **07:00** system pobiera wszystkie odpowiedzi z arkusza.
* Model **Google Gemini 1.5 Flash** analizuje zebrane dane.
* Bot wysyła na Telegram gotowe podsumowanie miesiąca i wyciągnięte wnioski.

## 🛠️ Stack techniczny
* **n8n** (Automatyzacja)
* **Telegram** (Interfejs użytkownika)
* **Google Sheets** (Baza danych)
* **Google Gemini AI** (Analiza danych)

## 📋 Konfiguracja
Aby uruchomić workflow, należy skonfigurować następujące połączenia (credentials):
* `telegramApi`
* `googleSheetsOAuth2Api`
* `googlePalmApi` (dla Gemini)
