# کلاس مجازی

کلاس آنلاین فارسی با ویدیو، صدا، چت، وایت‌بورد، نظرسنجی و افکت‌های تصویری.
سرور: Express + WebSocket (سیگنالینگ WebRTC). فرانت: React + Vite + Tailwind.

## اجرا روی کامپیوتر

```bash
npm install
npm run dev        # http://localhost:3000
npm test
```

## انتشار (پیشنهادی: Render رایگان)

> **Vercel مناسب این پروژه نیست.** سرور اتاق‌ها WebSocket دائمی و حافظه‌ی مشترک می‌خواهد،
> ولی Vercel فقط تابع‌های کوتاه‌مدت serverless اجرا می‌کند.

1. پروژه را در GitHub بگذارید.
2. در [render.com](https://render.com) → **New → Blueprint** (یا Web Service) و ریپو را وصل کنید.
   فایل `render.yaml` تنظیمات را خودش می‌خواند.
   - Build: `npm install --include=dev && npm run build`
   - Start: `npm start`
   - Health check: `/healthz`
3. بعد از اولین دیپلوی آدرس `https://<name>.onrender.com` آماده است (فرانت و WebSocket روی همین دامنه‌اند).

### جلوگیری از خوابیدن (پلن رایگان)
Render رایگان بعد از حدود ۱۵ دقیقه بدون درخواست می‌خوابد.
در [uptimerobot.com](https://uptimerobot.com) یک مانیتور HTTP برای `https://<name>.onrender.com/healthz`
با فاصله‌ی ۵ دقیقه بسازید.

### سرور TURN (برای اتصال ویدیو)
بدون TURN، بعضی کاربران (موبایل، شبکه‌های سخت‌گیر) به هم وصل نمی‌شوند. یک سرویس TURN رایگان بگیرید
(مثلاً Metered یا Cloudflare Calls) و در Render این متغیرها را بگذارید:

| متغیر | مثال |
|---|---|
| `TURN_URLS` | `turn:host:3478,turns:host:443?transport=tcp` |
| `TURN_USERNAME` | نام کاربری سرویس |
| `TURN_CREDENTIAL` | رمز سرویس |
| `STUN_URLS` (اختیاری) | `stun:stun.cloudflare.com:3478` |

رمز TURN فقط روی سرور می‌ماند و از مسیر `/api/ice` به مرورگر می‌رسد.

### فرانت جدا از سرور (اختیاری)
اگر فرانت را جای دیگری (مثلاً Vercel یا Netlify) می‌گذارید: هنگام build مقدار
`VITE_BACKEND_URL=https://<server>.onrender.com` را بدهید و روی سرور `CORS_ORIGIN` را
روی آدرس فرانت بگذارید.

### Docker
```bash
docker build -t virtual-classroom .
docker run -p 3000:3000 virtual-classroom
```

## افکت‌های تصویر
- جداسازی فرد از پس‌زمینه با MediaPipe Selfie Segmentation؛ مدل و wasm از `/mediapipe` (همین دامنه) لود می‌شود
  و هنگام `npm install` به `public/mediapipe` کپی می‌شود.
- محو پس‌زمینه، پس‌زمینه‌های مجازی، فیلترها، نور استودیو و انیمیشن‌ها روی canvas اعمال می‌شوند
  و خروجی برای بقیه‌ی شرکت‌کننده‌ها هم ارسال می‌شود.
- افکت‌ها فقط وقتی روشن باشند CPU مصرف می‌کنند. اگر تب مرورگر در پس‌زمینه برود، مرورگر نرخ فریم را کم می‌کند.

## محدودیت‌ها
- اتاق‌ها در حافظه‌ی سرور هستند؛ با ری‌استارت سرور پاک می‌شوند.
- فونت‌ها از npm (`@fontsource`) می‌آیند و هیچ درخواستی به Google Fonts زده نمی‌شود.
