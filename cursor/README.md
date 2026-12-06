# clean-code برای Cursor (v1.0)

نسخه‌ی مناسب‌سازی‌شده‌ی اسکیل [clean-code](https://github.com/SinaFtpAi/clean-code-skill) اثر [سینا فتح‌پور](https://github.com/SinaFtpAi) برای Cursor. هدفش این است که کد برای agent ارزان و قابل‌اعتماد بماند: ساختار لایه‌ای، config معتبر، typing سخت‌گیرانه، و بدون dead code.

اصل کار همان هشت قانون سیناست؛ پیش‌فرض‌های سفت‌وسخت برای فرانت و اپ‌های کوچک نرم‌تر شده‌اند.

## هشت قانون (خلاصه)

1. **Separation of concerns.** لایه‌ها: entry → service → repository/client → model. منطق خالص از I/O جدا بماند.
2. **Facade برای سرویس‌های بزرگ.** فراخوان‌ها فقط از یک ورودی (module یا class) استفاده کنند.
3. **هیچ چیز hard-code نشود.** مقدارهای قابل‌تغییر در config معتبر (YAML، JSON یا `.env`) باشند؛ secretها در environment.
4. **Typing سخت‌گیرانه.** بدون `any`. در JS بدون TypeScript: `// @ts-check`، JSDoc و `node --check`.
5. **Functions و classes.** در JS/React اولویت با function و module است؛ class فقط وقتی state یا DI واقعاً لازم است.
6. **Lint و format و typecheck سخت‌گیرانه.** یک دستور `check`، نسخه‌ی ابزارها pin شده، بدون `npx`/`uvx`/`@latest` بدون نسخه.
7. **کامنت برای «چرا».** مستند فقط روی public API (در Python با Google style).
8. **بدون dead code و کد comment‌شده.** قبل از ویرایش ثابت کن هنوز استفاده می‌شود؛ dead code را آپدیت نکن.

## چرا rule همیشه روشن است؟

طبق [داک Rules کرسر](https://cursor.com/docs/rules)، اگر در frontmatter یک فایل `.mdc` مقدار `alwaysApply: true` باشد، آن rule در شروع هر chat به context اضافه می‌شود.

قانون‌های اصلی را در `.cursor/rules/clean-code.mdc` کوتاه نگه داشتیم (حدود ۲۶ خط) تا هزینه‌ی همیشه روشن بودنش کم بماند. جزئیات زبانی به ruleهای glob رفته‌اند و گردش‌کار audit در skill است تا فقط وقتی لازم است بارگذاری شود.

گزینه‌ی «Apply Intelligently» (فقط `description`، بدون `alwaysApply`) را انتخاب نکردیم، چون ممکن است agent در یک تغییر معمولی قانون‌ها را نیاورد؛ در حالی که هدف همین بسته این است که هر تغییر از همین قواعد پیروی کند.

## نصب در یک repo

این بسته برای **Agents Window** کرسر (چت Agent داخل ادیتور) نوشته شده: project rules در `.cursor/rules/*.mdc` و skill در `.cursor/skills/`.

1. پوشه‌ی `.cursor` این بسته را به ریشه‌ی پروژه کپی کن. اگر `.cursor` از قبل هست، فایل‌ها را merge کن، نه اینکه کل پوشه را جایگزین کنی:

```bash
# از داخل پوشه‌ی بازشده‌ی این بسته
mkdir -p /path/to/your-repo/.cursor/rules /path/to/your-repo/.cursor/skills
cp .cursor/rules/clean-code.mdc .cursor/rules/clean-code-ts.mdc .cursor/rules/clean-code-py.mdc /path/to/your-repo/.cursor/rules/
cp -R .cursor/skills/clean-code /path/to/your-repo/.cursor/skills/
```

2. قطعه‌ی `AGENTS.md.snippet.md` را به `AGENTS.md` ریشه‌ی پروژه اضافه کن (اگر فایل نیست، بساز). طبق داک کرسر، `AGENTS.md` را هم Agents Window و هم Terminal UI می‌خوانند. دستورات خاص‌تر در `AGENTS.md`های تو در تو اولویت دارند.

3. فایل‌ها را commit کن تا برای کل تیم در همین repo بمانند.

برای استفاده‌ی سراسری روی همین ماشین، طبق [داک Skills](https://cursor.com/docs/context/skills) می‌توانی skill را در `~/.cursor/skills/clean-code/` هم بگذاری. Ruleهای always-on از نوع Project Rules هستند و باید در `.cursor/rules` همان repo باشند؛ User Rules از Customize → Rules تنظیم می‌شوند.

این بسته با `vibe-code-audit` تداخلی ندارد و می‌توانند کنار هم در `.cursor` باشند.

## استفاده در Cursor

- **روزمره:** rule همیشه روشن (`clean-code.mdc`) در هر chat اعمال می‌شود. وقتی فایل‌های JS/TS یا Python در context باشند، rule همان زبان هم خودکار می‌آید.
- **اشاره‌ی دستی به rule:** در چت می‌توانی rule را با `@clean-code` صدا بزنی (طبق داک، ruleها با `@` ذکر می‌شوند؛ مثلاً `@clean-code`).
- **Audit یا پاکسازی:** در چت Agent بنویس `/` و skill را با نام `clean-code` انتخاب کن (طبق داک: `/clean-code`). یا از Agent بخواه codebase را با اسکیل clean-code بررسی یا پاکسازی کند. description اسکیل طوری نوشته شده که برای audit و cleanup بیاید، نه برای هر خط کد.
- برای این که skill تا آخر نشست در context بماند، طبق داک می‌توانی آن را به‌صورت Custom Mode با Option+Enter (Mac) یا Alt+Enter (Windows) فعال کنی.

Agent باید قبل از تغییر، استفاده شدن کد را ثابت کند؛ اگر کد dead به نظر برسد، آپدیتش نکند و به تو بگوید.

## فایل‌ها

```
README.md
LICENSE
AGENTS.md.snippet.md
.cursor/rules/clean-code.mdc          هسته‌ی هشت قانون، alwaysApply: true
.cursor/rules/clean-code-ts.mdc       جزئیات JS/TS/React، glob
.cursor/rules/clean-code-py.mdc       جزئیات Python، glob
.cursor/skills/clean-code/SKILL.md    گردش‌کار audit، cleanup و پروژه‌ی جدید
.cursor/skills/clean-code/references/
  architecture.md
  config.md
  dead-code.md
  docstrings.md
  typing-and-linting.md
```

## تفاوت با نسخه‌ی اصلی (Claude Code)

- قالب Cursor: Project Rules (`.mdc`) + Agent Skill (`.cursor/skills`) + قطعه‌ی `AGENTS.md`. به جای `CLAUDE.md`.
- Config می‌تواند YAML، JSON یا `.env` باشد، نه فقط YAML.
- در JS/React اولویت با function و module است، نه class برای هر چیز.
- Docstring فقط روی public API.
- مسیر سبک برای JS بدون TypeScript.
- نسخه‌ی ابزارها باید pin شود؛ نسبت به `npx`/`uvx`/`@latest` بدون نسخه هشدار داده شده.
- قانون صریح: dead code را ویرایش نکن؛ اول ثابت کن هنوز استفاده می‌شود.
- به اپ بدون dependency ابزار سنگین (zod، knip، YAML parser، TypeScript) تحمیل نمی‌شود.

## اعتبار و مجوز

اقتباسی از اسکیل clean-code اثر سینا فتح‌پور، منتشرشده با مجوز MIT.

- ریپوی اصلی: https://github.com/SinaFtpAi/clean-code-skill
- فورک نگهداری‌شده: https://github.com/myai6659/clean-code-skill

متن کامل مجوز در فایل [LICENSE](LICENSE) آمده است. Copyright (c) 2026 Sina Fathpour.

این بسته‌ی Cursor را بدون تأیید صریح به GitHub push نکن.

## نکته درباره‌ی Terminal UI

طبق داک کرسر، Agents Window فایل‌های `.mdc` داخل `.cursor/rules` را می‌خواند؛ Terminal UI آن‌ها را نمی‌خواند و به‌جای آن `*.md` در `.grok/rules/` را بار می‌کند. `AGENTS.md` را هر دو سطح می‌خوانند. این نسخه فایل `.grok/rules` ندارد؛ اگر با Terminal UI کار می‌کنی، همان قطعه‌ی `AGENTS.md` را در ریشه‌ی پروژه بگذار.
