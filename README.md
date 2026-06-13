# python-5
from dataclasses import dataclass, field
from functools import wraps
import time

# 1) Dataclass — log yozuv shakli
@dataclass
class LogYozuv:
    sana: str
    level: str
    xabar: str
    foydalanuvchi_id: int | None = None
    meta: dict = field(default_factory=dict)

# 2) Dekorator — har funksiyaning vaqtini o'lchaydi
def timed(funk):
    @wraps(funk)
    def wrapper(*args, **kwargs):
        b = time.perf_counter()
        natija = funk(*args, **kwargs)
        print(f"⏱  {funk.__name__}: {(time.perf_counter()-b)*1000:.2f}ms")
        return natija
    return wrapper

# 3) Pipeline funksiyalar — *args, **kwargs bilan
@timed
def report(yozuvlar, **filtrlar):
    # ERROR / WARN / INFO bo'yicha agregatsiya
    natija = {"jami": len(yozuvlar)}
    for level in ("ERROR", "WARN", "INFO"):
        natija[level] = sum(1 for y in yozuvlar if y.level == level)
    return natija
    # ─── R2: Mini analytics dashboard — 3 texnika birga ───────────────────────
from dataclasses import dataclass, field, asdict
from functools import wraps
from collections import Counter
import time

# 1) Dataclass — log yozuv shakli
@dataclass
class LogYozuv:
    sana: str
    level: str
    xabar: str
    foydalanuvchi_id: int | None = None
    meta: dict = field(default_factory=dict)


# 2) Dekorator — funksiya vaqtini o'lchaydi
def timed(funk):
    @wraps(funk)
    def wrapper(*args, **kwargs):
        b = time.perf_counter()
        natija = funk(*args, **kwargs)
        ms = (time.perf_counter() - b) * 1000
        print(f"⏱  {funk.__name__:<20} {ms:>6.2f} ms")
        return natija
    return wrapper


# 3) Test data
yozuvlar = [
    LogYozuv("2026-06-01", "INFO",  "server start"),
    LogYozuv("2026-06-01", "INFO",  "login OK",     foydalanuvchi_id=1),
    LogYozuv("2026-06-01", "ERROR", "db timeout",   meta={"q": "SELECT *"}),
    LogYozuv("2026-06-01", "WARN",  "slow query",   foydalanuvchi_id=1),
    LogYozuv("2026-06-02", "INFO",  "login OK",     foydalanuvchi_id=2),
    LogYozuv("2026-06-02", "ERROR", "auth failed",  foydalanuvchi_id=99),
    LogYozuv("2026-06-02", "ERROR", "db connect",   meta={"host": "primary"}),
    LogYozuv("2026-06-02", "INFO",  "logout",       foydalanuvchi_id=2),
]


# 4) Analytics funksiyalar — har biri dekoratorlangan
@timed
def levellar_jami(yozuvlar: list[LogYozuv]) -> dict[str, int]:
    return dict(Counter(y.level for y in yozuvlar))


@timed
def kunlik_jami(yozuvlar: list[LogYozuv]) -> dict[str, int]:
    return dict(Counter(y.sana for y in yozuvlar))


@timed
def filterlash(yozuvlar: list[LogYozuv], **filtrlar) -> list[LogYozuv]:
    # **kwargs bilan istalgan maydon bo'yicha filterlash
    natija = []
    for y in yozuvlar:
        ok = True
        for kalit, qiymat in filtrlar.items():
            if getattr(y, kalit, None) != qiymat:
                ok = False
                break
        if ok:
            natija.append(y)
    return natija


@timed
def top_xabarlar(yozuvlar: list[LogYozuv], n: int = 3) -> list[tuple[str, int]]:
    return Counter(y.xabar for y in yozuvlar).most_common(n)


# 5) Dashboard
print("\n=== DASHBOARD ===")
print("Levellar:", levellar_jami(yozuvlar))
print("Kunlik:  ", kunlik_jami(yozuvlar))
print("ERROR'lar:", [asdict(y) for y in filterlash(yozuvlar, level="ERROR")])
print("Top:",      top_xabarlar(yozuvlar, n=3))

# 6) Pipeline misoli — 1 foydalanuvchining INFO eventlari
foyd_1_info = filterlash(yozuvlar, foydalanuvchi_id=1, level="INFO")
print("\nUser 1 INFO eventlari:", len(foyd_1_info))
