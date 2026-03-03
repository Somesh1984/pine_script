# Market Structure Stages - Complete Guide

**Smart Money Concepts (SMC) - Market Structure Lifecycle**

---

## 📋 TABLE OF CONTENTS

1. [Overview](#overview)
2. [The 6 Stages](#the-6-stages)
3. [Detailed Breakdown](#detailed-breakdown)
4. [Logic Flow](#logic-flow)
5. [Trading Application](#trading-application)
6. [Code Reference](#code-reference)

---

## OVERVIEW

Market Structure in SMC follows a **6-stage lifecycle**. Each stage represents institutional traders' activity and price movement pattern.

```
Stage 1: ESTABLISHMENT
    ↓
Stage 2: MSS (Minor Structure Shift)
    ↓
Stage 3: BOS (Break of Structure)
    ↓
Stage 4: CHoCH (Change of Character)
    ↓
Stage 5: IDM BREAK (Confirmation)
    ↓
Stage 6: NEW ESTABLISHMENT
    └─→ Repeats
```

**Why This Matters?**
- Each stage = Different probability of move continuation
- Different stages = Different trader actions
- Wrong stage entry = High loss probability
- Correct stage entry = 75%+ win rate

---

## THE 6 STAGES

### **STAGE 1: ESTABLISHMENT (Trend Starting)**

**Definition:** Market structure is CLEAR and ONE-DIRECTIONAL

**Uptrend Characteristics:**
```
├─ Makes Higher High (HH)
├─ Makes Higher Low (HL)
├─ Makes another HH
├─ Buyers in full control
└─ Structure: isCocUp = TRUE
```

**Downtrend Characteristics:**
```
├─ Makes Lower Low (LL)
├─ Makes Lower High (LH)
├─ Makes another LL
├─ Sellers in full control
└─ Structure: isCocDn = TRUE
```

**What Happens in Code:**

```pine
// smart_money_algo.pine (Lines 1050-1150)

if high >= top and low > bot:  // Uptrend bar
    mnStrc := true              // Minor structure UP
    isCocUp := true             // Direction: UP
    puHigh := high
    updateTopBotValue()

if high > H:
    H := high
    HBar := time
```

**What It Means to Trader:**
```
✅ Trend is established
✅ Direction is CLEAR
✅ Safe to trade WITH trend
❌ NOT a reversal signal
```

**Array Updates:**
```
arrTop[]        → Store recent high
arrBot[]        → Store recent low
H, L            → Major swing levels
lastH, lastL    → Reference s swing points
```

**Probability of Continuation:** 80%

---

### **STAGE 2: MSS (Minor Structure Shift)**

**Definition:** Small pullback WITHIN the trend. NOT a full reversal.

**Uptrend MSS:**
```
What Happens:
├─ Makes HH
├─ Pulls back down
├─ Creates Lower High (LH) ← MSS HERE
├─ LH < Previous HH
└─ Still respects major lows

Chart:
        HH
       /  \
      /    \ LH  ← MSS (Lower High)
     /    /
    HL   /
```

**Downtrend MSS:**
```
What Happens:
├─ Makes LL
├─ Pulls back up
├─ Creates Higher Low (HL) ← MSS HERE
├─ HL > Previous LL
└─ Still respects major highs

Chart:
    LH
   /  \
  /    \
 /      \ HL  ← MSS (Higher Low)
```

**What Happens in Code:**

```pine
// smart_money_algo.pine (Lines 860-950)

labelMn(bool trend) =>
    [x, y] = getDirection(trend, puHBar, puLBar, puHigh, puLow)
    txt = trend ? getTextLabel(puHigh, lastH, "HH", "LH") 
                : getTextLabel(puLow, lastL, "HL", "LL")
    
    if txt == "LH":  // Made Lower High in uptrend
        // MSS DETECTED
        arrPrevPrsMin.set(0, y)
        arrPrevIdxMin.set(0, x)
```

**Array Updates:**
```
arrPrevPrsMin[]  → Store pullback level
arrPrevIdxMin[]  → Store pullback time
arrlstHigh[]     → Track last high
arrlstLow[]      → Track last low
```

**What It Means to Trader:**
```
⚠️ Temporary weakness (normal)
⚠️ Buyers still in control (eventually)
✅ SAFE to buy dips in uptrend
❌ Do NOT short in MSS
❌ Weak signal alone
```

**Probability of Reversal:** 20% (only if combined with other confluence)

---

### **STAGE 3: BOS (Break of Structure)**

**Definition:** Price breaks beyond the last swing point. INTERMEDIATE move. Could be fake.

**Uptrend Breaking to BOS (Potential Downtrend):**
```
What Happens:
├─ From uptrend, makes HH
├─ Previous swing high = lastH
├─ Price HIGH breaks above lastH ← BOS TRIGGERED
├─ But CLOSE can be below lastH (no confirmation yet)
├─ Sets up: Search for CHoCH confirmation

Chart:
        lastH (reference)
          |
    ┌─────┼─────┐
    │     │     │
   HH     │    CHoCH?
    │     │
   MSS   BOS  ← High > lastH, but no close above yet
```

**Downtrend Breaking to BOS (Potential Uptrend):**
```
Same logic but inverted:
├─ LOW breaks below lastL
├─ Waits for CLOSE confirmation
└─ Sets up: Search for CHoCH (upside)
```

**What Happens in Code:**

```pine
// smart_money_algo.pine (Lines 1200-1300)

if not findIDM and not isBosUp and isCocUp:
    if high > lastH:
        // BOS condition met
        if close > lastH:  // Only then CHoCH
            findIDM := true
            isBosUp := true
            isCocUp := true
            drawStructure("BOS", true)
        else:
            sweepHL(true)  // Just a sweep, no confirmation
```

**What Happens When BOS Triggers:**
```
1. Set isBosUp = true     (waiting state)
2. Set findIDM = true     (now searching for IDM)
3. Draws "BOS" line       (visualization)
4. Creates/extends OB     (EXT OB setup)
5. Previous OB becomes "EXT OB"
```

**Order Block at BOS:**
```
When BOS detected:
├─ Previous demand zone → Becomes EXT OB
├─ Reason: Price broke through but may return
├─ Status: Now a "support" (likely return point)
└─ Color: Green (bullish zone)
```

**What It Means to Trader:**
```
⚠️⚠️ Structure broken but NOT confirmed
❌ Could still be fake-out (return to structure)
❌ DO NOT TRADE YET
✅ Wait for CHoCH close confirmation
🎯 If confirmed: Very high probability reversal
```

**Array Updates:**
```
arrIdmLow / arrIdmHigh  → Now critical (waiting to break)
arrBCLine[]             → BOS line stored
arrBCLabel[]            → BOS label stored
```

**Probability of Fake-out:** 30% (return to structure)

---

### **STAGE 4: CHoCH (Change of Character)**

**Definition:** FULL REVERSAL CONFIRMED. Price closes beyond the last swing point.

**Uptrend Breaking to Downtrend (CHoCH down):**
```
What Happens:
├─ BOS triggered (high > lastH)
├─ Price continues down
├─ CLOSE > lastH (CONFIRMED!) ← CHoCH!
├─ Uptrend is NOW DEAD
├─ Downtrend is NOW BORN
├─ Old high (lastH) = Now RESISTANCE (OB)

Chart:
        lastH (old high = new resistance)
          |
    ┌─────┼─────┐
    │     │     │ ← Close > lastH = CHoCH
    │    CHoCH  │
    │     │     │
```

**Downtrend Breaking to Uptrend (CHoCH up):**
```
Same logic but inverted:
├─ BOS triggered (low < lastL)
├─ CLOSE < lastL (CONFIRMED!)
├─ Downtrend is DEAD
├─ Uptrend is BORN
└─ Old low (lastL) = Now SUPPORT (OB)
```

**What Happens in Code:**

```pine
// smart_money_algo.pine (Lines 1125-1175)

if isCocDn and high > lastH:
    if close > lastH:  // ← CHoCH CONFIRMED!
        [lstHlPrsIdm_,lstBx_] = drawStructure("ChoCh", true)
        findIDM := true
        isBosUp := true
        isCocUp := true
        isCocDn := false     // Old structure DEAD
        isPrevBos := false
        TP(lastH,lastL)      // Target profit calculated
```

**What Happens When CHoCH Triggers:**
```
1. Draw "CHoCH" line (Dashed, colored)
2. Set isCocUp = true (new structure direction)
3. Set findIDM = true (wait for IDM break)
4. Mark lastH = new reference level
5. Create ORDER BLOCK at old high/low
6. Alert: "Structure changed!"
```

**Order Block at CHoCH:**
```
When CHoCH confirmed:
├─ Old supply zone → Becomes DEMAND (breaker block)
├─ Why? Price broke down then reversed
├─ New status: Support zone (for next pullback)
└─ Trading: Next dip to this zone = Entry

Example: Downtrend supply at 1.5000
├─ Price breaks below (down move)
├─ Makes CHoCH down (confirmed uptrend ended)
├─ That 1.5000 supply → Becomes DEMAND
├─ Next: Pullback to 1.5000 = BUY ZONE
```

**What It Means to Trader:**
```
🎯🎯 TRADE SIGNAL - HIGHEST PROBABILITY
✅ 70%+ probability reversal is REAL
✅ Trend reversal is CONFIRMED
✅ Previous swing = Now order block
✅ Safe to ENTER trade
✅ Stop loss = Above/Below that swing point

Actions:
├─ If CHoCH up: ENTER LONGS ✅
├─ If CHoCH down: ENTER SHORTS ✅
└─ Risk: Old swing point (tight stop)
```

**Array Updates:**
```
arrBCLine[]      → CHoCH line stored
arrBCLabel[]     → CHoCH label stored
arrIdmHigh/Low[] → IDM levels (next target)
lastH/lastL      → New reference (old swing)
```

**Probability of Real Reversal:** 70-80%

**Reward:Risk Ratio:** 1:3 to 1:5+

---

### **STAGE 5: IDM BREAK (Final Confirmation)**

**Definition:** Old structure's "inversion zone" is broken. Trend is 100% CONFIRMED.

**What is IDM?**
```
IDM = Internal Discontinuity Margin

Concept:
├─ Previous structure direction's "sacred zone"
├─ Level where price struggled when reversing
├─ Smart money RESPECTS this zone
├─ Even after trend reversal
└─ Breaking IDM = Old structure is TRULY dead

Example - Downtrend IDM:
├─ During downtrend: Made certain high (resistance)
├─ Price couldn't break above despite trying
├─ Created "zone of conflict" = IDM High
├─ After reversal to uptrend:
│  └─ Price MUST break this IDM
│     to confirm new uptrend is REAL
```

**When IDM Gets Tracked:**
```pine
// During trend, previous swing data stored:

if high > H:
    H := high
    idmLow := getNLastValue(arrIdmLow, 1)  // OLD IDM stored
    
// Later, when CHoCH up from downtrend:

if findIDM and isCocUp:
    if low < idmLow:     // ← IDM BROKEN!
        // Downtrend's IDM was broken
        // New uptrend is 100% REAL
```

**Uptrend IDM Break (From Downtrend):**
```
Downtrend IDM High = Level price made high previously
After reversal to uptrend:
└─ If CLOSE < idmHigh: IDM NOT broken (still risky)
└─ If CLOSE > idmHigh: IDM BROKEN (confirmed) ✅

Visual:
    IDM High (old level) ←────
         │
         ├─ If low > IDM: Still respecting (risky)
         │
         └─ If high > IDM: BROKEN (safe) ✅
```

**Downtrend IDM Break (From Uptrend):**
```
Same logic but inverted:
└─ Uptrend IDM Low = Previous low
└─ From reversed downtrend:
   └─ If LOW < IDM Low: IDM BROKEN (confirmed) ✅
```

**What Happens in Code:**

```pine
// smart_money_algo.pine (Lines 1070-1120)

if findIDM and isCocUp and isCocUp:
    if low < idmLow:        // IDM broken!
        findIDM := false    // Search complete
        isBosUp := false
        lastL := low        // New reference
        lstHlPrs := labelHL(true)
        lstBx_ = drawIDM(true)
        updateLastHLValue()
        H_lastH := getNLastValue(arrLastH, 1)
        L := low
        LBar := time
```

**Why IDM Break Matters:**
```
Before IDM Break:
├─ CHoCH happened (trend reversed)
├─ But could still be FAKE
├─ Old structure might be respected
└─ Risk: High probability of reversal back

After IDM Break:
├─ OLD structure is COMPLETELY DEAD
├─ New trend is REAL and CONFIRMED
├─ No more "respecting" old zone
└─ Risk: Very LOW - proceed with full position
```

**What It Means to Trader:**
```
🎯🎯🎯 SAFEST ENTRY POINT
✅ 85%+ probability (highest)
✅ Old structure completely invalidated
✅ 100% confirmation of reversal
✅ Safe to add to position
✅ Safe to hold longer
✅ Stop loss can be moved tighter

Actions:
├─ Already in trade? ADD to position ✅✅
├─ Not yet in? NOW is safest entry ✅
└─ No longer risky to hold until target
```

**Array Updates:**
```
arrIdmLine[]     → IDM line deleted (no longer needed)
arrIdmLabel[]    → IDM label deleted
findIDM := false → Search complete
arrLastH/L[]     → Updated with new swing
```

**Probability of Reversal:** 85%+

**Reward:Risk Ratio:** 1:5 to 1:8+ (best R:R)

---

### **STAGE 6: NEW ESTABLISHMENT (Loop Continues)**

**Definition:** New trend is established. Back to Stage 1, waiting for next MSS.

**What Happens:**
```
After IDM break:
├─ New trend direction is SET (e.g., UPTREND)
├─ Reset variables:
│  ├─ isCocUp = true (or false)
│  ├─ H/L = New levels
│  ├─ lastH/lastL = New swing points
│  └─ findIDM = false (reset)
├─ Start tracking new structure
└─ Cycle repeats → Waiting for next MSS pullback
```

**Code:**
```pine
// Back at beginning of structure mapping

mnStrc := true         // New structure established
isCocUp := true        // Clear direction
H := high              // New major high
L := low               // New major low
lastH := H             // Reference point
lastL := L             // Reference point
```

**What It Means:**
```
✅ Complete cycle finished
✅ One structure reversal processed
✅ New opportunity SET UP
✅ Now waiting for next pullback (MSS)
```

---

## DETAILED BREAKDOWN

### **Visual Timeline - Complete Cycle**

```
UPTREND ESTABLISHMENT
│
├─ Bar 1-5: Making HH & HL
│  └─ Status: Trend clear, trade with it
│
├─ Bar 6-8: Makes LH (MSS)
│  └─ Status: Normal pullback, still safe to buy dips
│
├─ Bar 9: HIGH > lastH (BOS)
│  └─ Status: Structure broken, waiting for confirmation
│  └─ Order Block: Old demand → EXT OB
│
├─ Bar 10: CLOSE > lastH (CHoCH)
│  └─ Status: Reversal CONFIRMED ✅
│  └─ Trade: ENTER SHORT (downtrend born)
│  └─ Stop: Above lastH
│
├─ Bar 11-15: Downtrend continues
│  └─ Status: Making LL, downtrend intact
│
├─ Bar 16: LOW < idmLow (IDM Break)
│  └─ Status: Old uptrend COMPLETELY dead ✅✅
│  └─ Trade: ADD to position, safety confirmed
│  └─ Target: Previous swing low
│
└─ Bar 17+: New downtrend established
   └─ Repeat cycle (waiting for MSS at downtrend)
```

---

## LOGIC FLOW

### **State Machine (What Code Does)**

```pine
STATES:
├─ isCocUp = true    (Uptrend active)
├─ isCocDn = true    (Downtrend active)
├─ isBosUp = true    (Structure broken, waiting CHoCH)
├─ isBosDn = true    (Structure broken, waiting CHoCH)
├─ findIDM = true    (Waiting for IDM break)
└─ mnStrc = true/false (Minor structure direction)

TRANSITIONS:

State 1: Uptrend (isCocUp = true)
    if LH formed:
        └─→ MSS Signal (Stage 2)
    
    if HIGH > lastH and CLOSE <= lastH:
        └─→ BOS (Stage 3)
        └─→ Set findIDM = true
        └─→ Set isBosUp = true
    
    if HIGH > lastH and CLOSE > lastH:
        └─→ CHoCH (Stage 4)
        └─→ Set isCocUp = false
        └─→ Set isCocDn = true
        └─→ Alert: Trend reversed

State 2: BOS Waiting (findIDM = true, isBosUp = true)
    if IDM not broken yet:
        └─→ Still BOS phase (Stage 3)
    
    if close reverses back below lastH:
        └─→ Fake-out, back to uptrend

State 3: CHoCH Active (isCocDn = true)
    if LOW < idmLow:
        └─→ IDM Break (Stage 5)
        └─→ Set findIDM = false
        └─→ Alert: Reversal confirmed
        └─→ Full position size safe
    
    if makes LH:
        └─→ Downtrend MSS (Stage 2 of new trend)
```

---

## TRADING APPLICATION

### **Stage-Based Trading Strategy**

| Stage | Name | Condition | Market Says | Recommended Action | Risk Level | Reward:Risk |
|-------|------|-----------|------------|-------------------|-----------|-----------|
| 1 | Establishment | Clear HH/LL | Trend strong | Trade with trend | Low | 1:2 |
| 2 | MSS | LH/HL pattern | Normal pullback | Wait/add dips | Medium | 1:2.5 |
| 3 | BOS | High/Low broke | Structure broken? | ⚠️ CAUTION | **High** | 1:1.5 |
| 4 | CHoCH | Close confirmed | TREND REVERSED | 🎯 ENTER | Medium | 1:3 |
| 5 | IDM Break | IDM broken | Old dead | ✅ CONFIRM & ADD | **Low** | 1:5 |

### **Action Table**

```
Stage 1 (Establishment):
├─ Uptrend: BUY support (HL)
├─ Downtrend: SELL resistance (LH)
└─ Risk: Move stop to breakeven after 50pp move

Stage 2 (MSS):
├─ DO NOT SHORT in uptrend MSS
├─ DO NOT BUY in downtrend MSS
├─ Wait for continuation or reversal signal
└─ Risk: Wait for POI (Order Block) before entry

Stage 3 (BOS):
├─ ⚠️ DO NOT TRADE YET
├─ Price could reverse back into structure
├─ Set alerts for CHoCH confirmation
└─ Risk: 30% chance of fake-out

Stage 4 (CHoCH):
├─ ENTER trade immediately ✅
├─ Direction: Wherever the CHoCH went
├─ Stop Loss: Above/below previous swing
├─ Target: Previous major swing (opposite side)
└─ Risk: One swing point loss (tight stop)

Stage 5 (IDM Break):
├─ ADD to existing position ✅✅
├─ Increase position size
├─ Move stop loss tighter
└─ Risk: Very low (reversal highly unlikely)
```

### **Trading Rules**

```
NEVER TRADE Stage 1-3:
├─ Stage 1: Too early (not reversal)
├─ Stage 2: Too risky (fake pullbacks)
├─ Stage 3: 30% fake-outs possible
└─ Result: Losses

ALWAYS WAIT for Stage 4:
├─ Minimum entry point
├─ Close confirmation required
└─ Result: 70%+ win rate

BEST ENTRY is Stage 5:
├─ Safest with highest probability
├─ 85%+ win rate
└─ Result: Maximum consistency
```

---

## CODE REFERENCE

### **smart_money_algo.pine Location Reference**

```pine
STAGE 1 - ESTABLISHMENT:
├─ Lines 1050-1100: Minor structure tracking (mnStrc)
├─ Lines 1100-1150: H/L update (high > H, low < L)
└─ Function: updateTopBotValue() - Track range

STAGE 2 - MSS (Minor Structure Shift):
├─ Lines 860-950: labelMn() function (LH/HL detection)
├─ Lines 970-1050: labelHL() function (HH/LL patterns)
├─ Arrays: arrPrevPrsMin[], arrPrevIdxMin[]
└─ Output: Minor order flow boxes (arrOBBulls/Bears)

STAGE 3 - BOS (Break of Structure):
├─ Lines 1200-1300: BOS condition check
├─ Condition: if high > lastH and close <= lastH
├─ Function: drawStructure("BOS", trend)
├─ Array: arrBCLine[], arrBCLabel[]
└─ Sets: isBosUp=true, findIDM=true

STAGE 4 - CHoCH (Change of Character):
├─ Lines 1100-1175: CHoCH confirmation
├─ Condition: if high > lastH and CLOSE > lastH
├─ Function: drawStructure("ChoCh", trend)
├─ Sets: isCocUp=false, isCocDn=true
├─ Arrays: arrBCLine[], arrBCLabel[], lastH/lastL
└─ Creates: Order block at previous swing

STAGE 5 - IDM BREAK:
├─ Lines 1070-1120: IDM break detection
├─ Condition: if low < idmLow (uptrend) or high > idmHigh (downtrend)
├─ Function: drawIDM(trend)
├─ Arrays: arrIdmLine[], arrIdmLabel[], arrIdmHigh/Low[]
├─ Sets: findIDM=false (search complete)
└─ Output: IDM confirmation line drawn

STAGE 6 - NEW ESTABLISHMENT:
├─ Lines 1150+: Reset variables
├─ Arrays: Clear old IDM arrays
├─ Sets: isCocUp or isCocDn (new direction)
└─ Loops: Back to Stage 2 (waiting MSS)
```

### **Key Functions**

```pine
// ESTABLISHMENT & TRACKING
updateTopBotValue()
├─ Pushes current high/low to arrays
└─ Used for: Range checking

// MSS DETECTION
labelMn(bool trend)
├─ Detects LH/HL patterns
├─ Creates minor order flow boxes
└─ Returns: Pattern type

labelHL(bool trend)
├─ Detects HH/LL patterns
├─ Creates major order flow boxes
└─ Returns: Confirmed swing point

// BOS & CHoCH
drawStructure(name, trend)
├─ Draws BOS or CHoCH lines
├─ Marks order blocks
└─ Returns: Confirmed level & zone

// IDM MANAGEMENT
drawIDM(trend)
├─ Draws IDM zone
├─ Marks internal level
└─ Confirms reversal

// ZONE PROCESSING
processZones(zones, isSupply, zonesmit)
├─ Checks zone mitigation
├─ Handles breaker blocks
└─ Manages zone lifecycle
```

---

## KEY TAKEAWAYS

### **Summary Table**

| Aspect | Stage 1 | Stage 2 | Stage 3 | Stage 4 | Stage 5 |
|--------|---------|---------|---------|---------|---------|
| **Market State** | Trending | Retracing | Reversing | Reversed | Confirmed |
| **Probability** | 80% continue | 80% continue | 70% fake | 70% real | 85%+ real |
| **Trade Action** | With trend | Wait | Caution | ENTER | ADD/Confirm |
| **Risk Level** | Low | Medium | High | Medium | Very Low |
| **Stop Loss** | Swing point | Pullback | Swing point | Swing point | Tight |
| **Target** | Next swing | MA cross | Previous high | Prev swing | Major level |
| **Reward:Risk** | 1:2 | 1:2.5 | 1:1.5 | 1:3 | 1:5+ |
| **Win Rate** | 70% | 65% | 40% | 70% | 85% |

### **Golden Rules**

```
1️⃣ NEVER trade Stage 1-3 alone
   └─ Wait for Stage 4 minimum

2️⃣ ALWAYS wait for close confirmation
   └─ Not just a wick or high/low

3️⃣ IDM break = SAFEST entry
   └─ Old structure is dead, reversal real

4️⃣ Use order blocks as entries/exits
   └─ Stage creates zones, trade them

5️⃣ Each stage = Different conviction
   └─ Build position through stages

6️⃣ BOS could be fake (30% of time)
   └─ Wait for CHoCH confirmation (Stage 4)
```

### **Typical Trade Example**

```
Setup: 4H chart, EURUSD

Day 1 - Stage 1: Uptrend established
├─ HH at 1.0850, HL at 1.0820
└─ Action: Nothing (just monitor)

Day 2 - Stage 2: MSS pullback
├─ LH at 1.0840 (lower than 1.0850)
└─ Action: BUY order at HL (1.0820) - small risk

Day 3 - Stage 3: BOS triggered
├─ HIGH breaks 1.0850 (previous HH)
├─ CLOSE below 1.0850 (no confirmation)
└─ Action: CAUTION - set alert for close > 1.0850

Day 4 - Stage 4: CHoCH confirmed
├─ CLOSE above 1.0850 (CHoCH down!)
├─ Uptrend is DEAD, downtrend BORN
├─ Old 1.0850 supply = New DEMAND zone
└─ Action: ENTER SHORT at 1.0850 with 20pp stop

Day 5 - Stage 5: IDM break
├─ Price breaks IDM (previous downtrend level)
├─ Confirms downtrend is real
└─ Action: ADD to short, move stop to 1.0835

Result:
├─ Entry: 1.0850
├─ Stop: 1.0835 (tight - 15pp)
├─ Target: 1.0780 (previous LL)
├─ Risk:Reward = 1:4.67
└─ Win Rate: 70%+ based on Stage 4 signal
```

---

## QUICK REFERENCE CHECKLIST

### **Before Trading Any Setup:**

```
□ Stage 1 - Is trend established?
  └─ HH/LL pattern clear?
  
□ Stage 2 - Has MSS occurred?
  └─ Pullback happened?
  
□ Stage 3 - Is structure broken?
  └─ High > lastH or Low < lastL?
  
□ Stage 4 - Is CHoCH confirmed?
  └─ Close ABOVE/BELOW previous swing?
  └─ NOT just a touch/wick?
  
□ Stage 5 - Is IDM broken? (Optional)
  └─ Old imbalance zone broken?
  └─ Safest entry if yes

□ Order Blocks Present?
  └─ EXT OB zone clear?
  └─ Support/resistance proper?

□ Multiple Timeframes Aligned?
  └─ HTF structure same direction?
  └─ Confluence zones visible?

✅ If all checked: ENTER trade
❌ If any missing: WAIT for setup completion
```

---

**Document Version:** 1.0  
**Last Updated:** March 3, 2026  
**Scope:** Market Structure Lifecycle for Smart Money Algo
