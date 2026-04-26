# 🛍️ Store App

React + Node.js ile geliştirilmiş full-stack e-ticaret uygulaması.

---

## 🚀 Kurulum ve Çalıştırma

Bu proje **iki ayrı klasörden** oluşmaktadır. Her ikisinin de ayrı ayrı çalıştırılması gerekmektedir.

### 1. Backend'i Başlat (store-api)

```bash
cd course-api
npm install
npm start
```

> Backend `http://localhost:5000` adresinde çalışmaya başlar.

### 2. Frontend'i Başlat (store-app)

Yeni bir terminal aç ve:

```bash
cd course-app
npm install
npm run dev
```

> Frontend `http://localhost:5173` adresinde çalışmaya başlar.

### 3. Tarayıcıda Aç

```
http://localhost:5173
```

---

## ⚠️ Önemli

- Backend ve frontend **aynı anda** çalışmalıdır.
- Önce **backend**'i başlatman önerilir.
- `node_modules` klasörleri her iki klasör için de ayrı ayrı `npm install` ile kurulmalıdır.
