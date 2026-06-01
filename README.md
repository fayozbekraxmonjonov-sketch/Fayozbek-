# Jahon Tarixi — 7-sinf | AI Test Generatori

DTM/BMBA imtihonlari uchun **Jahon Tarixi (7-sinf)** AI test generatori.

## ✨ Xususiyatlari

- 🤖 **AI Powered**: Claude Sonnet API yordamida real-time test generatsiyasi
- 📚 **4 Bob**: O'rta asrlar davrlashuvi, ilk davri, rivojlanishi, markazlashgan davlatlar
- ⭐ **3 Murakkablik Darajasi**: Oddiy (★), O'rta (★★), Murakkab (★★★)
- 📊 **DTM Standartiga Mos**: 4 variant, 1 to'g'ri javob, 3 distractor
- 🎯 **Instant Feedback**: Natijalar, ball, reytinglar
- 📱 **Responsive Design**: Desktop va mobil qulay

## 🚀 Qo'llanilishi

### 1. Lokal o'rnatish

```bash
# Repository klonlash
git clone https://github.com/yourusername/Fayozbek-.git
cd Fayozbek-

# Dependencies o'rnatish
npm install

# Development server
npm run dev
```

### 2. Environment o'rnatirilishi

`.env.local` faylni yarating:

```env
REACT_APP_ANTHROPIC_API_KEY=your_api_key_here
```

**API Key olish:**
1. [Anthropic Console](https://console.anthropic.com) ga kiring
2. API Keys → Create Key
3. Kalitni `.env.local` ga joylashtiring

### 3. Build va Deploy

```bash
# Production build
npm run build

# Preview
npm run preview
```

## 📋 Bob Tuzilishi

| Bob | Mavzular | Darajalar |
|-----|----------|-----------|
| **Kirish** | O'rta asrlar davrlashuvi, feodal tuzum | Tarixiy manbalar |
| **I Bob** | German qabilalari, Frank imperiyasi, Vizantiya | Normannlar va Vikinglar |
| **II Bob** | Islam dini, Arab xalifaligi, Xitoy | Hindiston, O'rta Osiyo |
| **III Bob** | Shaharlashuv, Salib yurishlari, Mongol imperiyasi | Sharq bilan aloqalar |
| **IV Bob** | Markazlashgan davlatlar, Yuz yillik urush | Me'morchilik uslublari |

## ⚙️ Konfiguratsiya

### Savollar Soni
- 10, 15, 20, 25, 30 ta

### Murakkablik
- **Aralash**: 30% oddiy + 40% o'rta + 30% murakkab
- **Faqat oddiy**: Asosiy faktlar, sanalar
- **Faqat o'rta**: Sabablar, oqibatlar, taqqoslash
- **Faqat murakkab**: Chuqur tahlil, sintez

### Variant
- Variant 1, 2, 3
- Tasodifiy (1-200)

## 🛠️ Texnologiyalar

- **React 18** - UI framework
- **Vite** - Build tool
- **Claude API** - AI test generatsiyasi
- **CSS-in-JS** - Inline styling

## 📁 Loyihaning Tuzilishi

```
Fayozbek-/
├── src/
│   ├── App.jsx          # Asosiy komponeent
│   └── main.jsx         # Entry point
├── index.html           # HTML template
├── vite.config.js       # Vite konfiguratsiyasi
├── package.json         # Dependencies
├── .env.local           # Environment variables (git ignored)
├── .gitignore           # Git ignore rules
└── README.md            # Bu fayl
```

## 🔐 Xavfsizlik

- API kaliti `.env.local` faylda saqlanadi (`.gitignore` bilan protected)
- Environment variables faqat client-side da ishlatiladi
- API key GitHub-da push qilinmaydi

## 📝 Testologiya Qoidalari

✓ 4 ta variant (A, B, C, D)  
✓ Faqat 1 ta to'g'ri javob  
✓ To'g'ri javoblar teng taqsimlangan  
✓ 3 ta chalg'ituvchi (distractor)  
✓ Aniq va bir ma'noli savollar  
✓ Darslik materialiga asoslangan  

## 🎯 Natijalar

- **Percentage**: Foiz bilan natija (0-100%)
- **Grade**: A'lo (90+), Yaxshi (70-89), Qoniqarli (55-69), Qoniqarsiz (<55)
- **Ball**: To'g'ri javoblar × 1.1 koeffitsient
- **Tafsilotlar**: Har bir savol uchun tushuntirish

## 🐛 Muammoni Hal Qilish

### "API key topilmadi" xatosi
- `.env.local` faylni tekshiring
- `REACT_APP_ANTHROPIC_API_KEY` o'rnangan-yo'qligini tekshiring

### Test tuzilmaydi
- Internet ulanishi tekshiring
- API quotasi tekshiring
- Browser konsolida xatolarni ko'ring (F12)

### Mobil qulay emas
- Viewport meta tag mavjud
- Responsive grid qo'llanilgan
- 260px sidebar kichik ekranlarda yashiriladi

## 🤝 Hissa Qo'shish

1. Fork qiling
2. Feature branch yarating (`git checkout -b feature/amazing`)
3. Commit qiling (`git commit -m 'Add amazing feature'`)
4. Push qiling (`git push origin feature/amazing`)
5. Pull Request oching

## 📄 Litsenziya

MIT License - bu loyiha erkin foydalanish uchun ochiq.

## 📞 Bog'lanish

Savol yoki taklif uchun Issue ochib yoki PR yuboring.

---

**O'zbekistonda tarix o'qitishni qolaylashtirish uchun tuzilgan** 🇺🇿
