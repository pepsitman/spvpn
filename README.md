# SpVPN

<div dir="rtl" align="right">

یک وی‌پی‌ان رایگان که تلاش می‌کند **در هر شرایطی وصل بماند**

📣 **کانال تلگرام:** [**t.me/spvpn_core**](https://t.me/spvpn_core) — اعلان نسخه‌ها، تغییرات، و خبر وقتی چیزی خراب می‌شود

**⬇️ دانلود:** [**Releases**](../../releases/latest) · macOS · Windows · Linux · Android

</div>

A free, multi-platform VPN built to **stay connected in any conditions**

📣 **Telegram channel:** [**t.me/spvpn_core**](https://t.me/spvpn_core) — release notes, what changed, and word when something breaks

**⬇️ Downloads:** [**Releases**](../../releases/latest) · macOS · Windows · Linux · Android

---

<div dir="rtl" align="right">

## ✨ ویژگی‌ها

- **انتخاب کشور** — می‌توانی کشور خروج را خودت انتخاب کنی.
- **دسترسی از LAN** — دستگاه‌های دیگر شبکه می‌توانند از این پروکسی استفاده کنند: SOCKS5 روی پورت `10900` و HTTP روی پورت `10911`.
- **حالت Battery saver** — سعی می‌کند مصرف باتری دستگاهت را کمتر کند و با قدرت کمتر، اتصال را پایدار نگه دارد.

</div>

## ✨ Features

- **Country selection** — choose your exit country.
- **LAN access** — other devices on your network can use this proxy: SOCKS5 on port `10900` and HTTP on port `10911`.
- **Battery saver** — tries to use less battery on your device and keeps your connection stable at lower power.

---

<div dir="rtl" align="right">

## 🇮🇷 چرا سورس باز نیست

ما می‌خواهیم در هر شرایطی وصل بمانیم و رایگان بمانیم. روی خطی کار می‌کنیم که
هر چند وقت یک بار شکل سانسورش عوض می‌شود، پس اتصال باید خودش را ترمیم کند، نه
اینکه به یک روش ثابت تکیه کند.

برای رد شدن از فیلترینگ، روش‌های اتصال ما بخشی از خودِ راه‌حل‌اند — و همین
روش‌ها اولین چیزی هستند که هدف قرار می‌گیرند. اگر کد و جزئیاتشان باز باشد،
عمرشان کوتاه می‌شود: همان کدی که امروز کار می‌کند، فردا امضای شناخته‌شده‌ای
دارد که DPI مسدودش می‌کند و **همه‌ی کاربران با هم قطع می‌شوند**. به همین دلیل
کد و روش‌های ما پنهان می‌مانند — **این تصمیم برای پایداری است، نه چیز دیگر.**

این را صریح می‌گوییم، چون در فضای VPN بدنامی‌ای وجود دارد که به‌حق هست: بعضی
ابزارها پنهان‌کاری را بهانه می‌کنند و در عمل بدافزار پخش می‌کنند. ما آن نیستیم:

- **ما در فضای VPN بدافزار نمی‌سازیم و پخش نمی‌کنیم.** کاری که می‌کنیم فقط
  عبور ترافیک از سانسور است.
- **هدف پنهان‌کاری، محافظت از «روش اتصال» است تا از کار نیفتد** — نه پنهان
  کردن چیزی از تو. امنیت خودِ ترافیک کار پروتکل است (TLS، Reality، WireGuard
  و بقیه)، نه بسته بودن سورس.
- **سابقه‌ی سایت‌هایی که باز می‌کنی را نگه نمی‌داریم.** تله‌متری در سطح دستگاه
  است نه در سطح مقصد: نسخه، پلتفرم، موتور فعال، کشور خروج، مدت اتصال، و
  مشخصات همان خط (اپراتور و شهر) تا بشود فهمید یک نسخه خراب است و کدام خط
  درگیر شده. هیچ فیلدی نمی‌گوید کدام سایت را باز کردی.
- کد بسته است، پس **هیچ‌وقت از تو نمی‌خواهیم بدون دلیل به ما اعتماد کنی.**
  هر وقت خواستی با ابزار خودت (Wireshark، `tcpdump`، یک پروکسی واسط) ترافیک
  را ببین و مطمئن شو چیزی جز همان تونل از دستگاهت بیرون نمی‌رود.

اگر با این مرز راحت نیستی، انتخابش با توست — ولی صادق باشیم: VPN‌ای که
روش‌هایش برای همه باز باشد، روی خطی مثل این دوام نمی‌آورد.

</div>

---

## 🇬🇧 Why the source is closed

We want to stay connected and stay free, in any conditions. We work on a line
whose censorship changes shape every few weeks, so a connection has to heal
itself instead of depending on one fixed trick.

To get past filtering, our connection methods **are** the solution — which makes
them the first thing attacked. If the code and its details are open, its
lifetime is short: the same code that works today carries a known signature
tomorrow, DPI blocks it, and **every user drops at once**. That is why our code
and our methods stay hidden — **that decision is about stability, nothing
else.**

We say this plainly, because the VPN space has earned a bad reputation for good
reason: some tools use secrecy as cover while shipping malware. We are not that:

- **We do not build or distribute malware in the VPN space.** All we do is
  carry traffic past censorship.
- **The secrecy protects the *method*, not something hidden from you.** Keeping
  the connection working is the point. Protecting your traffic is the protocol's
  job (TLS, Reality, WireGuard, and the rest), not the source being closed.
- **We keep no record of the sites you visit.** Telemetry is about the device,
  not the destination: version, platform, active engine, exit country, how long
  the connection lasted, and the line itself (carrier and city) so a broken
  release can be traced to the line it broke on. No field says which site you
  opened.
- The code is closed, so **never take our word for it.** Any time you want,
  inspect the traffic yourself with your own tools (Wireshark, `tcpdump`, an
  intercepting proxy) and confirm that nothing but the tunnel leaves your
  device.

If that boundary is not for you, that is your call — but let us be honest: a VPN
whose methods are open to everyone does not survive on a line like this one.

---

## نصب / Install

<div dir="rtl" align="right">

| پلتفرم | فایل |
|---|---|
| macOS (Apple Silicon) | `SpVPN-macos-arm64.zip` (آپدیتر خودکار) یا `SpVPN-macos-arm64.dmg` |
| Windows | `SpVPN-windows-amd64.zip` (آپدیتر خودکار) |
| Linux | `SpVPN-linux-amd64.tar.gz` (آپدیتر خودکار؛ `sudo bash install.sh`) |
| Android | `SP-VPN.apk` |

آپدیترها نسخه را از [`latest.json`](../../raw/main/latest.json) می‌خوانند و با
`md5` مقایسه می‌کنند؛ روی لینوکس `install.sh` آپدیتر را به‌صورت تایمر systemd
نصب می‌کند، پس نسخهٔ نصب‌شده خودکار به‌روز می‌شود.

</div>

The updaters compare `md5` against [`latest.json`](../../raw/main/latest.json);
on Linux `install.sh` registers the updater as a systemd timer, so an installed
copy keeps itself current.

---

این ریپو فقط مصنوع‌های ساخت و `latest.json` را نگه می‌دارد؛ کد در آن نیست /
This repository holds only build artifacts and `latest.json`; the code is not
here.
