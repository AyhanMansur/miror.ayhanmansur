<div align="center">
🧩👾 miror.ayhanmansur
<br>
<br>
<a href="https://github.com/AyhanMansur/miror.ayhanmansur">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=24C6DC&center=true&vCenter=true&width=640&lines=Mirror+for+Iranian+servers;Networking+and+VPN+tunnel+scripts;Download+fast+from+an+Iran+VPS;Panels+%7C+Tunnels+%7C+Self-hosted+apps" alt="Typing animation"/>
</a>

<br/>

[![Linux](https://img.shields.io/badge/Linux-Any-FCC624?logo=linux)](https://linux.org)
[![Shell](https://img.shields.io/badge/Shell-Bash-4EAA25?logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/)
[![Web](https://img.shields.io/badge/Mirror%20Site-GitHub%20Pages-24C6DC?logo=github)](https://ayhanmansur.github.io/miror.ayhanmansur/)
[![Star](https://img.shields.io/github/stars/AyhanMansur/miror.ayhanmansur?style=social)](https://github.com/AyhanMansur/miror.ayhanmansur/)
[![Fork](https://img.shields.io/github/forks/AyhanMansur/miror.ayhanmansur?style=social)](https://github.com/AyhanMansur/miror.ayhanmansur/)

</div>

---

## 🌟 درباره پروژه

**miror.ayhanmansur** یک **میرور (آینه)** برای کاربران ایرانی است. اسکریپت‌های نصب پنل، تونل و شبکه که روی سرور ایران (VPS) هم قابل دانلود باشند، اینجا کنار هم جمع شده‌اند.

مشکل چیست؟ بسیاری از سرورهای ایران به GitHub، Cloudflare و سرورهای خارجی دسترسی پایدار ندارند و نصب با یک خطا یا قطعی نیمه‌کاره می‌ماند. این مخزن اسکریپت‌ها را در یک جا نگه می‌دارد تا بتوانید آن‌ها را از یک **سرور میرور داخل ایران** دانلود و اجرا کنید.

> 🔒 **قبل از اجرای هر اسکریپت با دسترسی root، آن را بخوانید.** منبع و محتوای هر فایل را خودتان بررسی کنید.

```mermaid
flowchart LR
    A[🌍 مخزن GitHub] --> B[🇮🇷 سرور میرور ایران]
    B --> C[🖥️ سرور شما]
    C --> D[✅ نصب و اجرا]
```

---

## ⚡ شروع سریع

روی سرور با دسترسی **root** اجرا کنید. به‌عنوان مثال برای نصب پنل x-ui:

```bash
bash <(curl -Ls https://raw.githubusercontent.com/AyhanMansur/miror.ayhanmansur/main/xui-install.sh)
```

اگر `raw.githubusercontent.com` روی سرور شما باز نمی‌شود، از صفحه‌ی میرور استفاده کنید:

```bash
bash <(curl -Ls https://ayhanmansur.github.io/miror.ayhanmansur/xui-install.sh)
```

یا از سرور میرور ایران خودتان (آدرس را با دامنه‌ی خود عوض کنید):

```bash
bash <(curl -Ls https://YOUR-IRAN-MIRROR/xui-install.sh)
```

<details>
<summary><b>📋 روش دانلود و بررسی قبل از اجرا (پیشنهادی)</b></summary>

<br/>

```bash
# 1) دانلود فایل
curl -fsSL -o script.sh https://raw.githubusercontent.com/AyhanMansur/miror.ayhanmansur/main/xui-install.sh

# 2) خواندن محتوا
less script.sh

# 3) اجرا
sudo bash script.sh
```

</details>

---

## 📦 اسکریپت‌ها

### 🧩 پنل‌های مدیریت

| فایل | کار |
|---|---|
| `xui-install.sh` | نصب پنل **x-ui** |
| `xui29-install.sh` | نصب‌کننده‌ی دیگر x-ui (نسخه‌ی 2.9) |
| `pasarguard-panel-install.sh` | نصب پنل **Pasarguard** |
| `pasarguard-node-install.sh` | نصب **نود Pasarguard** روی سرور دوم |
| `rebecca-binary.sh` | نصب پنل **Rebecca** به‌صورت باینری |
| `rebecca-node-binary.sh` | نصب **نود Rebecca** به‌صورت باینری |

### 🚇 تونل و شبکه

| فایل | کار |
|---|---|
| `backhaul.sh` | راه‌اندازی تونل **Backhaul** بین سرور ایران و خارج |
| `rathole.sh` | راه‌اندازی تونل **Rathole** |
| `rathole_v2.sh` | نسخه‌ی دوم اسکریپت Rathole |
| `easymesh.sh` | راه‌اندازی تونل چندسروره **EasyMesh** |
| `easymesh_v2.sh` | نسخه‌ی دوم اسکریپت EasyMesh |
| `haproxy.sh` | نصب و تنظیم **HAProxy** برای فوروارد و لود بالانس |

### 🏠 سرویس‌های خودمیزبان

| فایل | کار |
|---|---|
| `jitsi-meet-install.sh` | نصب **Jitsi Meet** (جلسه‌ی ویدیویی) |
| `matrix-install.sh` | نصب سرور پیام‌رسان **Matrix** |
| `chatto-install.sh` | نصب **Chatto** |
| `pingvin-share-x-install.sh` | نصب **Pingvin Share X** (اشتراک‌گذاری فایل) |

<details>
<summary><b>📌 نکات استفاده</b></summary>

<br/>

- همه‌ی دستورها را با کاربر **root** (یا `sudo`) اجرا کنید.
- سیستم‌عامل پیشنهادی: **Ubuntu** یا **Debian** تازه نصب‌شده.
- برای تونل‌ها (Backhaul، Rathole، EasyMesh) اسکریپت باید **روی هر دو سرور** (ایران و خارج) اجرا شود.
- پورت‌هایی را که اسکریپت نشان می‌دهد در فایروال سرور و پنل ابری باز کنید.
- برای نصب Jitsi و Matrix معمولاً به **دامنه** و ایمیل برای گواهی نیاز دارید.

</details>

---

## 🌐 صفحه‌ی وب میرور

این مخزن یک صفحه‌ی وب دارد (`index.html`) که روی GitHub Pages منتشر شده است:

**[ayhanmansur.github.io/miror.ayhanmansur](https://ayhanmansur.github.io/miror.ayhanmansur/)**

<details>
<summary><b>🇮🇷 راه‌اندازی میرور روی سرور ایران خودتان</b></summary>

<br/>

۱. مخزن را روی یک VPS ایران کلون کنید:

```bash
git clone https://github.com/AyhanMansur/miror.ayhanmansur.git
cd miror.ayhanmansur
```

۲. پوشه را با یک وب‌سرور (مثلاً Nginx یا Caddy) روی دامنه‌ی خود منتشر کنید.

۳. برای به‌روز نگه داشتن میرور، یک cron ساده بگذارید:

```bash
*/30 * * * * cd /path/to/miror.ayhanmansur && git pull --ff-only
```

</details>

---

## 📁 ساختار مخزن

```text
.
├── files/                       # فایل‌های کمکی اسکریپت‌ها
├── xui-install.sh               # پنل x-ui
├── xui29-install.sh
├── pasarguard-panel-install.sh  # پنل و نود Pasarguard
├── pasarguard-node-install.sh
├── rebecca-binary.sh            # پنل و نود Rebecca
├── rebecca-node-binary.sh
├── backhaul.sh                  # تونل‌ها
├── rathole.sh
├── rathole_v2.sh
├── easymesh.sh
├── easymesh_v2.sh
├── haproxy.sh
├── jitsi-meet-install.sh        # سرویس‌های خودمیزبان
├── matrix-install.sh
├── chatto-install.sh
├── pingvin-share-x-install.sh
├── index.html                   # صفحه‌ی وب میرور
├── script.js
├── style.css
└── readme.md
```

---

## 🛡 امنیت

- 🔍 **فایل را بخوانید.** اسکریپتی که با root اجرا می‌شود به کل سرور دسترسی دارد.
- 🌐 **منبع اصلی را بررسی کنید.** این مخزن یک میرور است و حق هر اسکریپت متعلق به نویسنده‌ی پروژه‌ی اصلی آن است.
- 🔁 **میرور ممکن است عقب باشد.** برای آخرین نسخه به مخزن اصلی هر پروژه سر بزنید.
- 💾 **قبل از نصب روی سرور مهم، از داده‌هایتان نسخه‌ی پشتیبان بگیرید.**

---

## ⚠️ محدودیت‌ها

- اسکریپت‌ها برای توزیع‌های مبتنی بر Debian و Ubuntu آماده شده‌اند؛ روی بقیه‌ی توزیع‌ها تست نشده‌اند.
- بعضی اسکریپت‌ها هنگام نصب باز هم به منابع خارجی (مثل Docker Hub یا مخازن بسته‌ها) وصل می‌شوند. اگر سرور شما به آن‌ها دسترسی ندارد، از میرور بسته‌ها یا پروکسی استفاده کنید.
- میرور تضمین نمی‌کند که اسکریپت‌ها با آخرین نسخه‌ی پروژه‌ی اصلی یکی باشند.

---

## 🔗 **لینک‌های مفید**

| منبع | آدرس |
|---|---|
| مخزن این پروژه | [AyhanMansur/miror.ayhanmansur](https://github.com/AyhanMansur/miror.ayhanmansur) |
| صفحه‌ی وب میرور | [ayhanmansur.github.io/miror.ayhanmansur](https://ayhanmansur.github.io/miror.ayhanmansur/) |
| نصب‌کننده‌ی کانفیگ برای پنل‌ها | [AyhanMansur/AyhanX-Direct](https://github.com/AyhanMansur/AyhanX-Direct) |
| اسکنر آی‌پی و دامنه | [AyhanMansur/AyhanX-Fredom-Scanner](https://github.com/AyhanMansur/AyhanX-Fredom-Scanner) |

---

## 🤝 **مشارکت!**

* یک **Issue** باز کنید
* یک **Pull Request** بفرستید (اسکریپت جدید، رفع خطا یا بهبود مستندات)
* یا یک **Star** ⭐ بدهید تا دیگران هم پیدا کنند!

---

<p align="center">
  <b>ساخته‌شده با ❤️ توسط Ayhan Mansur</b>
</p>
