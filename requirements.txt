import json
from datetime import datetime, timezone, timedelta
import yfinance as yf

JST = timezone(timedelta(hours=9))

ITEMS = [
    # ETF
    {"symbol":"2644.T", "name":"2644 GX半導体日株ETF", "group":"ETF", "role":"設備投資寄り"},
    {"symbol":"282A.T", "name":"282A GX半導体TOP10", "group":"ETF", "role":"半導体集中"},
    {"symbol":"2631.T", "name":"NASDAQ100 ETF", "group":"ETF", "role":"米ハイテク温度計"},
    # Japan equipment / related
    {"symbol":"8035.T", "name":"東京エレクトロン", "group":"設備投資", "role":"製造装置・最重要"},
    {"symbol":"7735.T", "name":"SCREEN", "group":"設備投資", "role":"洗浄装置"},
    {"symbol":"6146.T", "name":"ディスコ", "group":"設備投資", "role":"切断・研削"},
    {"symbol":"6525.T", "name":"KOKUSAI ELECTRIC", "group":"設備投資", "role":"成膜装置"},
    {"symbol":"3436.T", "name":"SUMCO", "group":"材料", "role":"シリコンウェハ"},
    {"symbol":"6920.T", "name":"レーザーテック", "group":"設備投資", "role":"EUV検査"},
    {"symbol":"6857.T", "name":"アドバンテスト", "group":"AI需要", "role":"半導体テスター"},
    {"symbol":"6723.T", "name":"ルネサス", "group":"AI需要", "role":"ロジック・車載"},
    {"symbol":"285A.T", "name":"キオクシア", "group":"メモリ", "role":"NAND"},
    # Global
    {"symbol":"ASML", "name":"ASML", "group":"設備投資", "role":"EUV露光装置"},
    {"symbol":"TSM", "name":"TSMC ADR", "group":"AI需要", "role":"先端ロジック"},
    {"symbol":"NVDA", "name":"NVIDIA", "group":"AI需要", "role":"AI GPU"},
    {"symbol":"MU", "name":"Micron", "group":"メモリ", "role":"HBM/DRAM/NAND"},
    {"symbol":"005930.KS", "name":"Samsung", "group":"メモリ", "role":"HBM/DRAM/Foundry"},
    {"symbol":"000660.KS", "name":"SK hynix", "group":"メモリ", "role":"HBM主役"},
    {"symbol":"^SOX", "name":"SOX指数", "group":"市場", "role":"半導体指数"},
    {"symbol":"^NDX", "name":"NASDAQ100", "group":"市場", "role":"米ハイテク"},
    {"symbol":"JPY=X", "name":"ドル円", "group":"市場", "role":"為替"},
    {"symbol":"^TNX", "name":"米10年金利", "group":"市場", "role":"金利"},
]

EVENTS = [
    {"name":"ASML決算", "date":"2026-07-15", "importance":"最重要：受注・2027年見通し"},
    {"name":"TSMC決算", "date":"2026-07-16", "importance":"設備投資・AI需要"},
]

def get_quote(symbol):
    try:
        t = yf.Ticker(symbol)
        hist = t.history(period="5d", interval="1d", auto_adjust=False)
        if hist.empty:
            return {"price": None, "change": None, "change_pct": None, "error": "no data"}
        last = hist.iloc[-1]
        prev_close = hist.iloc[-2]["Close"] if len(hist) >= 2 else None
        price = float(last["Close"])
        if prev_close and prev_close != 0:
            change = price - float(prev_close)
            change_pct = change / float(prev_close) * 100
        else:
            change = None; change_pct = None
        return {"price": round(price, 2), "change": None if change is None else round(change, 2), "change_pct": None if change_pct is None else round(change_pct, 2)}
    except Exception as e:
        return {"price": None, "change": None, "change_pct": None, "error": str(e)[:120]}

def avg_pct(rows, group):
    vals = [r["change_pct"] for r in rows if r.get("group") == group and isinstance(r.get("change_pct"), (int,float))]
    return round(sum(vals)/len(vals), 2) if vals else None

def judge(v):
    if v is None: return "データ不足"
    if v >= 1.0: return "強い"
    if v >= 0.0: return "やや強い"
    if v > -1.0: return "やや弱い"
    return "弱い"

rows=[]
for item in ITEMS:
    q = get_quote(item["symbol"])
    rows.append({**item, **q})

scores = {
    "設備投資指数": avg_pct(rows, "設備投資"),
    "AI需要指数": avg_pct(rows, "AI需要"),
    "メモリ指数": avg_pct(rows, "メモリ"),
    "市場指数": avg_pct(rows, "市場"),
}
score_rows = [{"name": k, "change_pct": v, "judge": judge(v)} for k,v in scores.items()]

def find(sym):
    return next((r for r in rows if r["symbol"] == sym), {})

comparison = {
    "2644_vs_282A": None,
    "message": "データ不足"
}
p2644 = find("2644.T").get("change_pct")
p282a = find("282A.T").get("change_pct")
if isinstance(p2644, (int,float)) and isinstance(p282a, (int,float)):
    diff = round(p2644 - p282a, 2)
    comparison["2644_vs_282A"] = diff
    comparison["message"] = "2644優勢：設備投資へ資金" if diff > 0.5 else "282A優勢：半導体集中へ資金" if diff < -0.5 else "拮抗：明確な差なし"

today = datetime.now(JST).date()
events=[]
for e in EVENTS:
    d = datetime.fromisoformat(e["date"]).date()
    events.append({**e, "days_left": (d - today).days})

out = {"updated_at": datetime.now(JST).strftime("%Y-%m-%d %H:%M:%S JST"), "rows": rows, "scores": score_rows, "comparison": comparison, "events": events}
with open("data.json", "w", encoding="utf-8") as f:
    json.dump(out, f, ensure_ascii=False, indent=2)
print("updated", out["updated_at"])
