---
tags: [python, telegram, claude-api]
date: 2026-12-16
---

# Bot Telegram dengan Claude Sonnet (Python)

Panduan membuat bot Telegram pribadi yang menjawab pesan memakai Claude Sonnet 5.5 dan mengingat percakapan sebelumnya.

```text
Pesan Telegram -> bot.py (long polling) -> Claude API -> balasan Telegram
```

Bot mengambil pesan dari Telegram dengan long polling, jadi bisa berjalan di laptop tanpa domain, webhook, atau tunnel.

> Kode diuji pada Python 3.15 dengan Telegram dan Claude tiruan. Koneksi ke layanan aslinya belum diuji.

## Prasyarat

- Python 3.10 atau lebih baru.
- Akun Telegram.
- Akun [Claude Console](https://platform.claude.com) yang memiliki kredit API. Akun dan tagihannya terpisah dari langganan claude.ai.

## 1. Buat bot di Telegram

1. Buka [@BotFather](https://t.me/BotFather) di Telegram.
2. Kirim `/newbot`, lalu isi nama dan username. Username harus berakhiran `bot`.
3. Simpan token yang diberikan.

Siapa pun yang memegang token bisa mengendalikan bot. Jika token bocor, buat token baru dengan `/revoke` di BotFather.

## 2. Siapkan project

```bash
mkdir -p ~/sandbox/telegram-claude-bot
cd ~/sandbox/telegram-claude-bot
python3 -m venv .venv
source .venv/bin/activate
pip install python-telegram-bot==22.8 anthropic==2.21.0 python-dotenv==1.2.4
```

Buat file `.env`:

```dotenv
TELEGRAM_BOT_TOKEN=isi-token-dari-botfather
ALLOWED_USER_IDS=
```

`ALLOWED_USER_IDS` dibiarkan kosong dulu dan diisi pada langkah 5.

Buat juga `.gitignore` agar token tidak ikut ter-commit:

```text
.env
.venv/
__pycache__/
```

## 3. Hubungkan ke Claude

Di laptop sendiri, cara yang disarankan adalah login lewat browser. Tidak perlu membuat API key, dan SDK menemukan login ini secara otomatis.

```bash
brew install anthropics/tap/ant
ant auth login
ant models list
```

Perintah terakhir gratis dan memastikan login diterima. Untuk OS selain macOS, lihat [panduan instalasi CLI](https://platform.claude.com/docs/en/cli-sdks-libraries/cli/quickstart).

Alternatifnya, buat API key di [Claude Console](https://platform.claude.com/keys/api-keys) dan tambahkan ke `.env`. Cara ini juga yang dipakai jika bot berjalan di server.

```dotenv
ANTHROPIC_API_KEY=isi-api-key
```

Pilih salah satu. Jika keduanya ada, API key yang dipakai.

> Login `ant` juga bisa dipakai oleh Claude Code. Jika Claude Code memperingatkan bahwa login-nya akan habis, jalankan `/login` dulu. Jika tidak, Claude Code bisa beralih ke login ini dan pemakaiannya ditagih ke akun Console.

## 4. Tulis bot.py

```python
import asyncio
import logging
import os
from collections import defaultdict

import anthropic
from dotenv import load_dotenv
from telegram import Bot, Update
from telegram.constants import ChatAction, MessageLimit
from telegram.error import TelegramError
from telegram.ext import (
    Application,
    CommandHandler,
    ContextTypes,
    MessageHandler,
    filters,
)

load_dotenv()

logging.basicConfig(
    format="%(asctime)s %(levelname)s %(name)s: %(message)s", level=logging.INFO
)
# Log INFO httpx memuat URL Telegram yang berisi token bot.
logging.getLogger("httpx").setLevel(logging.WARNING)
logger = logging.getLogger("bot")

MODEL = "claude-sonnet-5-5"
EFFORT = "low"
MAX_TOKENS = 16000
MAX_TURNS = 10  # jumlah tanya jawab terakhir yang diingat per chat

SYSTEM_PROMPT = (
    "Kamu adalah asisten di Telegram. Jawab dalam bahasa yang dipakai pengguna, "
    "singkat dan jelas. Tulis teks biasa tanpa format Markdown."
)

ALLOWED_USER_IDS = {
    int(user_id)
    for user_id in os.getenv("ALLOWED_USER_IDS", "").split(",")
    if user_id.strip()
}

claude = anthropic.AsyncAnthropic()

# Riwayat percakapan per chat. Hilang saat bot dimatikan.
histories: dict[int, list[dict]] = defaultdict(list)


class ClaudeRefused(Exception):
    """Claude menolak menjawab permintaan."""


def is_allowed(update: Update) -> bool:
    return update.effective_user.id in ALLOWED_USER_IDS


def split_text(text: str, limit: int = MessageLimit.MAX_TEXT_LENGTH) -> list[str]:
    """Pecah teks panjang, sebisa mungkin di akhir baris."""
    parts = []
    while len(text) > limit:
        cut = text.rfind("\n", 0, limit)
        if cut <= 0:
            cut = limit
        parts.append(text[:cut])
        text = text[cut:].lstrip("\n")
    if text.strip():
        parts.append(text)
    return parts


async def ask_claude(chat_id: int, text: str) -> str:
    """Kirim pesan beserta riwayatnya, lalu simpan jawabannya."""
    messages = histories[chat_id] + [{"role": "user", "content": text}]

    response = await claude.beta.messages.create(
        model=MODEL,
        max_tokens=MAX_TOKENS,
        system=SYSTEM_PROMPT,
        output_config={"effort": EFFORT},
        betas=["server-side-fallback-2026-07-01"],
        fallbacks="default",
        messages=messages,
    )

    if response.stop_reason == "refusal":
        raise ClaudeRefused

    answer = "".join(block.text for block in response.content if block.type == "text")
    if not answer.strip():
        return "Claude tidak mengembalikan jawaban. Coba ubah pertanyaannya."

    # Riwayat baru disimpan setelah Claude berhasil menjawab.
    messages.append({"role": "assistant", "content": answer})
    histories[chat_id] = messages[-2 * MAX_TURNS :]
    return answer


async def keep_typing(bot: Bot, chat_id: int) -> None:
    """Telegram mematikan indikator setelah 5 detik, jadi kirim berulang."""
    while True:
        try:
            await bot.send_chat_action(chat_id, ChatAction.TYPING)
        except TelegramError:
            pass  # indikator gagal tidak boleh menggagalkan jawaban
        await asyncio.sleep(4)


async def start(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    user_id = update.effective_user.id
    if is_allowed(update):
        text = "Halo! Kirim pertanyaan apa saja. Ketik /reset untuk memulai dari awal."
    else:
        text = f"Bot ini privat. User ID Anda: {user_id}"
    await update.message.reply_text(text)


async def reset(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    if not is_allowed(update):
        return
    histories.pop(update.effective_chat.id, None)
    await update.message.reply_text("Riwayat percakapan sudah dihapus.")


async def chat(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    if not is_allowed(update):
        logger.warning("Ditolak: user %s", update.effective_user.id)
        return

    chat_id = update.effective_chat.id
    typing = asyncio.create_task(keep_typing(context.bot, chat_id))

    try:
        answer = await ask_claude(chat_id, update.message.text)
    except ClaudeRefused:
        answer = "Claude tidak dapat menjawab permintaan itu."
    except anthropic.AuthenticationError:
        logger.error("Kredensial Claude tidak valid")
        answer = "Bot belum terhubung ke Claude. Periksa kredensialnya."
    except anthropic.RateLimitError:
        answer = "Terlalu banyak permintaan. Coba lagi sebentar lagi."
    except anthropic.APIStatusError as error:
        logger.error("Claude API %s: %s", error.status_code, error.message)
        answer = "Claude sedang bermasalah. Coba lagi nanti."
    except anthropic.APIConnectionError:
        logger.error("Tidak dapat terhubung ke Claude API")
        answer = "Koneksi ke Claude gagal. Coba lagi nanti."
    finally:
        typing.cancel()

    for part in split_text(answer):
        await update.message.reply_text(part)


async def on_error(update: object, context: ContextTypes.DEFAULT_TYPE) -> None:
    logger.error("Error saat memproses update", exc_info=context.error)


def main() -> None:
    app = Application.builder().token(os.environ["TELEGRAM_BOT_TOKEN"]).build()
    private = filters.ChatType.PRIVATE & filters.UpdateType.MESSAGE
    app.add_handler(CommandHandler("start", start, filters=private))
    app.add_handler(CommandHandler("reset", reset, filters=private))
    app.add_handler(MessageHandler(private & filters.TEXT & ~filters.COMMAND, chat))
    app.add_error_handler(on_error)
    app.run_polling(allowed_updates=[Update.MESSAGE])


if __name__ == "__main__":
    main()
```

### Penjelasan

- **Akses dibatasi.** Hanya user ID di `ALLOWED_USER_IDS` yang diteruskan ke Claude. Jika daftarnya kosong, semua orang ditolak. Tanpa pembatasan ini, siapa pun yang menemukan bot bisa menghabiskan kredit API. Bot juga hanya merespons chat pribadi, bukan grup.
- **Riwayat dikirim ulang.** Claude API tidak menyimpan percakapan, jadi `ask_claude` mengirim riwayat bersama setiap pesan baru. Hanya 10 tanya jawab terakhir yang disimpan agar biaya tidak terus naik.
- **Riwayat hanya berisi teks.** Sonnet 5.5 juga mengembalikan blok `thinking`. Blok itu tidak disimpan karena bisa menjadi tidak valid ketika riwayat lama dipangkas. Karena itu pula jawaban dibaca berdasarkan `block.type`, bukan `content[0]`.
- **Error tidak merusak riwayat.** Pesan baru disimpan setelah Claude berhasil menjawab.
- **Effort `low`.** Cocok untuk obrolan karena lebih cepat dan hemat. Jangan menambahkan `temperature` atau `thinking: {"type": "disabled"}`; keduanya ditolak Sonnet 5.5 dengan error 400.
- **Fallback saat ditolak.** Filter keamanan Claude kadang menolak permintaan. Dengan `fallbacks="default"`, API mencoba lagi dengan model lain yang direkomendasikan, dan pemakaiannya ditagih sesuai tarif model itu. Fitur ini masih beta. Untuk mematikannya, hapus baris `betas` dan `fallbacks`, lalu ganti `claude.beta.messages` menjadi `claude.messages`.
- **Pesan panjang dipecah.** Telegram membatasi satu pesan hingga 4096 karakter.

## 5. Jalankan dan coba

```bash
python bot.py
```

1. Buka bot di Telegram dan kirim `/start`. Bot membalas dengan user ID Anda.
2. Isi ID itu di `.env`, misalnya `ALLOWED_USER_IDS=123456789`. Pisahkan dengan koma jika lebih dari satu.
3. Hentikan bot dengan `Ctrl+C`, lalu jalankan lagi.
4. Kirim `Nama saya Budi`, lalu `Siapa nama saya?`. Bot seharusnya ingat.
5. Kirim `/reset`, lalu tanyakan lagi. Bot seharusnya tidak tahu.

## Penyesuaian

| Ingin mengubah | Ubah |
|---|---|
| Gaya dan peran bot | `SYSTEM_PROMPT` |
| Kedalaman berpikir | `EFFORT`: `low`, `medium`, `high`, `xhigh`, `max` |
| Panjang ingatan | `MAX_TURNS` (minimal 1) |

### Perkiraan biaya

Tarif Sonnet 5.5 per 16 Desember 2026 adalah $2 per 1 juta token input dan $10 per 1 juta token output. Contohnya, satu jawaban dengan 3.000 token input (termasuk riwayat) dan 500 token output:

```text
(3.000 x $2 + 500 x $10) / 1.000.000 = $0,011
```

Token yang dipakai untuk berpikir dihitung sebagai output.

## Troubleshooting

| Gejala | Penyebab dan solusi |
|---|---|
| `KeyError: 'TELEGRAM_BOT_TOKEN'` | `.env` belum ada atau variabelnya belum diisi. |
| `InvalidToken` | Token bot salah. Salin ulang dari BotFather. |
| Bot diam, log berisi `Ditolak: user ...` | ID itu belum ada di `ALLOWED_USER_IDS`, atau bot belum dijalankan ulang. |
| Bot diam, log berisi `Could not resolve authentication method` | Kredensial Claude tidak ditemukan. Ulangi langkah 3. |
| "Bot belum terhubung ke Claude" | Kredensial ada tetapi ditolak. Periksa API key, atau jalankan `ant auth status`. |
| "Claude sedang bermasalah" | Lihat detailnya di log. Jika tertulis `credit balance is too low`, isi kredit di Console. |
| "Terlalu banyak permintaan" | Terkena rate limit. Tunggu sebentar. |
| `Conflict: terminated by other getUpdates request` | Bot yang sama berjalan di dua tempat. Hentikan salah satunya. |

## Batasan

- Riwayat disimpan di memori, jadi hilang saat bot dimatikan. Simpan ke SQLite jika perlu permanen.
- Pesan diproses satu per satu. Ini cukup untuk pemakaian pribadi, tetapi pengguna lain harus menunggu giliran.
- Bot hanya membaca teks, bukan foto, suara, atau dokumen.
- Bot berhenti saat terminal ditutup. Agar terus berjalan, pasang di server, misalnya dengan systemd.

## Referensi

- [Telegram Bot Features](https://core.telegram.org/bots/features)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [python-telegram-bot](https://docs.python-telegram-bot.org/en/stable/)
- [Claude: daftar model](https://platform.claude.com/docs/en/about-claude/models/overview)
- [Claude: effort](https://platform.claude.com/docs/en/build-with-claude/effort)
- [Claude: refusal dan fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback)
- [Claude: harga](https://platform.claude.com/docs/en/about-claude/pricing)
