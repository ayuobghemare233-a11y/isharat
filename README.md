import time
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

SYMBOLS = ["BTCUSDT", "ETHUSDT", "SOLUSDT", "PAXGUSDT"]
INTERVAL = "5m"
TELEGRAM_TOKEN = "ضع_التوكن_الجديد_هنا"
TELEGRAM_CHAT_ID = "9103915284"
URL = "https://data-api.binance.vision/api/v3/klines"

session = requests.Session()
retries = Retry(total=3, backoff_factor=1, status_forcelist=[429, 500, 502, 503, 504])
session.mount("https://", HTTPAdapter(max_retries=retries))


def ema(vals, n):
    k = 2 / (n + 1)
    out = [vals[0]]
    for v in vals[1:]:
        out.append(v * k + out[-1] * (1 - k))
    return out


def rsi(vals, n=14):
    if len(vals) < n + 1:
        return [50.0] * len(vals)
    gains, losses = [], []
    for i in range(1, len(vals)):
        d = vals[i] - vals[i - 1]
        gains.append(max(d, 0.0))
        losses.append(max(-d, 0.0))
    avg_g = sum(gains[:n]) / n
    avg_l = sum(losses[:n]) / n
    out = [50.0] * n
    rs = avg_g / avg_l if avg_l else 100
    out.append(100 - 100 / (1 + rs))
    for i in range(n, len(gains)):
        avg_g = (avg_g * (n - 1) + gains[i]) / n
        avg_l = (avg_l * (n - 1) + losses[i]) / n
        rs = avg_g / avg_l if avg_l else 100
        out.append(100 - 100 / (1 + rs))
    return out


def send_tg(text):
    try:
        r = session.post(
            f"https://api.telegram.org/bot{TELEGRAM_TOKEN}/sendMessage",
            json={
                "chat_id": TELEGRAM_CHAT_ID,
                "text": text,
                "parse_mode": "HTML",
                "disable_web_page_preview": True,
            },
            timeout=10,
        )
        if r.status_code != 200:
            print("فشل Telegram:", r.text)
    except Exception as e:
        print("خطأ إرسال Telegram:", e)


def get_klines(sym):
    r = session.get(
        URL,
        params={"symbol": sym, "interval": INTERVAL, "limit": 500},
        timeout=10,
    )
    r.raise_for_status()
    return r.json()


def candle_shape(open_p, close_p):
    """يرجع شكل الشمعة ونسبة الجسم"""
    body = close_p - open_p
    if body > 0:
        return "🟢 صاعدة", body
    elif body < 0:
        return "🔴 هابطة", body
    else:
        return "⚪ دوجي (محايدة)", 0.0


def main():
    send_tg("✅ <b>تم تشغيل بوت مراقبة الشموع</b>\nسيصلك شكل كل شمعة مغلقة على " + INTERVAL)
    last_close = {}

    while True:
        try:
            now_ms = int(time.time() * 1000)
            for sym in SYMBOLS:
                klines = [x for x in get_klines(sym) if x[6] < now_ms - 1000]
                if len(klines) < 210:
                    continue

                closes = [float(x[4]) for x in klines]
                opens = [float(x[1]) for x in klines]

                e9 = ema(closes, 9)
                e21 = ema(closes, 21)
                e200 = ema(closes, 200)
                r14 = rsi(closes, 14)

                i = len(closes) - 1
                close_ts = klines[i][6]

                if last_close.get(sym) == close_ts:
                    continue
                last_close[sym] = close_ts

                shape, body = candle_shape(opens[i], closes[i])

                # إشارة قوية إن تحققت الشروط
                signal = ""
                if (e9[i - 1] <= e21[i - 1] and e9[i] > e21[i]
                        and r14[i] > 50 and closes[i] > e200[i]):
                    signal = "\n🚀 <b>إشارة شراء قوية</b>"
                elif (e9[i - 1] >= e21[i - 1] and e9[i] < e21[i]
                        and r14[i] < 50 and closes[i] < e200[i]):
                    signal = "\n⚠️ <b>إشارة بيع قوية</b>"

                send_tg(
                    f"<b>{sym}</b> ({INTERVAL}) — شمعة مغلقة\n"
                    f"الشكل: <b>{shape}</b>\n"
                    f"الافتتاح: <code>{opens[i]:.2f}</code>\n"
                    f"الإغلاق: <code>{closes[i]:.2f}</code>\n"
                    f"حجم الجسم: <code>{body:+.2f}</code>\n"
                    f"EMA9: {e9[i]:.2f} | EMA21: {e21[i]:.2f}\n"
                    f"RSI14: {r14[i]:.2f}"
                    f"{signal}"
                )
        except Exception as e:
            print("خطأ:", e)
        time.sleep(25)


if __name__ == "__main__":
    main()
