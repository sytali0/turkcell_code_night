<a id="top"></a>

# EduCell — Turkcell CodeNight 2026

![Python](https://img.shields.io/badge/Backend-FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/ORM-SQLAlchemy-D71F00)
![Auth](https://img.shields.io/badge/Auth-JWT%20RBAC-000000?logo=jsonwebtokens&logoColor=white)
![JavaScript](https://img.shields.io/badge/Frontend-HTML%20%2F%20JS-F7DF1E?logo=javascript&logoColor=black)

> 🇬🇧 **English** | [🇹🇷 Türkçe](#-türkçe)

> *Built collaboratively on-site during the **2026 Turkcell CodeNight** hackathon ([Turkcell](https://turkcell.com.tr)).*

## Project Overview

**EduCell** is an online learning platform designed around a secure, scalable, and server-validated **Examination and Assessment Engine**. Users navigate hierarchical educational content (**Courses → Modules → Lessons**), complete time-restricted exams with server-side integrity checks, receive automatic partial credit grading, and earn digitally generated certificates upon completion.

## Tech Stack

- **Backend:** Python (`FastAPI`)
- **Database:** PostgreSQL (`SQLAlchemy` ORM)
- **Frontend:** HTML, JavaScript
- **Authentication:** JWT (JSON Web Token) with Role-Based Access Control (`Instructor`, `Student`, `Administrator`)

## Architectural Decisions & Data Flow

### Isolated Examination Service
Exam timing and score calculations execute exclusively inside the backend service layer. The client is never trusted: answer options are randomized prior to delivery and correct answers are stripped from API payloads to preserve exam integrity.

### Partial Scoring Algorithm
A mathematical scoring model evaluates multiple-choice questions proportionally based on correctly selected options, enabling fair automatic partial credit allocation.

### Layered API Design
The codebase follows a clean modular architecture separated into **Routers**, **Services**, and **Models** (`app/routers/`, `app/models/`, `app/core/`), keeping components maintainable, scalable, and loosely coupled.

## Installation & Setup

### Backend
```bash
git clone https://github.com/sytali0/turkcell_code_night.git
cd turkcell_code_night
pip install -r requirements.txt
uvicorn main:app --reload
```
API documentation (Swagger UI): `http://localhost:8000/docs`

### Frontend
```bash
cd frontend
npm install
npm run dev
```

## Team — Uykusuzlar (Insomniacs)

- **Erencan Yılmaz** — API Architect & Algorithm Developer
- **Buğra Yolaçar** — Database & Backend Architect
- **Seyit Ali Arslan** — Frontend Developer

---

## 🇹🇷 Türkçe

[⬆️ Back to English / İngilizce'ye Dön](#top)

> *Bu proje **2026 Turkcell CodeNight** etkinliği kapsamında yarışma için fiziksel olarak takım çalışması ile geliştirilmiştir ([Turkcell](https://turkcell.com.tr)).*

### Proje Özeti

**EduCell**, Turkcell'in dijital eğitim vizyonunu hayata geçiren; güvenli, ölçeklenebilir ve arka planda çalışan güçlü bir **Sınav ve Değerlendirme Motoru** ile donatılmış çevrimiçi öğrenme platformudur. Kullanıcılar hiyerarşik içerikleri (**Kurs → Modül → Ders**) takip edebilir, süre kısıtlamalı ve sunucu taraflı doğrulanan sınavlara girebilir, otomatik kısmi puanlama alabilir ve dijital sertifika kazanabilir.

### Teknoloji Yığını
- **Backend:** Python (`FastAPI`)
- **Veritabanı:** PostgreSQL (`SQLAlchemy` ORM)
- **Frontend:** HTML, JavaScript
- **Kimlik Doğrulama:** JWT (JSON Web Token) tabanlı Rol Bazlı Erişim Kontrolü (`Eğitmen`, `Öğrenci`, `Admin`)

### Mimari Kararlar ve Veri Akışı
- **İzole Sınav Servisi:** Sınav süresi kontrolü ve puan hesaplamaları tamamen servis katmanında (backend) yapılır. İstemciye güvenilmez; şıklar karıştırılarak gönderilir ve doğru cevaplar payload'dan çıkarılır.
- **Kısmi Puanlama Algoritması:** Çoklu seçimli sorularda matematiksel bir model ile seçilen doğru şık oranında adil kısmi puanlama yapılır.
- **Katmanlı API Tasarımı:** `Routers`, `Services` ve `Models` ayrımı sayesinde bakımı kolay ve sürdürülebilir bir kod tabanı oluşturulmuştur.

### Kurulum ve Çalıştırma

**Backend:**
```bash
git clone https://github.com/sytali0/turkcell_code_night.git
cd turkcell_code_night
pip install -r requirements.txt
uvicorn main:app --reload
```
Swagger API dokümantasyonu: `http://localhost:8000/docs`

**Frontend:**
```bash
cd frontend
npm install
npm run dev
```

### Takım — Uykusuzlar
- **Erencan Yılmaz** — API Architect & Algoritma Geliştirici
- **Buğra Yolaçar** — Database & Backend Mimarı
- **Seyit Ali Arslan** — Frontend Developer
