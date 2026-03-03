# Smart Money Algo Pro E5 - Complete Guide

**Author**: CHADBULL7  
**Framework**: Pine Script v5 (TradingView)  
**Purpose**: Smart Money Concepts (SMC) Market Structure Detection & Order Block Analysis

---

## 📋 TABLE OF CONTENTS

1. [Overview](#overview)
2. [Core Components](#core-components)
3. [Main Logic Flow](#main-logic-flow)
4. [Key Concepts](#key-concepts)
5. [Data Flow Visualization](#data-flow-visualization)
6. [Function Reference](#function-reference)

---

## OVERVIEW

**Smart Money Algo Pro E5** is a comprehensive trading indicator that identifies **institutional trading zones** and **market structure changes** using Smart Money Concepts (SMC) framework.

### What It Does:
- ✅ Detects trend reversals (CHoCH - Change of Character)
- ✅ Identifies intermediate moves (BOS - Break of Structure)
- ✅ Marks order blocks (Demand/Supply zones)
- ✅ Tracks internal imbalances (IDM - Internal Discontinuity Margin)
- ✅ Recognizes order flow patterns (Major/Minor)
- ✅ Provides alerts when zones are tested/broken

---

## CORE COMPONENTS

### 1. **INPUT SETTINGS (Lines 1-300)**

Entire indicator configuration:

```
├─ Market Structure Settings
│  ├─ True SMC Market Structure (Toggle)
│  ├─ CHoCH vs. CHoCH with IDM
│  ├─ Swing circle visualization
│  └─ Colors: Bull/Bear
│
├─ Order Block Settings  
│  ├─ EXT OB (External Order Blocks)
│  ├─ IDM OB (Internal Discontinuity Margin OBs)
│  ├─ Break OB Extension
│  └─ Text sizes & colors
│
├─ Order Flow Settings
│  ├─ Major Order Flows
│  ├─ Minor Order Flows
│  ├─ Tested OBs
│  └─ Colors & counts
│
├─ Fair Value Gaps (FVG)
├─ Liquidity Levels
├─ Candle Patterns (ISB/OSB)
└─ Structure Settings (OTE, PDH/PDL, Equilibrium)
```

---

### 2. **VARIABLE DECLARATION (Lines 300-500)**

**High/Low Tracking:**
```pine
puHigh, puLow          // Pullback high/low
H, L                   // Current major high/low
lastH, lastL           // Last confirmed high/low
idmHigh, idmLow        // Internal Discontinuity Margin levels
```

**Bar Tracking:**
```pine
motherBar              // Previous bar (used for Inside Bar detection)
HBar, LBar             // Time indices of major high/low
lastHBar, lastLBar     // Time indices of last swing points
puHBar, puLBar         // Pullback bar time indices
```

**Structure States:**
```pine
isCocUp, isCocDn       // Current structure direction (uptrend/downtrend)
findIDM                // Searching for IDM break?
isBosUp, isBosDn       // BOS (Break of Structure) detected?
mnStrc                 // Minor structure confirmation
```

**Arrays (Dynamic Storage):**
```pine
demandZone[]           // Bullish order block zones
supplyZone[]           // Bearish order block zones
arrOBBull/Bear         // Major order flow boxes
arrOBBulls/Bears       // Minor order flow boxes
arrIdmHigh/Low         // IDM levels history
```

---

### 3. **DETECTION MECHANISMS**

#### **A) Inside Bar (ISB) Detection**
```pine
isb = motherHigh > high AND motherLow < low
├─ If true: Current bar is INSIDE previous bar
└─ Used for: POI (Point of Interest) detection
```

**Why Important?** 
- Inside bars = consolidation = potential breakout setup
- Mother bar range = order block reference

---

## MAIN LOGIC FLOW

### **PHASE 1: Inside Bar Check (Every Bar)**

```
┌─────────────────────────────────┐
│ Current Bar vs. Previous Bar    │
├─────────────────────────────────┤
│ If HIGH[0] < HIGH[1] AND        │
│    LOW[0] > LOW[1]              │
│  → Inside Bar (consolidation)   │
│  → Track "motherBar" range      │
│                                 │
│ Else:                           │
│  → Update regular high/low      │
└─────────────────────────────────┘
```

---

### **PHASE 2: Minor Structure Update**

```
Check: Is price inside previous 2-bar range?

If YES (high >= top AND low <= bot):
├─ prevMnStrc = current trend confirmation
├─ If reversal: Mark pullback (puHigh/puLow)
├─ Update IDM (Internal Discontinuity Margin)
└─ Draw order flow pattern

Else:
└─ Trend continuation setup
```

**Example:**
```
Uptrend (high > TOP, low > BOT):
├─ Price making HH (Higher High)
├─ Update puHigh to new level
└─ Minor pullbacks recorded in IDM

Downtrend (high < TOP, low <= BOT):
├─ Price making LL (Lower Low)
├─ Update puLow to new level
└─ Minor pullbacks recorded in IDM
```

---

### **PHASE 3: Major High/Low Update**

```
If new HIGH created (high > H):
├─ H := high
├─ HBar := current time
├─ L_lastHH := current low (inversion)
└─ Fetch idmLow from array

If new LOW created (low < L):
├─ L := low
├─ LBar := current time
├─ H_lastLL := current high (inversion)
└─ Fetch idmHigh from array
```

**Purpose:** Track macro structure & prepare IDM zones.

---

### **PHASE 4: Structure Mapping - CHoCH/BOS/IDM Logic**

```
┌─────────────────────────────────────────────┐
│        STRUCTURE MAPPING ENGINE              │
└─────────────────────────────────────────────┘

Current State: isCocUp (Uptrend)
└─ Waiting for: Price to break lastL (Create CHoCH down)
   
   ├─ If low < lastL:
   │  ├─ If close < lastL:
   │  │  └─ CHoCH CONFIRMED ✓
   │  │     ├─ Draw "CHoCH" label
   │  │     ├─ Set isCocUp = false
   │  │     ├─ Set isCocDn = true
   │  │     ├─ Trigger IDM search
   │  │     └─ Record lastH = H (previous high)
   │  │
   │  └─ Else:
   │     └─ Just a sweep (lastL touching but not breaking)
   │        └─ Sweep line drawn
   │
   └─ Else:
      └─ Uptrend continues
         └─ Monitor for BOS (Break of Structure) setup

Current State: isCocDn (Downtrend)  
└─ Waiting for: Price to break lastH (Create CHoCH up)
   
   ├─ If high > lastH:
   │  ├─ If close > lastH:
   │  │  └─ CHoCH CONFIRMED ✓
   │  │     └─ [Same process but opposite direction]
   │  │
   │  └─ Else:
   │     └─ Just a sweep
   │
   └─ Else:
      └─ Downtrend continues
```

---

### **PHASE 5: IDM Confirmation**

```
State: findIDM = true (Waiting for IDM break)
Current direction: isCocUp (Downtrend, looking for IDM Low)

└─ If low < idmLow:
   ├─ Previous IDM (inversion zone) has been BROKEN
   ├─ This confirms structure integrity
   ├─ Draw "IDM" dotted line
   ├─ Find & mark EXT OB (previous order block now extended)
   ├─ Update lastL := current low
   ├─ Clear IDM search flag
   └─ Reset for next CHoCH cycle
```

**What is IDM?**
- Internal Discontinuity Margin = Zone where price struggled when trend changed
- When IDM gets broken = True confirmation of structure change
- Used to validate CHoCH vs. false breakouts

---

### **PHASE 6: BOS Detection (Intermediate Move)**

```
State: isCocUp = true, findIDM = false
└─ Waiting for: Intermediate move (BOS) before full CHoCH

└─ If high > lastH:
   ├─ If close > lastH:
   │  └─ BOS CONFIRMED ✓
   │     ├─ Draw "BOS" dashed line
   │     ├─ Set findIDM = true
   │     ├─ Set isBosUp = true
   │     ├─ Now waiting for IDM break
   │     └─ Record lastH, lastL
   │
   └─ Else:
      └─ Sweep detected (no close above)
```

**Difference: BOS vs CHoCH**
- **BOS**: Partial structure break (intermediate)
- **CHoCH**: Full structure break with IDM confirmation

---

### **PHASE 7: POI (Point of Interest) - Order Block Creation**

```
POI Detection (Mother Bar Logic):
└─ Analyze bar at [3] bars back

   ├─ Swing HIGH Detection:
   │  └─ If high[3] > high[4] AND high[3] > high[2]:
   │     ├─ This is a SWING HIGH (local peak)
   │     ├─ Store: high_MOBS, low_MOBS, current_OBS
   │     ├─ Wait for price to break below low_MOBS
   │     └─ Set isSweepOBS = true
   │
   ├─ After Sweep (price breaks):
   │  └─ If low_MOBS > high[1]:
   │     ├─ SUPPLY zone created ✓
   │     ├─ Store: [time, high_MOBS, low_MOBS]
   │     └─ Color: Red/Bearish
   │
   └─ Swing LOW Detection:
      └─ [Same process, opposite direction]
```

**Mother Bar Modification:**
```
If POI type = "Mother Bar":
├─ Check if bar[2] is inside bar
└─ If yes:
   ├─ Extend zone to include mother bar high/low
   └─ More aggressive zone placement
```

---

### **PHASE 8: Zone Mitigation & Extension**

```
processZones() Function:
└─ For each Demand/Supply zone:

   ├─ TOUCH Scenario:
   │  └─ If high >= topZone (supply):
   │     ├─ Mark as TESTED
   │     ├─ Color change: Gray
   │     └─ No removal (accumulating touched zones)
   │
   ├─ BREAK & REVERSE Scenario:
   │  └─ If low < bottomZone AND close > topZone:
   │     ├─ Zone BROKEN in one direction
   │     ├─ Convert to DEMAND zone (opposite)
   │     ├─ This is "Breaker Block" concept
   │     └─ Color: Green (new demand)
   │
   ├─ MITIGATED Scenario:
   │  └─ If high >= bottomZone (from below):
   │     ├─ Mark zoneMit = 2 (mitigated)
   │     ├─ If extend enabled:
   │        └─ Add to mitigated boxes (extend on new breaks)
   │     └─ Keep in view (show broken path)
   │
   └─ EXPIRATION Scenario:
      └─ If age > 2000 bars:
         ├─ Old zone, likely invalid
         └─ Delete / Remove from array
```

---

### **PHASE 9: Order Flow Patterns (HH/HL/LL/LH)**

```
labelHL() Function (Major Order Flow):
└─ Detect HH, HL, LH, LL patterns at macro level

└─ Pattern: HH (Previous High > Current High comparison)
    ├─ If H > lastH:
    │  └─ Record in arrPrevPrs, arrPrevIdx
    │  
    └─ Next: If pattern becomes HL (High then Low):
       └─ Create Order Block box:
          ├─ Top: Previous High (arrPrevPrs)
          ├─ Bottom: Current Low
          ├─ Color: Blue (major bullish OF)
          └─ Add to: arrOBBullm[]

labelMn() Function (Minor Order Flow):
└─ Same logic but using puHigh/puLow (pullback levels)
   ├─ Creates arrOBBulls[] (minor OF)
   ├─ Color: Purple (minor bullish OF)
   └─ More frequent, smaller zones
```

---

### **PHASE 10: OB Testing & Alert System**

```
getProcess() Function:
└─ For each Order Block:

   ├─ VALIDATION Phase:
   │  └─ Is price on correct side?
   │     ├─ Bullish OB: low < bottom?
   │     └─ Bearish OB: high > top?
   │
   ├─ After VALIDATION:
   │  └─ If previously tested & now touched again:
   │     ├─ alertBullOf := true  (Alert fired!)
   │     ├─ Add to "Tested" array
   │     └─ Color: Gray (historical tested)
   │
   ├─ BREAK Scenario:
   │  └─ If OB breaks & close diverges:
   │     ├─ Delete / Remove from active
   │     └─ No longer useful
   │
   └─ LIMIT Enforcement:
      └─ Keep max 10 active OBs (cleanup old ones)
```

---

### **PHASE 11: Special Patterns**

#### **SCOB (Smart Candle Order Block)**
```
scob() Function:
└─ Detect rare high-probability setups:
   ├─ Inside bar[1] within OB zone
   ├─ Price breaks one side of inside bar
   ├─ Close OTHER side of range
   └─ Result: Extreme move likely (SCOB signal)
```

#### **OTE (Optimal Trade Entry)**
```
OTE Zones:
└─ Fibonacci-based zones (0.78, 0.61 levels)
   ├─ Drawn between last swing high/low
   ├─ Price retrace zones
   └─ Used for: Entry timing
```

---

## KEY CONCEPTS

| Term | Definition | Visualization |
|------|-----------|---|
| **CHoCH** | Change of Character - Trend reversal confirmed by IDM break | Dashed line + "CHoCH" label |
| **BOS** | Break of Structure - Intermediate move before CHoCH | Dashed line + "BOS" label |
| **IDM** | Internal Discontinuity Margin - Inversion zone traders respect | Dotted line + "IDM" label |
| **OB** | Order Block - Zone where institutional traders reacted | Colored box (green/red) |
| **Mitigation** | Price touches/enters OB zone | Box color turns gray |
| **EXT OB** | Extension OB - OB that extended after break | Extends until new test |
| **POI** | Point of Interest - Mother bar swing setup | Order blocks created here |
| **HH** | Higher High - Bullish continuation | Next OB entry (HL pattern) |
| **LL** | Lower Low - Bearish continuation | Next OB entry (LH pattern) |
| **HL** | Higher Low - Reversal signal off support | Creates bullish OF box |
| **LH** | Lower High - Reversal signal off resistance | Creates bearish OF box |
| **ISB** | Inside Bar - Consolidation pattern | Related to mother bar |
| **OSB** | Outside Bar - Expansion pattern | Bar not inside previous |
| **SCOB** | Smart Candle OB - High probability setup | Rare, high conviction trade |
| **OTE** | Optimal Trade Entry - Fibonacci retrace levels | Support/resistance zones |
| **FVG** | Fair Value Gap - Imbalance zones between candles | Optional visualization |
| **Swing Sweep** | Price touches last swing without closing beyond | "X" mark on chart |

---

## DATA FLOW VISUALIZATION

```
START (Every Bar Update)
│
├─→ [1] INSIDE BAR CHECK
│   └─→ isb() calculation
│       ├─→ Track motherBar (consolidation)
│       └─→ Use for POI detection
│
├─→ [2] HIGH/LOW ARRAY MANAGEMENT
│   └─→ Update arrTop, arrBot (recent 2 level tracking)
│
├─→ [3] MINOR STRUCTURE (Pullback Analysis)
│   ├─→ Check: High >= Top & Low <= Bot?
│   ├─→ If yes: Update puHigh/puLow, mark IDM
│   └─→ Label: "HH", "LH", "HL", "LL" patterns
│
├─→ [4] MAJOR HIGH/LOW UPDATE
│   ├─→ If new HIGH: Update H, fetch old IDM Low
│   └─→ If new LOW: Update L, fetch old IDM High
│
├─→ [5] STRUCTURE MAPPING (Core Logic)
│   ├─→ UPTREND State (isCocUp = true)
│   │   └─→ Watching for: low < lastL (CHoCH down)
│   │
│   ├─→ DOWNTREND State (isCocDn = true)
│   │   └─→ Watching for: high > lastH (CHoCH up)
│   │
│   ├─→ IDM CONFIRMATION
│   │   ├─→ findIDM = true? Check IDM levels
│   │   └─→ If broken: Mark EXT OB, draw IDM line
│   │
│   └─→ BOS (Intermediate)
│       ├─→ If high > lastH (no IDM yet): BOS signal
│       └─→ Set findIDM = true (wait for full CHoCH)
│
├─→ [6] POI (Mother Bar Order Blocks)
│   ├─→ Detect swing extremes (bar[3] analysis)
│   ├─→ Wait for sweep completion
│   └─→ Create supply (if breakout down)
│       or demand (if breakout up) zone
│
├─→ [7] ORDER FLOW PATTERNS
│   ├─→ labelHL(): Major OF (HH→HL, LL→LH)
│   │   └─→ Create boxes in arrOBBullm/Bear
│   │
│   └─→ labelMn(): Minor OF (same but pullback level)
│       └─→ Create boxes in arrOBBulls/Bears
│
├─→ [8] ZONE PROCESSING
│   ├─→ processZones() on demandZone array
│   ├─→ processZones() on supplyZone array
│   ├─→ Check: Touch? Break? Expired?
│   └─→ Handle: Markers, colors, extensions
│
├─→ [9] ORDER BLOCK VALIDATION
│   ├─→ getProcess(arrOBBullm) - Major bullish
│   ├─→ getProcess(arrOBBearm) - Major bearish
│   ├─→ getProcess(arrOBBulls) - Minor bullish
│   └─→ getProcess(arrOBBears) - Minor bearish
│       └─→ Check validation, mitigation, alerts
│
├─→ [10] SPECIAL PATTERNS
│   ├─→ scob() - Smart candle OB detection
│   ├─→ OTE zones - Fibonacci levels
│   └─→ PDH/PDL/Mid - Previous timeframe levels
│
└─→ [11] VISUALIZATION & ALERTS
    ├─→ Draw lines/boxes/labels
    ├─→ barcolor() for SCOB/ISB/OSB
    ├─→ alertcondition() firing
    └─→ END
```

---

## FUNCTION REFERENCE

### **Drawing Functions**

```pine
drawStructure(name, trend)
├─ Purpose: Draw CHoCH/BOS lines & labels
├─ Also: Find & mark EXT OB
└─ Return: [lastPrice, orderedBlock]

drawIDM(trend)
├─ Purpose: Draw IDM dotted line
├─ Also: Mark IDM OB (internal order block)
└─ Color: Gray (colorIDM)

drawLiveStrc(condition, direction, color1, color2, txt, length, lbl, ln)
├─ Purpose: Real-time structure line updates
├─ Updates line end to current time
└─ Used for: Live IDM, CHoCH, BOS monitoring

sweepHL(trend)
├─ Purpose: Mark when price sweeps & closes back
├─ Draws dotted line + optional "X" label
└─ Indicates: Failed breakout / Stop hunt
```

### **Zone Management Functions**

```pine
createBox(left, right, top, bottom, color)
└─→ Returns: box object (drawn zone)

handleZone(zoneArray, left, top, bot, color, isBull)
├─ Purpose: Add/merge order blocks
├─ Logic: Merge if zones overlap (mergeRatio = 10%)
└─ Return: Adds to zoneArray

processZones(zones, isSupply, zonesmit)
├─ Purpose: Check each zone for: Touch, Break, Expire
├─ Updates: zonesmit array (mitigation status)
└─ Return: isAlertextidm (bool)

removeZone(zoneArray, zone, zoneArrayisMit, isBull)
├─ Purpose: Remove zone or extend if showBrkob
├─ Actions: Delete OR add to mitigated boxes
└─ Update: zoneArrayisMit status
```

### **Pattern Detection Functions**

```pine
labelHL(trend)
├─ Purpose: Major order flow (HH/HL/LL/LH)
├─ Creates: Boxes in arrOBBullm / arrOBBearm
└─ Displays: Pattern labels

labelMn(trend)
├─ Purpose: Minor order flow
├─ Creates: Boxes in arrOBBulls / arrOBBears
└─ Displays: Arrows for pullback points

getProcess(arrOBBull, arrOBBear, arrOBBullisV, arrOBBearisV)
├─ Purpose: Validate & test order blocks
├─ Logic: Check side confirmation then mitigation
└─ Return: [alertBullOf, alertBearOf]
```

---

## ALERT CONDITIONS

The script fires 4 alert types:

```pine
alertcondition(alertBullOfMajor, "Major Bullish order flow")
alertcondition(alertBearOfMajor, "Major Bearish order flow")
alertcondition(alertBullOfMinor, "Minor Bullish order flow")
alertcondition(alertBearOfMinor, "Minor Bearish order flow")

alertcondition(isAlertextidmSell, "IDM EXT Alert Supply")
alertcondition(isAlertextidmBuy, "IDM EXT Alert Demand")
```

**When Fired?**
- Major/Minor: When OB is validated & tested
- IDM EXT: When EXT OB (extended order block) is mitigated

---

## SETTINGS RECOMMENDATION

**For Beginners:**
```
✓ True SMC Market Structure: ON
✓ Show OB: ON
✓ Show IDM OB: ON
✓ Show Minor OF: ON
✓ Show Major OF: ON
✗ Fair Value Gaps: OFF (useful later)
✗ Liquidity Levels: OFF (cluttered)
```

**For Advanced:**
```
✓ All above +
✓ Show Break EXT OB: ON (see extended zones)
✓ Fair Value Gaps: ON (additional confluence)
✓ Liquidity Levels: ON (confluence with HTF)
✓ Set Max OBs: 4-5 (cleaner, recent only)
```

---

## SUMMARY

**Smart Money Algo** automates the complex process of:
1. **Finding trends** (CHoCH based on IDM)
2. **Identifying reversion zones** (Order blocks)
3. **Confirming setups** (Pattern validation)
4. **Generating alerts** (When zones tested)

**Best Practice**: Use on 4H-Daily timeframes for cleaner signals. Combine with order flow analysis for high-conviction trades.

---

**Last Updated**: March 3, 2026  
**Status**: Complete Documentation
