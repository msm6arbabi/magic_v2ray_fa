# تغییرات

## Magic V2Ray v5.2 (نسخهٔ فارسی)

- 🔐 **امنیت: آدرس loopback تصادفی برای SOCKS5 غیر-روت.** ورودی SOCKS5 دیگر روی آدرس و پورت ثابت و قابل‌پیش‌بینی گوش نمی‌دهد. Magic V2Ray حالا یک آدرس loopback تصادفی (در `127.16.0.0/12`) و پورت (1024-65535) انتخاب می‌کند، آن را ذخیره می‌کند و هر بار که هسته راه می‌افتد از آن استفاده می‌کند. اپ‌های دیگر روی دستگاه دیگر نمی‌توانند با اسکن پورت‌های محلیِ معروف پروکسی را پیدا کنند؛ این مسیر اسکن پورتِ محلی را به‌عنوان راهی برای شناسایی یا دست‌یابی به ورودی SOCKS5 می‌بندد.
- هات‌اسپات بریج و مرورگر پرووایدر به‌طور خودکار از endpoint تصادفی‌شده استفاده می‌کنند.
- **کنترل‌های جدید در تنظیمات ترافیک** اجازه می‌دهند endpoint فعلی را ببینید یا هر وقت که خواستید آن را به یک تصادفیِ جدید بچرخانید.

- 🆕 **پشتیبانی از همیشه‌روشن VPN (Always-on VPN).** Magic V2Ray حالا در اندروید به‌عنوان یک provider همیشه‌روشن VPN ثبت شده است. وقتی اندروید سرویس را راه می‌اندازد (مثلاً بعد از ری‌بوت)، به‌طور خودکار پیکربندی VpnService ذخیره‌شده را شروع می‌کند.
- تنظیمات حالا وضعیت always-on VPN را نشان می‌دهد و به تنظیمات VPN اندروید لینک دارد. برچسب‌ها متناسب با زبان هستند.

- 🔧 **بهبود:** پیکربندی `hosts` حالا کلیدهای matcher خراب Xray (`domain`، `full`، `keyword`، `geosite` و `ext`) را قبول می‌کند. این اقلام دیگر در حین اعتبارسنجی به‌صورت خاموش دور ریخته نمی‌شوند.

---

## Magic V2Ray v5.2 — تغییرات اصلی (انگلیسی)

## Security
- **Random loopback endpoint for non-root SOCKS5.** The SOCKS5 inbound no longer listens on a fixed, predictable address and port. Magic V2Ray now picks a random loopback address (in `127.16.0.0/12`) and port (1024-65535), saves it, and uses it every time the engine starts. Other apps on the device can no longer find the proxy by scanning well-known local ports.
- The hotspot bridge and the Provider browser use the randomized endpoint automatically.
- **New Traffic Settings controls** let you view the current endpoint or rotate it to a new random one whenever you want.

## New
- **Always-on VPN support.** Magic V2Ray is now registered with Android as an always-on VPN provider. When Android starts the service (for example after a reboot), it automatically starts the saved VpnService configuration.
- Settings now show the always-on VPN status and link to Android's VPN settings.

## Improvements
- The `hosts` configuration now accepts Xray matcher keys (`domain`, `full`, `keyword`, `geosite` and `ext`). These entries are no longer silently dropped during validation.

---

## نسخه‌های فارسی

- **v5.2-farsi** (۴ دسامبر ۲۰۲۶): ۹۴۲ کلید فارسی | ساختار جدید stub+APK
- **v1.27-farsi** (۳۱ اکتبر ۲۰۲۶): ۴۸۱ کلید فارسی | Xray-core v26.10.29
- **v1.25.1-farsi**: Xray-core v26.10.21 (آپدیت امنیتی)
- **v1.25-farsi**: Xray-core v26.10.10
- **v1.23-farsi**: Xray-core v26.9.30
- **v1.11.3-farsi**: اولین نسخهٔ فارسی

## یادداشت

یادداشت‌های انتشارهای قدیمی‌تر: [GitHub Releases](https://github.com/vincentng295/Magic_V2Ray/releases)
