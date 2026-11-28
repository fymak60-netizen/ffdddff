# QIE — Quantum Institutional Engine | محرك المؤسسات الكمي

> **مؤشر خارق خارج الصندوق لـ TradingView — Pine Script v5**
> يجمع 10 أفكار قوية في مؤشر واحد، بدون ما تحتاج 5 مؤشرات فوق بعض.

![Pine v5](https://img.shields.io/badge/Pine%20Script-v5-2962FF)
![No Repaint](https://img.shields.io/badge/Repaint-No%20(bar-close)-00ff88)
![Overlay](https://img.shields.io/badge/Type-Overlay%20Indicator-orange)

---

## 🎯 الفكرة خارج الصندوق — ليه هذا المؤشر مختلف؟

المؤشرات الضعيفة = مؤشر واحد (RSI أو MACD) يعطيك إشارة في كل مكان.
المؤشر الخارق = **محرك قرار (Decision Engine)** يسأل 6 أسئلة قبل ما يعطيك إشارة:

1. **هل السوق في ترند ولا رينج؟** (Regime Detection)
2. **أين السعر بالنسبة للسيولة؟** (Liquidity Sweep + EQH/EQL)
3. **هل يوجد بلوك بنكي حقيقي (Level 3)؟** (OB Scoring 0-100)
4. **هل السعر في Discount ولا Premium؟** (Statistics)
5. **هل الرياضيات تؤكد؟** (Kalman + Z-Score + VWAP)
6. **هل الوقت مناسب؟** (Killzone + News Filter)

إذا لم تجتمع كل الشروط → **لا إشارة**. هذا هو الفرق بين مؤشر ضعيف ومؤشر بنكي.

---

## 🧠 الأفكار المدمجة (بحث + دمج)

| # | الفكرة | المصدر / البحث | التطبيق في QIE |
|---|--------|----------------|-----------------|
| 1 | **Order Block Level 3 (Deep)** | FVG-Validated OB: البلوك الحقيقي هو أصل الـ FVG وليس آخر شمعة عكسية [2](https://github.com/0xSHAK1B/FVG-VALIDATED-ORDER-BLOCKS) | Scoring: Displacement 30 + FVG 25 + BOS 20 + Sweep 15 + Volume 10 = 100. L3 ≥ 70 |
| 2 | **SMC كامل** | LuxAlgo SMC: BOS/CHoCH + Internal/Swing + EQH/EQL [2](https://proea.app/en/blog/luxalgo-smart-money-concepts-settings) | Swing (5) + Internal (3) + BOS labels |
| 3 | **Liquidity Sweep / Stop Hunt** | ICT: سحب السيولة فوق/تحت السوينج ثم إغلاق عكسي [1](https://medium.com/@betashorts1998/5-advanced-pine-script-techniques-that-will-take-your-trading-to-the-next-level-dfe1908f009a) | Wick > ATR×0.3 + Close back inside → 💧 SWEEP |
| 4 | **Kalman Filter** | Aerospace Math: يقدّر "السعر الحقيقي" باحتمالات، أقل Lag من EMA/SMA [2](https://in.tradingview.com/scripts/filter/page-3/) | 1D Kalman (Level + Velocity) + Slope = Bias |
| 5 | **Regime Detection** | ATR/Stdev + ADX: ترند / رينج / انفجار / ضغط [1](https://medium.com/@betashorts1998/5-advanced-pine-script-techniques-that-will-take-your-trading-to-the-next-level-dfe1908f009a) | TRENDING / RANGING / EXPLOSIVE / COMPRESSION |
| 6 | **Z-Score + Bollinger** | إحصاء: (Close - SMA) / Stdev — يقيس التشبع [4](https://gist.github.com/kaigouthro/b95a8b4c43e607ea71897e204904b9c0) | Z > 1.8 = لا شراء (Overextended) |
| 7 | **VWAP + Kalman VWAP** | Fair Value اليومي — البنوك تقارن عليه | خط VWAP + خط منعم |
| 8 | **Premium / Discount** | ICT Dealing Range: شراء من Discount فقط، بيع من Premium فقط | Equilibrium 50% + Zone في اللوحة |
| 9 | **Volume Footprint + CVD Proxy** | Institutional Volume: Volume Spike ×1.3 + Close Position | +10 نقاط في Score + CVD في اللوحة |
| 10 | **Killzones + News Filter** | London/NY Killzones = وقت البنوك الحقيقي | خلفية صفراء Killzone، حمراء News Window = تجنّب الدخول |

> كل فكرة وحدها ضعيفة. **القوة في الدمج والـ Scoring.**

---

## 📦 الملفات

```
QIE_Quantum_Institutional_Engine.pine   ← انسخه إلى TradingView
README.md                                ← هذا الشرح
```

---

## 🚀 طريقة التركيب (دقيقة واحدة)

1. افتح [TradingView](https://www.tradingview.com) → أي شارت
2. أسفل الشارت: **Pine Editor** → **Open** → **New blank strategy** (أو indicator)
3. امسح كل شيء والصق محتوى `QIE_Quantum_Institutional_Engine.pine`
4. اضغط **Add to chart**
5. اضبط الإعدادات (⚙️) حسب جدول الإعدادات بالأسفل

> ⚠️ **لا يعيد الرسم (No Repaint):** كل الإشارات مؤكدة بإغلاق الشمعة. البلوكات تُرسم على الشمعة السابقة بعد Displacement مؤكد.

---

## 🎛️ الإعدادات الموصى بها

| السوق | Swing | Displacement | Min Score L3 | Signal Score | ملاحظة |
|-------|-------|--------------|--------------|--------------|---------|
| **BTC / ETH (15m-1H)** | 5 | 1.5 | 70 | 70 | الافتراضي — الأفضل |
| **XAUUSD (15m)** | 5 | 1.2 | 65 | 65 | ذهب سريع — خفّف الفلتر |
| **EURUSD / GBPUSD (1H)** | 10 | 1.5 | 70 | 70 | فوركس هادئ — كبّر السوينج |
| **NASDAQ / US30 (5m)** | 3 | 1.8 | 75 | 75 | سكالبينج — شدّد الفلتر |
| **Scalping (1m-5m)** | 3 | 2.0 | 80 | 80 | فقط Killzone + L3 |

### أهم 5 إعدادات
- **Displacement × ATR:** كم قوة الشمعة الدافعة؟ أعلى = بلوكات أقل لكن أقوى
- **Min Score L3:** 70 = متوازن. 80 = خارق لكن إشارات أقل
- **Mitigation Mode:** `Close` = آمن (إغلاق عبر البلوك). `Wick` = صارم. `50%` = متوسط
- **Show Only L3:** فعّلها لو الشارت مزدحم — يعرض البلوكات الخارقة فقط
- **News Window:** عدّلها حسب توقيت أخبارك (CPI / FOMC / NFP) — خلالها المؤشر يمنع الإشارات

---

## 📖 كيف تقرأ الشارت؟ (3 خطوات)

### الخطوة 1: اللوحة (Top Right)
```
QIE ENGINE | TRENDING 📈
Bias: BULLISH 🟢
Zone: DISCOUNT 🟢
Z-Score: 0.45 | RSI: 58 | ADX: 32
OB Bull: YES 85 | OB Bear: NO
Killzone: ACTIVE 🟡 | News: OK
Signal: BUY 🟢
```
- **TRENDING + BULLISH + DISCOUNT + OB Bull YES 85 + BUY** = صفقة مثالية
- **RANGING** = لا تتداول ترند — انتظر أو سكالبينج فقط
- **News: ⚠ AVOID** = لا تدخل الآن، انتظر الانفجار

### الخطوة 2: البلوكات
- **OB L3 85** (أخضر/أحمر قوي) = بلوك بنكي — أقوى منطقة دخول
- **OB L2 / L1** = بلوك عادي — يحتاج تأكيد إضافي
- **BREAKER** (رمادي) = البلوك انكسر وانقلب — منطقة جديدة
- **FVG** (أزرق) = فجوة — السعر يعود لها غالباً

### الخطوة 3: الإشارة
- **BUY 🟢** = BOS صاعد + Discount + OB L3 + Kalman صاعد + Z طبيعي
- **SELL 🔴** = العكس تماماً
- **SWEEP 💧** = صيد سيولة — غالباً قبل انعكاس قوي (انتبه!)

---

## 💰 استراتيجية التداول (قواعد صارمة)

### شراء (Long)
1. Regime = **TRENDING** (ليس Ranging)
2. Zone = **DISCOUNT** (السعر تحت Equilibrium)
3. ظهر **BUY** أو **SWEEP Bull** + OB Bull L3 قريب
4. الدخول: عند لمس البلوك (Limit) — ليس Market!
5. الستوب: تحت البلوك بـ 0.3 ATR
6. الهدف: السوينج التالي أو 1:2 RR كحد أدنى

### بيع (Short)
العكس: **PREMIUM + OB Bear L3 + SELL**

### ❌ لا تتداول إذا:
- News Window نشط (⚠ AVOID)
- Z-Score > 1.8 (مُشبع — انتظر التصحيح)
- Regime = RANGING (إشارات ضعيفة)
- Score < 70 (بلوك ضعيف)

---

## 🔔 التنبيهات (Alerts)

| التنبيه | الاستخدام |
|---------|-----------|
| QIE BUY / SELL Signal | إشارة الدخول الرئيسية |
| QIE OB L3 Bullish/Bearish | بلوك خارق جديد تكوّن |
| QIE Liquidity Sweep | صيد سيولة — تجهّز للانعكاس |
| QIE BOS Up/Down | تغيّر الهيكل |

فعّلها من TradingView → Alerts → اختر المؤشر → اختر التنبيه.

---

## 📰 مؤشر الأخبار + الجلسات (Killzones)

المؤشر لا يستطيع جلب الأخبار مباشرة (قيود Pine)، لكنه يدمج:
- **Killzone London/NY** (07:00-10:00 NY) — وقت تحرك البنوك
- **News Window** (12:30-14:00 NY) — وقت CPI/FOMC — يمنع الإشارات ويحذّر
- **Volatility Expansion** — بعد الأخبار يظهر Regime = EXPLOSIVE

**نصيحة:** اربطه مع [ForexFactory Economic Calendar](https://www.forexfactory.com/calendar) — قبل خبر قوي بـ 15 دقيقة، لا تدخل.

---

## 🎬 سكربت فيديو يوتيوب (60 ثانية)

> **Hook (0-5s):** "مؤشر واحد يدمج 10 أفكار بنكية... ويرفض 90% من الإشارات الضعيفة!"
> **المشكلة (5-15s):** "RSI وMACD يعطونك إشارة كل شمعة. البنوك لا تتداول هكذا."
> **الحل (15-40s):** "QIE يسأل 6 أسئلة: ترند؟ سيولة؟ بلوك L3؟ Discount؟ Kalman؟ Killzone؟ إذا لم تجتمع — لا صفقة."
> **Demo (40-55s):** "شاهد: OB L3 بـ Score 85 + Sweep + BOS = BUY. هذا هو التداول البنكي."
> **CTA (55-60s):** "الكود مجاني في الوصف. جرّبه على BTC والذهب، واكتب لي نتيجتك!"

---

## ⚠️ تنبيه المخاطر

هذا المؤشر **أداة تحليل** وليس نصيحة مالية. لا يوجد مؤشر خارق 100%.
اختبره على **Backtest / Paper Trading** أولاً، وأدر رأس مالك (Risk ≤ 1% لكل صفقة).
الأداء السابق لا يضمن المستقبل.

---

## 🔧 التطوير المستقبلي (أفكار خارج الصندوق)

- [ ] Multi-Timeframe OB (HTF بلوك + LTF دخول)
- [ ] Backtest مدمج (Win Rate / Profit Factor داخل اللوحة)
- [ ] Webhook لـ Telegram/Discord عند الإشارة
- [ ] AI Score: تعلّم من صفقاتك السابقة وعدّل الأوزان

---

**صُنع بـ QIE Engine — اجمع الأفكار، اصنع مؤشراً خارقاً. 🚀**
