# Ramadan Kareem tools

Small, dependency-free tools for Ramadan that run entirely in the browser. No build step, no server, no account, no tracking.

The first one is a **greeting-video maker**: pick one of 30 animated templates, write your greeting, and download a ready-to-share video. Everything is drawn on a canvas and recorded on the visitor's own device.

![Greeting video maker: a Ramadan greeting video rendered from the "Mesaharaty" template](docs/demo.gif)

---

## Greeting video maker

<p align="center">
  <img src="docs/screenshot.png" alt="The maker: template picker, live preview, and the greeting fields" width="820">
</p>

- **30 animated templates**, each drawn procedurally on a `<canvas>`: Cairo alley at dawn, khayamiya, iftar cannon, minarets, lanterns, pyramids, taraweeh arches and more.
- **Four sizes**: feed 4:5, story 9:16, square 1:1, wide 16:9.
- **Arabic and English** interface, with right-to-left text shaping in the video.
- **Your words**: opening line, title, description, closing wish, signature, each with small / medium / large sizing. Long lines wrap to two balanced lines.
- **Optional photo** inside the greeting frame, **optional voice-over** recorded on the device, and a licensed music bed that ducks under your voice.
- **Exports MP4 where the browser can encode it, WebM otherwise**, with a small logo watermark in the corner.
- **Nothing leaves the device.** No upload, no analytics, no third-party request.

### Run it in three steps

```bash
git clone https://github.com/ramadankarym/ramadan-tools.git
cd ramadan-tools/greeting-video-maker
python3 -m http.server 8000
```

Then open <http://localhost:8000> in your browser.

No install, no build, no API key. Any static file server works (`npx serve`, nginx, GitHub Pages, a USB stick). Opening `index.html` straight from disk will not work: the tool is a set of ES modules, and browsers block module loading over `file://`.

### What is inside

| File | What it does |
| --- | --- |
| `index.html` | The page: preview canvas, controls, result panel |
| `app.js` | Recording, sound, photo, preview loop, and the UI strings for both languages |
| `scenes.js` | The 30 scene renderers plus `drawScene(ctx, template, width, height, t, text)` |
| `styles.css`, `fonts.css` | The green-and-gold styling and the self-hosted Cairo font |
| `assets/` | Logo watermark, music bed, Cairo webfont files |

### Reuse the renderer

`scenes.js` is standalone and deterministic in time, so the live preview and the recorded video always match:

```js
import { drawScene, FORMATS } from './scenes.js';

const canvas = document.querySelector('canvas');
drawScene(canvas.getContext('2d'), 'lanterns', 1080, 1920, 2.5, {
  opener: '', line1: 'رمضان كريم', line2: 'كل عام وأنتم بخير',
  closing: 'اللهم بلغنا رمضان', name: 'من رمضان كريم', namePrefix: '',
  sizes: { opener: 1, line1: 1, line2: 1, closing: 1, name: 1 },
  font: 'Cairo, sans-serif', dir: 'rtl', photo: null,
});
```

Template ids: `night`, `lanterns`, `crescent`, `mosque`, `fanous`, `calligraphy`, `iftar`, `geo`, `minaret`, `dawn`, `quran`, `suhoor`, `clock`, `taraweeh`, `misbaha`, `zeina`, `gate`, `qadr`, `najma`, `qandeel`, `sajjada`, `mabkhara`, `pyramids`, `daymosque`, `windows`, `door`, `dome`, `tanoura`, `canopy`, `medallion`.

### Browser notes

- Chrome, Edge and Safari record video from a canvas; Safari produces MP4 (H.264), Chromium-based browsers usually produce WebM. The tool asks the browser what it supports and labels the download with the real container.
- Voice-over needs microphone permission and is recorded locally, never uploaded.
- On a phone, keep the screen on until the recording finishes. iOS may stop a recording if you switch apps.
- The page is designed for a phone first and works on a desktop; on narrow screens the preview stays pinned to the top while you type.

<p align="center">
  <img src="docs/mobile.png" alt="The maker on a phone" width="300">
  <img src="docs/preview.webp" alt="A rendered frame from the Mesaharaty template" width="300">
</p>

A six-second sample rendered by the tool: [`docs/demo.mp4`](docs/demo.mp4).

## License

MIT, © Ramadan Kareem. See [LICENSE](LICENSE). The bundled music, font and logo keep their own terms; see [CREDITS.md](CREDITS.md).

---

## بالعربي

أدوات رمضانية صغيرة مفتوحة المصدر، بتشتغل كلها جوه المتصفح: من غير سيرفر، ومن غير تسجيل، ومن غير أي تتبّع.

أول أداة هي **مولّد فيديو التهنئة**: تختار قالب من ٣٠ قالب متحرك، تكتب تهنئتك واسمك، وتنزّل فيديو جاهز للمشاركة. الفيديو بيترسم ويتسجل على جهازك، ومفيش أي نص أو صورة بيترفع على الإنترنت.

- ٣٠ قالب متحرك، وأربع مقاسات: فيسبوك ٤:٥، ستوري ٩:١٦، مربع ١:١، عريض ١٦:٩.
- عربي وإنجليزي، مع خانات للجملة الافتتاحية والاسم والوصف والدعاء والتوقيع، وثلاثة أحجام للخط.
- صورة اختيارية جوه التهنئة، وتسجيل صوتي بصوتك (الموسيقى بتخفت تحته)، وموسيقى خلفية مرخّصة.
- التحميل MP4 لو المتصفح بيدعمه، وWebM غير كده.

### التشغيل في ثلاث خطوات

```bash
git clone https://github.com/ramadankarym/ramadan-tools.git
cd ramadan-tools/greeting-video-maker
python3 -m http.server 8000
```

بعد كده افتح <http://localhost:8000>. مفيش تثبيت ولا بناء ولا مفتاح API. فتح `index.html` من الجهاز على طول مش هينفع لأن الأداة مبنية بـ ES modules، والمتصفح بيمنع تحميلها من `file://`.

الترخيص MIT باسم «رمضان كريم»، والحقوق الأصلية للموسيقى والخط والشعار في [CREDITS.md](CREDITS.md).
