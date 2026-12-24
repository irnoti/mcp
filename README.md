<div align="center">

<img src="logo.png" alt="IRNoti" width="96" height="96">

# IRNoti MCP Server

**پیامک، کد تأیید (OTP) و خدمات ارتباطی ایران، از داخل دستیار هوش مصنوعی**

[راهنمای کامل](https://irnoti.com/mcp-server) · [مستندات API](https://irnoti.com/docs) · [ساخت کلید](https://irnoti.com/panel/api-keys) · [English](README.en.md)

</div>

<div dir="rtl">

سرور MCP رسمی [ایران ناتیفیکیشن](https://irnoti.com)، دستیار هوش مصنوعی شما (Claude، Cursor، VS Code و هر ابزار سازگار با MCP) را به حساب IRNoti وصل می‌کند. سرور روی زیرساخت ماست و **چیزی نصب نمی‌کنید**.

این مخزن فقط راهنمای اتصال و فایل معرفی سرور (`server.json`) است و کد پلتفرم در آن نیست.

| نشانی | کاربرد |
|---|---|
| `https://irnoti.com/mcp` | سرور اصلی؛ ورود با OAuth یا کلید API |
| `https://irnoti.com/mcp/public` | بدون ورود؛ فقط مستندات و راهنماها |

نوع اتصال: Streamable HTTP

## شروع سریع

۱. در [پنل ← کلیدهای API](https://irnoti.com/panel/api-keys) یک کلید بسازید. برای آزمایش، کلید **Sandbox** بگیرید: رایگان است و پیام واقعی نمی‌فرستد.

۲. سرور را به ابزار خودتان اضافه کنید و به‌جای `YOUR_API_KEY` کلیدتان را بگذارید.

### Claude Code

</div>

```bash
claude mcp add --transport http irnoti https://irnoti.com/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

<div dir="rtl">

### claude.ai

در تنظیمات، بخش Connectors، یک custom connector با نشانی `https://irnoti.com/mcp` بسازید. کلید لازم نیست؛ با حساب IRNoti وارد می‌شوید و دسترسی‌ها را خودتان انتخاب می‌کنید.

### Cursor

فایل `.cursor/mcp.json`:

</div>

```json
{
  "mcpServers": {
    "irnoti": {
      "url": "https://irnoti.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

<div dir="rtl">

### VS Code

فایل `.vscode/mcp.json` (کلید هنگام اتصال پرسیده می‌شود و در فایل نمی‌ماند):

</div>

```json
{
  "inputs": [
    { "type": "promptString", "id": "irnoti-key", "description": "IRNoti API key", "password": true }
  ],
  "servers": {
    "irnoti": {
      "type": "http",
      "url": "https://irnoti.com/mcp",
      "headers": { "Authorization": "Bearer ${input:irnoti-key}" }
    }
  }
}
```

<div dir="rtl">

### Claude Desktop

فایل `claude_desktop_config.json` (به Node.js نیاز دارد):

</div>

```json
{
  "mcpServers": {
    "irnoti": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://irnoti.com/mcp", "--header", "Authorization:${AUTH_HEADER}"],
      "env": { "AUTH_HEADER": "Bearer YOUR_API_KEY" }
    }
  }
}
```

<div dir="rtl">

## چه بپرسیم؟

- موجودی حسابم چقدر است؟
- هزینهٔ ارسال این متن به ۳ شماره را حساب کن و بعد از تأیید من بفرست.
- یک کد تأیید برای این شماره بفرست و وضعیتش را بگو.
- آخرین پیامک‌ها و وضعیت تحویلشان را نشان بده.
- می‌خواهم ویجت گفتگو روی سایتم بگذارم؛ قدم‌به‌قدم راهنمایی کن.

## ابزارها

ابزارهای دارای ⚠️ چیزی را تغییر می‌دهند یا ممکن است هزینه داشته باشند.

### حساب و پیامک

| ابزار | کار |
|---|---|
| `get_balance` | موجودی کیف پول و اعتبار پیامک |
| `list_sender_lines` | خطوط قابل استفاده برای ارسال |
| `quote_sms` | محاسبهٔ هزینه بدون ارسال |
| `send_sms` ⚠️ | ارسال پیامک، حداکثر ۱۰۰ گیرنده در هر فراخوانی |
| `send_pattern_sms` ⚠️ | ارسال پیامک الگو به یک شماره |
| `list_messages` | آخرین پیامک‌ها و وضعیت هرکدام |
| `get_message` | جزئیات و وضعیت یک پیامک |

### کد تأیید (OTP)

| ابزار | کار |
|---|---|
| `send_otp` ⚠️ | ساخت و ارسال کد تأیید |
| `get_otp_session` | وضعیت یک جلسهٔ تأیید |
| `cancel_otp` ⚠️ | لغو جلسهٔ تأییدنشده |

### خدمات دیگر (VoIP، ایمیل، ربات‌ساز، پوش، مخاطبین و…)

| ابزار | کار |
|---|---|
| `list_api_services` | فهرست خدمات |
| `search_api_operations` | جست‌وجوی عملیات |
| `describe_api_operation` | شرح یک عملیات و دسترسی لازم آن |
| `call_api_operation` ⚠️ | اجرای عملیات؛ هر تغییری `confirm` می‌خواهد |

### مستندات و راهنما (بدون کلید در `/mcp/public`)

| ابزار | کار |
|---|---|
| `list_api_endpoints` | فهرست endpointهای مستند |
| `get_api_endpoint` | پارامترها، نمونه‌ها و خطاهای یک endpoint |
| `find_roadmap` | پیدا کردن راهنمای قدم‌به‌قدم یک کار |
| `get_roadmap` | متن کامل یک راهنما |
| `get_site_summary` | خلاصهٔ خدمات سایت |

## هزینه و امنیت

- خود سرور MCP رایگان است؛ ارسال واقعی با تعرفهٔ معمول از اعتبار حساب کم می‌شود.
- دسترسی، IP مجاز، احراز هویت و سقف نرخ، همان‌هایی است که برای کلید شما در API اعمال می‌شود. فقط دسترسی‌های لازم را به کلید بدهید.
- کلید را در گفتگو یا مخزن عمومی نگذارید. اگر لو رفت، همان لحظه در پنل غیرفعالش کنید.
- پیش از تأیید ارسال، متن و گیرنده‌ها را خودتان بررسی کنید.

## رفع اشکال

| مشکل | راه‌حل |
|---|---|
| خطای ۴۰۱ | کلید فرستاده نشده، اشتباه است یا باطل شده. `/mcp` بدون ورود همیشه ۴۰۱ می‌دهد. |
| خطای ۴۰۳ | کلید دسترسی لازم را ندارد یا IP شما در فهرست مجاز آن نیست. |
| فقط مستندات کار می‌کند | نشانی را از `/mcp/public` به `/mcp` تغییر دهید و کلید بگذارید. |

## مجوز

محتوای این مخزن با مجوز [MIT](LICENSE) منتشر شده است. نام و لوگوی IRNoti و خود سرویس شامل این مجوز نیستند.

</div>
