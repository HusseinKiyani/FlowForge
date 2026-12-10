<a id="english"></a>

<div align="center">

<img src="docs/banner.svg" alt="FlowForge — node-based workflow automation for Windows" width="100%">

<br>

<img alt="Node.js" src="https://img.shields.io/badge/Node.js-18%2B-3c873a?style=flat-square&logo=node.js&logoColor=white">
<img alt="Platform" src="https://img.shields.io/badge/platform-Windows-0078d4?style=flat-square&logo=windows&logoColor=white">
<img alt="Runtime dependencies" src="https://img.shields.io/badge/runtime%20deps-0-7c5cff?style=flat-square">
<img alt="Nodes" src="https://img.shields.io/badge/nodes-31-f5b544?style=flat-square">
<img alt="License" src="https://img.shields.io/badge/license-MIT-2dd4a7?style=flat-square">

<h3>Build automations by wiring nodes on a canvas.<br>Run them on demand, on a schedule, or from a webhook.</h3>

<p>
  <b>English</b> &nbsp;·&nbsp; <a href="#persian">فارسی</a>
</p>

</div>

---

## Why FlowForge

Most automation tools want your data in their cloud. FlowForge runs entirely on your machine:
one Node.js process, a browser UI, and a `data/` folder you own. No accounts, no telemetry,
no Docker, no database, and **zero runtime dependencies** — `npm install` is only needed if you
want the optional Electron desktop window.

It is built for the jobs a developer actually automates: pull an API, reshape the JSON, branch on a
condition, append to a file, alert a chat — and see exactly what happened at every step.

| | |
| --- | --- |
| **Canvas editor** | Drag, connect, zoom, multi-select, undo/redo, live execution animation |
| **31 nodes** | Triggers, HTTP, code, branching, data transforms, files, shell, chat |
| **Real triggers** | Webhooks with custom paths, cron / interval / daily schedules |
| **Expressions** | `{{ $json.field }}` anywhere, sandboxed JS in the Code node |
| **Observability** | Per-node timing, item counts, input/output JSON, error traces, full history |
| **Secrets** | AES-256-GCM encrypted, key stored locally, never transmitted |

---

## Screenshots

<img src="docs/screenshots/studio.png" alt="FlowForge studio — canvas editor with node palette and inspector" width="100%">

<table>
<tr>
<td width="50%"><img src="docs/screenshots/execution.png" alt="Execution log with per-node status"><br><sub><b>Execution</b> — every node reports status, items and timing</sub></td>
<td width="50%"><img src="docs/screenshots/inspector.png" alt="Node inspector with parameter forms"><br><sub><b>Inspector</b> — schema-driven parameter forms</sub></td>
</tr>
<tr>
<td><img src="docs/screenshots/executions.png" alt="Execution history with step drill-down"><br><sub><b>History</b> — drill into any past run</sub></td>
<td><img src="docs/screenshots/empty.png" alt="Empty workflow state"><br><sub><b>Start clean</b> — an empty canvas, one click away</sub></td>
</tr>
</table>

---

## Quick start

**Requirements:** Node.js 18 or newer (developed and tested on Node 22). Nothing else.

```bash
git clone <your-repo-url> flowforge
cd flowforge
npm start
```

Open <http://localhost:5678>. The first launch seeds a working demo workflow — press **Execute**
(or `Ctrl+Enter`) to watch it run.

### Windows launcher

Double-click **`start.bat`**. It checks for Node.js, starts the server and opens the browser.

### Desktop window (optional)

```bash
npm install        # installs Electron
npm run app        # native window, no browser chrome
npm run dist       # builds FlowForge-Setup-1.0.0.exe via electron-builder
```

### Change the port

```bash
PORT=8080 npm start          # macOS / Linux
set PORT=8080 && npm start   # Windows cmd
```

---

## Core concepts

- **Workflow** — a graph of nodes stored in `data/workflows.json`.
- **Item** — the unit of data flowing between nodes: `{ json: { … } }`. Most nodes run once per item.
- **Port** — an output slot. `If` has `true` / `false`, `Switch` has one port per rule plus a fallback,
  `Merge` has two inputs.
- **Execution** — one run of a workflow, recorded with every step's status, timing and output.

---

## Node library — 31 nodes

| Category | Nodes |
| --- | --- |
| **Triggers** | Manual Trigger · Schedule (interval / cron / daily) · Webhook |
| **Core** | Edit Fields · Code (JavaScript) · Split Out · Aggregate · Sort · Limit · Remove Duplicates · Wait · Stop and Error · No Operation |
| **Logic** | If · Switch · Filter · Merge |
| **Data** | JSON · CSV · Date & Time · Crypto (hash / HMAC / base64 / UUID) · Regex |
| **Network** | HTTP Request · Respond to Webhook |
| **Files & System** | Read File · Write File · List Files · Execute Command |
| **Communication** | Telegram · Chat Webhook (Slack / Discord / Teams) |
| **Notes** | Sticky Note |

The **Code** node runs JavaScript in an isolated VM context (10s timeout) with `items`, `$json`,
`$input.all()`, `$now` and `console.log` available. Return an array of items, a single object,
or nothing to pass data through.

---

## Expressions

Any parameter can reference data with `{{ … }}`. If the whole value is a single expression, the raw
type (number, object, boolean) is preserved; otherwise it is interpolated as text.

```js
{{ $json.customer.email }}
{{ $json.total * 1.09 }}
{{ $node["HTTP Request"].json.statusCode }}
{{ $now.toISOString() }}
{{ $items.length }}
{{ $env.USERNAME }}
```

| Variable | Meaning |
| --- | --- |
| `$json` | Current item's data |
| `$items` | All items reaching this node |
| `$itemIndex` | Index of the current item |
| `$node["Name"].json` | First output item of another node |
| `$now` / `$today` | Current timestamp / midnight |
| `$execution` | `{ id, mode, startedAt }` |
| `$workflow` | `{ id, name }` |
| `$env` | Environment variables |

---

## Triggers

### Webhooks

Activate the workflow (top-right **Active** switch), then call:

```bash
curl -X POST http://localhost:5678/webhook/audit \
  -H "Content-Type: application/json" \
  -d '{"event":"order.created","id":42}'
```

Both `/webhook/<path>` and `/webhook/<workflowId>/<path>` are accepted. The request arrives as a
single item with `body`, `query`, `headers`, `method`, `path` and `receivedAt`.

Response modes: **immediately** (`{ ok: true }`) or **when the workflow finishes** (whatever the
*Respond to Webhook* node returned, otherwise the last node's items).

### Schedules

Interval, cron (`*/15 * * * *`, `0 9 * * 1-5`) or a fixed daily time. The scheduler ticks every
15 seconds and only fires **Active** workflows.

---

## Credentials & security

- Credentials are encrypted with **AES-256-GCM** and written to `data/credentials.json`.
- The key is generated on first run in `data/.secret` (mode `600`) and never leaves the machine.
- Types: Header Auth, Basic Auth, Telegram Bot. HTTP Request and Telegram nodes can reference them.
- The server binds to `127.0.0.1` only — it is not reachable from your network.
- `data/` is in `.gitignore`. **Never commit it** — it holds your secrets and their key.

---

## Execution model

Items flow through a topological DAG. The engine records, per node: status, start time, duration,
items in/out, an output preview (first 100 items) and any error.

A failing node stops the run unless it has **Continue on fail** (the error is attached to the item and
the flow continues) or **Retry on fail** (configurable tries and delay). Every run is written to
`data/executions.json`; the last 200 are kept and browsable under **Executions**.

---

## Architecture

```
flowforge/
├─ server.js              HTTP server · REST API · webhook receivers · scheduler
├─ main.js                Electron entry point (desktop window)
├─ start.bat              one-click Windows launcher
├─ lib/
│  ├─ nodes.js            the 31 node definitions + execute functions
│  ├─ engine.js           topological DAG runner (branches, retries, timings)
│  ├─ expr.js             {{ expression }} evaluator (vm sandbox, 2s timeout)
│  ├─ conditions.js       operators shared by If / Switch / Filter
│  ├─ store.js            JSON persistence + AES-256-GCM credential vault
│  └─ templates.js        starter workflows
├─ public/
│  ├─ index.html          app shell
│  ├─ css/app.css         design system (dark, 4px scale)
│  └─ js/
│     ├─ editor.js        canvas: pan/zoom, bezier edges, ports, history
│     ├─ app.js           views, inspector, autosave, execution polling
│     ├─ forms.js         schema-driven parameter controls
│     ├─ api.js           REST client
│     └─ icons.js         inline SVG icon set
├─ docs/                  banner + screenshots
└─ data/                  your workflows, runs, credentials, key (gitignored)
```

The node schema is defined **once** in `lib/nodes.js`. The client receives it over
`/api/node-types` (with `execute` stripped), so the palette, the parameter forms and the runtime
can never drift apart. Adding a node means adding one object to one array.

---

## REST API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/bootstrap` | Everything the UI needs on load |
| `GET` | `/api/node-types` | Node schema |
| `GET` | `/api/workflows` | List workflows |
| `POST` | `/api/workflows` | Create workflow |
| `GET` | `/api/workflows/:id` | Read workflow |
| `PUT` | `/api/workflows/:id` | Save workflow |
| `DELETE` | `/api/workflows/:id` | Delete workflow |
| `POST` | `/api/workflows/:id/duplicate` | Duplicate |
| `POST` | `/api/workflows/:id/activate` | `{ "active": true }` |
| `POST` | `/api/workflows/:id/run` | Execute → `{ executionId }` |
| `POST` | `/api/workflows/:id/run-node` | Execute one node + its upstream chain |
| `GET` | `/api/executions?workflowId=` | Run history |
| `GET` | `/api/executions/:id` | Full run with steps |
| `GET` | `/api/credentials` | List credentials (no secrets) |
| `POST` | `/api/credentials` | Create credential |
| `POST` | `/api/import` | Import a workflow JSON |
| `POST` | `/api/templates/:id` | Instantiate a template |

---

## Keyboard shortcuts

| Keys | Action |
| --- | --- |
| `Ctrl` + `Enter` | Execute workflow |
| `Ctrl` + `S` | Save |
| `Ctrl` + `Z` / `Ctrl` + `Y` | Undo / redo |
| `Ctrl` + `D` | Duplicate selection |
| `Ctrl` + `A` | Select all |
| `Ctrl` + `K` | Search nodes |
| `Del` | Delete selection |
| `F` | Fit view |
| `Ctrl` + scroll | Zoom |
| `Shift` + drag | Marquee select |
| `Esc` | Close panel / clear selection |
| `?` | Shortcut cheat-sheet |

---

## Roadmap

- [ ] Persian (RTL) interface
- [ ] Light theme
- [ ] Minimap and node grouping
- [ ] Workflow versioning and diffing
- [ ] More nodes: SMTP, SQL, S3, OpenAI
- [ ] Import of n8n workflow JSON

---

## Contributing

Issues and pull requests are welcome. The codebase is small and dependency-free on purpose:
keep it that way. Run `npm start`, open the app, and check the browser console before submitting.

---

## License

[MIT](LICENSE) — use it, fork it, ship it.

<br>

---

<a id="persian"></a>

<div dir="rtl" align="right">

# فارسی

## فلو فورج (FlowForge)

**ساخت اتوماسیون با چیدن نود روی بوم؛ اجرای دستی، زمان‌بندی‌شده یا با وبهوک — کاملاً روی کامپیوتر خودتان.**

<p>
  <a href="#english">English</a> &nbsp;·&nbsp; <b>فارسی</b>
</p>

## چرا FlowForge؟

بیشتر ابزارهای اتوماسیون داده‌ی شما را در سرور خودشان می‌خواهند. FlowForge کاملاً محلی اجرا می‌شود:
یک پروسه‌ی Node.js، یک رابط وب و پوشه‌ی `data/` که مال خودتان است. بدون حساب کاربری، بدون تلمتری،
بدون داکر، بدون دیتابیس و **بدون هیچ وابستگی در زمان اجرا**.

مناسب کارهایی که یک برنامه‌نویس واقعاً خودکار می‌کند: گرفتن داده از یک API، تغییر شکل JSON،
شاخه‌بندی بر اساس شرط، نوشتن در فایل و اطلاع‌رسانی در چت — با دیدن دقیق این‌که در هر مرحله چه اتفاقی افتاده است.

| | |
| --- | --- |
| **ویرایشگر بوم** | کشیدن، اتصال، زوم، انتخاب چندگانه، Undo/Redo، انیمیشن اجرای زنده |
| **۳۱ نود** | تریگر، HTTP، کد، شاخه‌بندی، تبدیل داده، فایل، شل، چت |
| **تریگر واقعی** | وبهوک با مسیر دلخواه، زمان‌بندی cron / بازه‌ای / روزانه |
| **عبارات** | `{{ $json.field }}` در هر فیلد، جاوااسکریپت در نود Code |
| **رصدپذیری** | زمان هر نود، تعداد آیتم‌ها، ورودی/خروجی JSON، خطاها، تاریخچه کامل |
| **رمزنگاری** | AES-256-GCM با کلید محلی؛ هیچ چیزی به بیرون ارسال نمی‌شود |

## نمای برنامه

<img src="docs/screenshots/studio.png" alt="محیط FlowForge" width="100%">

## شروع سریع

**پیش‌نیاز:** Node.js نسخه ۱۸ یا بالاتر. چیز دیگری لازم نیست.

```bash
git clone <your-repo-url> flowforge
cd flowforge
npm start
```

سپس <http://localhost:5678> را باز کنید. اولین اجرا یک ورک‌فلوی نمونه می‌سازد؛
دکمه **Execute** (یا `Ctrl+Enter`) را بزنید تا خروجی را ببینید.

**ویندوز:** روی فایل **`start.bat`** دوبار کلیک کنید — سرور اجرا و مرورگر باز می‌شود.

**پنجره‌ی مستقل دسکتاپ (اختیاری):**

```bash
npm install     # نصب Electron
npm run app     # پنجره‌ی بومی، بدون مرورگر
npm run dist    # ساخت نصب‌کننده FlowForge-Setup-1.0.0.exe
```

**تغییر پورت:**

```bash
set PORT=8080 && npm start
```

## مفاهیم پایه

- **ورک‌فلو** — گرافی از نودها که در `data/workflows.json` ذخیره می‌شود.
- **آیتم (Item)** — واحد داده بین نودها: `{ json: { … } }`. بیشتر نودها برای هر آیتم یک‌بار اجرا می‌شوند.
- **پورت** — خروجی نود. نود `If` دو پورت `true` / `false` دارد، `Switch` برای هر قاعده یک پورت به‌علاوه‌ی
  fallback، و `Merge` دو ورودی.
- **اجرا (Execution)** — یک بار اجرای ورک‌فلو، همراه با وضعیت، زمان و خروجی هر مرحله.

## کتابخانه‌ی نودها — ۳۱ نود

- **تریگرها:** Manual Trigger · Schedule (بازه‌ای / cron / روزانه) · Webhook
- **هسته:** Edit Fields · Code (جاوااسکریپت) · Split Out · Aggregate · Sort · Limit · Remove Duplicates · Wait · Stop and Error · No Operation
- **منطق:** If · Switch · Filter · Merge
- **داده:** JSON · CSV · Date & Time · Crypto (هش / HMAC / base64 / UUID) · Regex
- **شبکه:** HTTP Request · Respond to Webhook
- **فایل و سیستم:** Read File · Write File · List Files · Execute Command
- **ارتباطات:** Telegram · Chat Webhook (اسلک / دیسکورد / تیمز)
- **یادداشت:** Sticky Note

نود **Code** جاوااسکریپت را در یک محیط ایزوله (با محدودیت ۱۰ ثانیه) اجرا می‌کند و
`items`، `$json`، `$input.all()`، `$now` و `console.log` در اختیار شماست.

## عبارات (Expressions)

هر پارامتر می‌تواند با `{{ … }}` به داده ارجاع بدهد. اگر کل مقدار یک عبارت باشد، نوع اصلی
(عدد، آبجکت، بولین) حفظ می‌شود؛ در غیر این صورت به متن تبدیل می‌شود.

```js
{{ $json.customer.email }}
{{ $json.total * 1.09 }}
{{ $node["HTTP Request"].json.statusCode }}
{{ $now.toISOString() }}
{{ $items.length }}
{{ $env.USERNAME }}
```

متغیرهای موجود: `$json` · `$items` · `$itemIndex` · `$node["نام نود"].json` · `$now` · `$today` ·
`$execution` · `$workflow` · `$env`

## تریگرها

**وبهوک:** ورک‌فلو را فعال کنید (کلید **Active** بالا سمت راست) و سپس:

```bash
curl -X POST http://localhost:5678/webhook/audit \
  -H "Content-Type: application/json" \
  -d '{"event":"order.created","id":42}'
```

هر دو مسیر `/webhook/<path>` و `/webhook/<workflowId>/<path>` پشتیبانی می‌شوند. درخواست به‌صورت یک آیتم با
`body`، `query`، `headers`، `method`، `path` و `receivedAt` در اختیار ورک‌فلو قرار می‌گیرد.

حالت پاسخ: **فوری** (`{ ok: true }`) یا **پس از پایان ورک‌فلو** (خروجی نود *Respond to Webhook*
یا آخرین نود).

**زمان‌بندی:** بازه‌ای، cron (`*/15 * * * *`، `0 9 * * 1-5`) یا ساعت مشخص روزانه.
زمان‌بند هر ۱۵ ثانیه بررسی می‌کند و فقط ورک‌فلوهای **فعال** را اجرا می‌کند.

## اعتبارنامه‌ها و امنیت

- اعتبارنامه‌ها با **AES-256-GCM** رمزنگاری و در `data/credentials.json` ذخیره می‌شوند.
- کلید در اولین اجرا در `data/.secret` (با دسترسی ۶۰۰) ساخته می‌شود و از دستگاه خارج نمی‌شود.
- انواع: Header Auth، Basic Auth، Telegram Bot.
- سرور فقط روی `127.0.0.1` گوش می‌دهد؛ از شبکه‌ی شما قابل دسترسی نیست.
- پوشه‌ی `data/` در `.gitignore` است. **هرگز آن را کامیت نکنید** — هم شامل رمزها و هم کلید رمزگشایی است.

## مدل اجرا

آیتم‌ها در یک گراف جهت‌دار (DAG) جریان پیدا می‌کنند. موتور اجرا برای هر نود ثبت می‌کند:
وضعیت، زمان شروع، مدت، تعداد ورودی/خروجی، پیش‌نمایش خروجی (۱۰۰ آیتم اول) و خطا.

خطای یک نود اجرا را متوقف می‌کند، مگر این‌که گزینه‌ی **Continue on fail** (خطا به آیتم می‌چسبد و ادامه می‌دهد)
یا **Retry on fail** (تعداد تلاش و فاصله‌ی قابل تنظیم) فعال باشد. هر اجرا در `data/executions.json`
ذخیره می‌شود؛ ۲۰۰ اجرای آخر نگه داشته می‌شوند و در بخش **Executions** قابل بررسی‌اند.

## ساختار پروژه

```
flowforge/
├─ server.js        سرور HTTP · REST API · وبهوک · زمان‌بند
├─ main.js          نقطه‌ی ورود Electron
├─ start.bat        اجرای یک‌کلیکی در ویندوز
├─ lib/             nodes · engine · expr · conditions · store · templates
├─ public/          index.html · css/app.css · js/{editor,app,forms,api,icons}
├─ docs/            بنر و تصاویر
└─ data/            ورک‌فلوها، اجراها، اعتبارنامه‌ها، کلید (در گیت نیست)
```

ساختار نودها فقط **یک‌بار** در `lib/nodes.js` تعریف شده است. کلاینت همان شِما را از
`/api/node-types` می‌گیرد (بدون تابع اجرا)، بنابراین پالت، فرم پارامترها و موتور اجرا
هرگز از هم جدا نمی‌افتند. افزودن یک نود یعنی افزودن یک آبجکت به یک آرایه.

## میان‌بُرهای صفحه‌کلید

- `Ctrl+Enter` اجرا · `Ctrl+S` ذخیره · `Ctrl+Z` / `Ctrl+Y` undo/redo
- `Ctrl+D` تکثیر · `Ctrl+A` انتخاب همه · `Ctrl+K` جستجوی نود
- `Del` حذف · `F` جا‌دادن کل گراف در دید · `Ctrl+Scroll` زوم
- `Shift+Drag` انتخاب مستطیلی · `Esc` بستن پنل · `?` راهنمای کلیدها

## نقشه‌ی راه

- [ ] رابط کاربری فارسی (راست‌به‌چپ)
- [ ] تم روشن
- [ ] مینی‌مپ و گروه‌بندی نودها
- [ ] نسخه‌بندی ورک‌فلو و مقایسه‌ی تغییرات
- [ ] نودهای بیشتر: SMTP، SQL، S3، OpenAI
- [ ] ورود ورک‌فلوهای n8n

## مشارکت

ایشو و پول‌ریکوئست خوش‌آمد است. کد بی‌وابستگی و کوچک نگه داشته شده — همین‌طور بمانَد.
قبل از ارسال، `npm start` را اجرا کنید و کنسول مرورگر را بررسی کنید.

## مجوز

[MIT](LICENSE)

</div>
