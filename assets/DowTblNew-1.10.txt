//+------------------------------------------------------------------+
//| DowTblNew.mq5                                                    |
//| Dow Table New (Pine Script v4 color version) ported to MT5       |
//| Original Pine Script: (c) Syano-meon, MPL 2.0                    |
//+------------------------------------------------------------------+
#property copyright "Syano-meon (original Pine Script), MPL 2.0"
#property version   "1.10"
#property indicator_chart_window
#property indicator_buffers 1
#property indicator_plots   1
#property indicator_label1  "SMA"
#property indicator_type1   DRAW_LINE
#property indicator_color1  clrWhite
#property indicator_width1  2

enum ENUM_ZZ_MODE      { ZZ_PIVOT, ZZ_SMA, ZZ_DEV };
enum ENUM_PIVOT_TYPE   { PIVOT_HIGHLOW, PIVOT_CLOSE, PIVOT_OPEN };
enum ENUM_PRICE_MODE   { PRICE_WICK, PRICE_BODY };
enum ENUM_DEV_MODE     { DEV_AUTO_ATR, DEV_MANUAL };
enum ENUM_BOX_MODE     { BOX_ALL, BOX_LATEST };
enum ENUM_FVG_MODE     { FVG_EACH, FVG_BLOCK };
enum ENUM_STYLE_INPUT  { STYLE_SOLID_IN, STYLE_DASH_IN, STYLE_DOT_IN };
enum ENUM_TABLE_POS
  {
   TABLE_BOTTOM_RIGHT, // 右下
   TABLE_BOTTOM_LEFT,  // 左下
   TABLE_TOP_RIGHT,    // 右上
   TABLE_TOP_LEFT      // 左上
  };
enum ENUM_PANEL_SIZE
  {
   PANEL_SMALL,  // 小
   PANEL_MEDIUM, // 中
   PANEL_LARGE   // 大
  };

input group "基本";
input ENUM_ZZ_MODE    InpZzMode      = ZZ_PIVOT;       // ZigZagの方式
input ENUM_PIVOT_TYPE InpPivotType   = PIVOT_HIGHLOW;  // ダウ判定ラインの元
input ENUM_PRICE_MODE InpPriceMode   = PRICE_WICK;     // 高値・安値の取り方
input int             InpLookback    = 5;              // ピボット左右本数
input int             InpSmaLen      = 20;             // SMA期間（SMA基準用）
input int             InpConfBars    = 3;              // 確定本数（SMA基準用・1以上）
input bool            InpEdgeOk      = true;           // 端の極値も点にする（SMA基準用）
input ENUM_DEV_MODE   InpDevMode     = DEV_AUTO_ATR;   // 反転幅の決め方
input double          InpDevPct      = 0.5;            // 反転幅（％）
input int             InpAtrLen      = 14;             // ATR期間（自動用）
input double          InpAtrMult     = 2.5;            // ATR倍率（自動用）
input int             InpHistBars    = 3000;           // 計算する直近バー数（0=全期間）

input group "ZigZag";
input bool             InpShowZZ          = true;            // ZigZag（現在の時間足）を表示
input bool             InpShowLiveLeg     = true;            // ライブ脚（確定前の最後の1本）を表示
input ENUM_STYLE_INPUT InpLiveLegStyle    = STYLE_DOT_IN;    // ライブ脚の線種
input ENUM_STYLE_INPUT InpWarnStyle       = STYLE_DASH_IN;   // ダウ否定（警告）中の線種
input bool             InpShowSMA         = true;            // SMAを表示（SMA基準のとき）
input color            InpSmaCol          = clrWhite;        // SMAの色
input int              InpSmaTransparency = 0;               // SMAの透過度
input int              InpZzWidth         = 2;               // ZigZagの線の太さ
input color            InpZzUpCol         = C'255,82,82';    // 上昇ラインの色
input int              InpZzUpTransparency   = 0;            // 上昇ラインの透過度
input color            InpZzDownCol       = C'41,98,255';    // 下降ラインの色
input int              InpZzDownTransparency = 0;            // 下降ラインの透過度
input color            InpZzWarnUpCol     = C'129,199,132';  // 警告ラインの色（上昇中）
input int              InpZzWarnUpTransparency   = 0;        // 警告ライン（上昇中）の透過度
input color            InpZzWarnDownCol   = C'255,183,77';   // 警告ラインの色（下降中）
input int              InpZzWarnDownTransparency = 0;        // 警告ライン（下降中）の透過度

input group "ボックス";
input bool          InpShowBox            = true;         // ボックス（現在のブロック）を表示
input ENUM_BOX_MODE InpBoxMode            = BOX_ALL;      // 箱の塗り
input color         InpBoxUpCol           = C'255,82,82'; // 上昇ブロックの色
input int           InpBoxUpTransparency  = 85;           // 上昇ブロックの透過度
input color         InpBoxDownCol         = C'41,98,255'; // 下降ブロックの色
input int           InpBoxDownTransparency = 85;          // 下降ブロックの透過度

input group "FVG";
input bool          InpShowFvg            = true;            // FVGを表示
input ENUM_FVG_MODE InpFvgMode            = FVG_EACH;        // FVGの表示方法
input int           InpFvgMax             = 10;              // FVGの最大表示数（片側ずつ）
input double        InpFvgMinAtr          = 0.0;             // FVGの最小幅（ATR比）
input color         InpFvgBullCol         = C'33,219,201';   // FVG（サポート）の色
input int           InpFvgBullTransparency = 85;             // FVG（サポート）の透過度
input color         InpFvgBearCol         = C'191,32,219';   // FVG（レジスタンス）の色
input int           InpFvgBearTransparency = 85;             // FVG（レジスタンス）の透過度
input color         InpFvgBullUsedCol     = C'33,219,201';   // FVG（サポート・使用済み）の色
input int           InpFvgBullUsedTransparency = 100;        // FVG（サポート・使用済み）の透過度
input color         InpFvgBearUsedCol     = C'191,32,219';   // FVG（レジスタンス・使用済み）の色
input int           InpFvgBearUsedTransparency = 100;        // FVG（レジスタンス・使用済み）の透過度

input group "時間足の選択";
input ENUM_TIMEFRAMES InpTf1 = PERIOD_M5;   // 時間足１
input ENUM_TIMEFRAMES InpTf2 = PERIOD_M15;  // 時間足２
input ENUM_TIMEFRAMES InpTf3 = PERIOD_H1;   // 時間足３
input ENUM_TIMEFRAMES InpTf4 = PERIOD_H4;   // 時間足４
input ENUM_TIMEFRAMES InpTf5 = PERIOD_D1;   // 時間足５
input ENUM_TIMEFRAMES InpTf6 = PERIOD_W1;   // 時間足６
input ENUM_TIMEFRAMES InpTf7 = PERIOD_MN1;  // 時間足７

input group "レジサポライン";
input bool  InpShowLv1 = true;             // 時間足1のレジサポライン表示
input color InpCol1    = clrRed;           // 時間足1の色
input bool  InpShowLv2 = true;             // 時間足2のレジサポライン表示
input color InpCol2    = C'253,152,0';     // 時間足2の色
input bool  InpShowLv3 = true;             // 時間足3のレジサポライン表示
input color InpCol3    = clrYellow;        // 時間足3の色
input bool  InpShowLv4 = true;             // 時間足4のレジサポライン表示
input color InpCol4    = clrGreen;         // 時間足4の色
input bool  InpShowLv5 = true;             // 時間足5のレジサポライン表示
input color InpCol5    = C'0,217,255';     // 時間足5の色
input bool  InpShowLv6 = false;            // 時間足6のレジサポライン表示
input color InpCol6    = C'33,37,243';     // 時間足6の色
input bool  InpShowLv7 = false;            // 時間足7のレジサポライン表示
input color InpCol7    = clrPurple;        // 時間足7の色
input int   InpLevelWidth      = 1;        // レジサポライン線の太さ
input bool  InpShowMidlines    = true;     // 全時間足の中間ライン（半値）を表示
input int   InpMidTransparency = 50;       // 半値ラインの透過度

input group "表示";
input ENUM_TABLE_POS InpTablePos          = TABLE_BOTTOM_RIGHT; // パネル配置（右下／左下／右上／左上）
input ENUM_PANEL_SIZE InpPanelSize        = PANEL_SMALL;        // パネルサイズ（小／中／大）
input ENUM_TABLE_POS InpSwitchPos         = TABLE_BOTTOM_RIGHT;     // ON/OFFスイッチの配置（右下／左下／右上／左上）
input int            InpCellWidth         = 5;                  // セルの幅
input color          InpTblUpCol          = C'255,82,82';       // テーブルの色（▲・△）
input color          InpTblDownCol        = C'41,98,255';       // テーブルの色（▼・▽）
input color          InpTblNeutralCol     = C'226,223,223';     // テーブルの色（―）
input int            InpTblBgTransparency = 70;                 // セル背景の透過度
input color          InpTblFrameCol       = clrWhite;           // テーブルの枠の色
input int            InpTblFrameTransparency = 0;               // テーブル枠の透過度

//+------------------------------------------------------------------+
struct Bar
  {
   datetime          t;
   double            o, h, l, c;
  };

struct PastBox
  {
   datetime          left, right;
   double            hi, lo;
   int               state;
  };

struct Engine
  {
   // points
   int               ptBar[];
   double            ptPrice[];
   datetime          ptTime[];
   int               ptState[];
   int               ptWarn[];
   int               lastPtType;
   double            lastPrice;
   int               ptCount;
   // dow state
   int               state;
   double            evalHi, evalLo, lastHi, lastLo;
   bool              flagHi, flagLo;
   double            boxHi, boxLo;
   datetime          boxHiT, boxLoT;
   double            watchLo, watchHi;
   double            prevHi, prevLo;
   // levels
   double            highLevel, lowLevel;
   datetime          timeHigh, timeLow;
   // SMA-mode run
   int               runSide, runLen, runStart, runEnd, runExtBar;
   double            runExt;
   double            pendHi, pendLo;
   int               pendHiBar, pendLoBar;
   // dev-mode
   int               devDir, devCandHiBar, devCandLoBar;
   double            devCandHi, devCandLo;
   // live candidate (non-SMA)
   double            genExt;
   int               genExtBar;
   datetime          genExtTime;
   PastBox           pastBoxes[];
  };

struct HtfResult
  {
   int               state;
   double            boxHi, boxLo;
   double            highLevel, lowLevel;
   datetime          timeHigh, timeLow;
   bool              valid;
  };

struct Fvg
  {
   datetime          t;
   double            top, bot;
   int               dir;
   bool              used;
  };

string     PREFIX = "DowTblNew_";
double     SmaBuffer[];
Engine     gChart;
HtfResult  gHtf[7];
Fvg        gFvg[];
datetime   gLastBarTime = 0;
Bar        gBars[];
int        gBarsN = 0;
bool       gEnabled = true;
int        gBufOffset = 0;
int        gRatesTotal = 0;
string     BTN_NAME = "DowTblNewSwitch";
ENUM_TIMEFRAMES gTf[7];

//+------------------------------------------------------------------+
// MT5 chart objects ignore alpha, so transparency is reproduced by
// blending the color with the chart background color.
color Argb(color clr, int transparency)
  {
   int tr = MathMax(0, MathMin(100, transparency));
   if(tr == 0) return clr;
   color bg = (color)ChartGetInteger(0, CHART_COLOR_BACKGROUND);
   double a = (100 - tr) / 100.0;
   // MQL5 color layout is 0x00BBGGRR
   int r = (int)MathRound((clr & 0xFF) * a + (bg & 0xFF) * (1 - a));
   int g = (int)MathRound(((clr >> 8) & 0xFF) * a + ((bg >> 8) & 0xFF) * (1 - a));
   int b = (int)MathRound(((clr >> 16) & 0xFF) * a + ((bg >> 16) & 0xFF) * (1 - a));
   return (color)((b << 16) | (g << 8) | r);
  }

ENUM_LINE_STYLE StyleOf(ENUM_STYLE_INPUT st)
  {
   if(st == STYLE_DASH_IN) return STYLE_DASH;
   if(st == STYLE_DOT_IN)  return STYLE_DOT;
   return STYLE_SOLID;
  }

color LineCol(int s)
  {
   if(s == 1) return Argb(InpZzUpCol, InpZzUpTransparency);
   if(s == 2) return Argb(InpZzDownCol, InpZzDownTransparency);
   if(s == 3) return Argb(InpZzWarnUpCol, InpZzWarnUpTransparency);
   if(s == 4) return Argb(InpZzWarnDownCol, InpZzWarnDownTransparency);
   return clrGray;
  }

color BoxCol(int s)
  {
   return (s == 1) ? Argb(InpBoxUpCol, InpBoxUpTransparency)
                   : Argb(InpBoxDownCol, InpBoxDownTransparency);
  }

double SrcH(const Bar &b)
  {
   if(InpPivotType == PIVOT_CLOSE) return b.c;
   if(InpPivotType == PIVOT_OPEN)  return b.o;
   if(InpPriceMode == PRICE_BODY)  return MathMax(b.o, b.c);
   return b.h;
  }

double SrcL(const Bar &b)
  {
   if(InpPivotType == PIVOT_CLOSE) return b.c;
   if(InpPivotType == PIVOT_OPEN)  return b.o;
   if(InpPriceMode == PRICE_BODY)  return MathMin(b.o, b.c);
   return b.l;
  }

// SMA / ATR (Wilder RMA, same as Pine ta.atr) arrays, EMPTY_VALUE if na
void CalcSmaAtr(const Bar &bars[], int n, double &sma[], double &atr[], int atrLen)
  {
   ArrayResize(sma, n);
   ArrayResize(atr, n);
   double sum = 0;
   double rma = EMPTY_VALUE;
   for(int i = 0; i < n; i++)
     {
      sum += bars[i].c;
      if(i >= InpSmaLen) sum -= bars[i - InpSmaLen].c;
      sma[i] = (i >= InpSmaLen - 1) ? sum / InpSmaLen : EMPTY_VALUE;

      double tr = bars[i].h - bars[i].l;
      if(i > 0)
         tr = MathMax(tr, MathMax(MathAbs(bars[i].h - bars[i - 1].c),
                                  MathAbs(bars[i].l - bars[i - 1].c)));
      if(i == atrLen - 1)
        {
         double s = 0;
         for(int j = 0; j <= i; j++)
           {
            double t = bars[j].h - bars[j].l;
            if(j > 0)
               t = MathMax(t, MathMax(MathAbs(bars[j].h - bars[j - 1].c),
                                      MathAbs(bars[j].l - bars[j - 1].c)));
            s += t;
           }
         rma = s / atrLen;
        }
      else if(i >= atrLen)
         rma = (rma * (atrLen - 1) + tr) / atrLen;
      atr[i] = (i >= atrLen - 1) ? rma : EMPTY_VALUE;
     }
  }

void ResetEngine(Engine &e)
  {
   ArrayResize(e.ptBar, 0);
   ArrayResize(e.ptPrice, 0);
   ArrayResize(e.ptTime, 0);
   ArrayResize(e.ptState, 0);
   ArrayResize(e.ptWarn, 0);
   ArrayResize(e.pastBoxes, 0);
   e.lastPtType = 0; e.lastPrice = EMPTY_VALUE; e.ptCount = 0;
   e.state = 0;
   e.evalHi = EMPTY_VALUE; e.evalLo = EMPTY_VALUE;
   e.lastHi = EMPTY_VALUE; e.lastLo = EMPTY_VALUE;
   e.flagHi = false; e.flagLo = false;
   e.boxHi = EMPTY_VALUE; e.boxLo = EMPTY_VALUE;
   e.boxHiT = 0; e.boxLoT = 0;
   e.watchLo = EMPTY_VALUE; e.watchHi = EMPTY_VALUE;
   e.prevHi = EMPTY_VALUE; e.prevLo = EMPTY_VALUE;
   e.highLevel = EMPTY_VALUE; e.lowLevel = EMPTY_VALUE;
   e.timeHigh = 0; e.timeLow = 0;
   e.runSide = 0; e.runLen = 0; e.runStart = 0; e.runEnd = 0; e.runExtBar = 0;
   e.runExt = EMPTY_VALUE;
   e.pendHi = EMPTY_VALUE; e.pendLo = EMPTY_VALUE;
   e.pendHiBar = 0; e.pendLoBar = 0;
   e.devDir = 0; e.devCandHi = EMPTY_VALUE; e.devCandLo = EMPTY_VALUE;
   e.devCandHiBar = 0; e.devCandLoBar = 0;
   e.genExt = EMPTY_VALUE; e.genExtBar = 0; e.genExtTime = 0;
  }

bool IsNa(double v) { return v == EMPTY_VALUE; }

//+------------------------------------------------------------------+
//| Core state machine: identical logic to Pine f_getHTF / chart ZZ  |
//+------------------------------------------------------------------+
void ProcessBars(const Bar &bars[], int n, Engine &e, bool collectBoxes)
  {
   ResetEngine(e);
   if(n <= 0) return;
   double sma[], atr[];
   CalcSmaAtr(bars, n, sma, atr, InpAtrLen);

   for(int i = 0; i < n; i++)
     {
      bool active = (InpHistBars == 0 || i > n - 1 - InpHistBars);
      double srcH = SrcH(bars[i]);
      double srcL = SrcL(bars[i]);

      //--- SMA mode run tracking
      int side = 0;
      if(sma[i] != EMPTY_VALUE)
         side = (bars[i].l > sma[i]) ? 1 : (bars[i].h < sma[i]) ? -1 : 0;
      if(InpZzMode == ZZ_SMA && active && side != e.runSide)
        {
         if(e.runSide == 1 && e.runLen >= InpConfBars &&
            (InpEdgeOk || (e.runExtBar > e.runStart && e.runExtBar < e.runEnd)))
            if(IsNa(e.pendHi) || e.runExt > e.pendHi)
              { e.pendHi = e.runExt; e.pendHiBar = e.runExtBar; }
         if(e.runSide == -1 && e.runLen >= InpConfBars &&
            (InpEdgeOk || (e.runExtBar > e.runStart && e.runExtBar < e.runEnd)))
            if(IsNa(e.pendLo) || e.runExt < e.pendLo)
              { e.pendLo = e.runExt; e.pendLoBar = e.runExtBar; }
         e.runSide = side;
         e.runLen = (side != 0) ? 1 : 0;
         e.runStart = i; e.runEnd = i;
         e.runExt = (side == 1) ? srcH : (side == -1) ? srcL : EMPTY_VALUE;
         e.runExtBar = i;
        }
      else if(InpZzMode == ZZ_SMA && active && side != 0)
        {
         e.runLen++;
         e.runEnd = i;
         if(e.runSide == 1 && srcH > e.runExt)  { e.runExt = srcH; e.runExtBar = i; }
         if(e.runSide == -1 && srcL < e.runExt) { e.runExt = srcL; e.runExtBar = i; }
        }

      int    cType = 0;
      double cPrice = EMPTY_VALUE;
      int    cBar = i;
      datetime cTime = bars[i].t;

      if(InpZzMode == ZZ_SMA && active)
        {
         if(e.runSide == 1 && e.runLen == InpConfBars && !IsNa(e.pendLo))
           {
            cType = -1; cPrice = e.pendLo; cBar = e.pendLoBar;
            cTime = bars[cBar].t; e.pendLo = EMPTY_VALUE;
           }
         if(e.runSide == -1 && e.runLen == InpConfBars && !IsNa(e.pendHi))
           {
            cType = 1; cPrice = e.pendHi; cBar = e.pendHiBar;
            cTime = bars[cBar].t; e.pendHi = EMPTY_VALUE;
           }
        }
      else if(InpZzMode == ZZ_PIVOT && active && i >= InpLookback)
        {
         int p = i - InpLookback;
         if(p >= InpLookback)
           {
            double ph = SrcH(bars[p]);
            double pl = SrcL(bars[p]);
            bool isHi = true, isLo = true;
            for(int j = p - InpLookback; j <= p + InpLookback; j++)
              {
               if(j == p) continue;
               if(SrcH(bars[j]) >= ph) isHi = false;
               if(SrcL(bars[j]) <= pl) isLo = false;
              }
            if(isHi)      { cType = 1;  cPrice = ph; cBar = p; cTime = bars[p].t; }
            else if(isLo) { cType = -1; cPrice = pl; cBar = p; cTime = bars[p].t; }
           }
        }
      else if(InpZzMode == ZZ_DEV && active)
        {
         double devPctEff = InpDevPct;
         if(InpDevMode == DEV_AUTO_ATR && atr[i] != EMPTY_VALUE && bars[i].c != 0)
            devPctEff = atr[i] / bars[i].c * 100.0 * InpAtrMult;
         if(IsNa(e.devCandHi) || srcH > e.devCandHi) { e.devCandHi = srcH; e.devCandHiBar = i; }
         if(IsNa(e.devCandLo) || srcL < e.devCandLo) { e.devCandLo = srcL; e.devCandLoBar = i; }
         bool downBreak = !IsNa(e.devCandHi) && srcL <= e.devCandHi * (1 - devPctEff / 100.0);
         bool upBreak   = !IsNa(e.devCandLo) && srcH >= e.devCandLo * (1 + devPctEff / 100.0);
         if((e.devDir == 1 || e.devDir == 0) && downBreak && !IsNa(e.devCandLo))
           {
            cType = 1; cPrice = e.devCandHi; cBar = e.devCandHiBar; cTime = bars[cBar].t;
            e.devDir = -1; e.devCandLo = srcL; e.devCandLoBar = i;
           }
         else if((e.devDir == -1 || e.devDir == 0) && upBreak && !IsNa(e.devCandHi))
           {
            cType = -1; cPrice = e.devCandLo; cBar = e.devCandLoBar; cTime = bars[cBar].t;
            e.devDir = 1; e.devCandHi = srcH; e.devCandHiBar = i;
           }
        }

      if(!active) cType = 0;

      if(cType == 1)  { e.highLevel = cPrice; e.timeHigh = cTime; }
      if(cType == -1) { e.lowLevel = cPrice;  e.timeLow = cTime; }

      if(cType != 0)
        {
         bool same = (e.ptCount > 0 && cType == e.lastPtType);
         bool more = same && ((cType == 1 && cPrice > e.lastPrice) ||
                              (cType == -1 && cPrice < e.lastPrice));
         bool doProcess = (!same || more);
         bool isNew = !same;
         if(doProcess)
           {
            e.lastPrice = cPrice;
            if(isNew)
              {
               int sz = ArraySize(e.ptBar);
               ArrayResize(e.ptBar, sz + 1);   e.ptBar[sz] = cBar;
               ArrayResize(e.ptPrice, sz + 1); e.ptPrice[sz] = cPrice;
               ArrayResize(e.ptTime, sz + 1);  e.ptTime[sz] = cTime;
               ArrayResize(e.ptState, sz + 1); e.ptState[sz] = 0;
               ArrayResize(e.ptWarn, sz + 1);  e.ptWarn[sz] = 0;
               e.ptCount++;
               e.lastPtType = cType;
              }
            else
              {
               int sz = ArraySize(e.ptBar);
               e.ptBar[sz - 1] = cBar;
               e.ptPrice[sz - 1] = cPrice;
               e.ptTime[sz - 1] = cTime;
              }
            e.genExt = EMPTY_VALUE;
            if(isNew && cType == 1)  e.prevHi = e.lastHi;
            if(isNew && cType == -1) e.prevLo = e.lastLo;
            if(cType == 1)  e.lastHi = cPrice;
            if(cType == -1) e.lastLo = cPrice;
            if(cType == 1)  e.flagHi = true;
            if(cType == -1) e.flagLo = true;

            int nP = ArraySize(e.ptTime);
            datetime hiT = 0, loT = 0;
            if(nP >= 2)
              {
               hiT = e.ptTime[(e.lastPtType == 1) ? nP - 1 : nP - 2];
               loT = e.ptTime[(e.lastPtType == 1) ? nP - 2 : nP - 1];
              }

            if(e.state == 1 && cType == 1 && (IsNa(e.boxHi) || cPrice > e.boxHi))
              {
               e.boxHi = cPrice; e.boxLo = e.lastLo;
               e.boxHiT = cTime; e.boxLoT = loT;
               e.watchLo = EMPTY_VALUE;
              }
            if(e.state == 1 && cType == -1)
              {
               bool breakDn = (!IsNa(e.watchLo) && cPrice < e.watchLo);
               if(breakDn)
                 {
                  if(collectBoxes && InpShowBox && InpBoxMode == BOX_ALL &&
                     !IsNa(e.boxHi) && e.boxHiT != 0 && e.boxLoT != 0)
                    {
                     int sz = ArraySize(e.pastBoxes);
                     ArrayResize(e.pastBoxes, sz + 1);
                     e.pastBoxes[sz].left = (e.boxHiT < e.boxLoT ? e.boxHiT : e.boxLoT);
                     e.pastBoxes[sz].right = bars[i].t;
                     e.pastBoxes[sz].hi = e.boxHi;
                     e.pastBoxes[sz].lo = e.boxLo;
                     e.pastBoxes[sz].state = 1;
                    }
                  e.state = 2;
                  e.boxHi = e.lastHi; e.boxLo = cPrice;
                  e.boxHiT = hiT; e.boxLoT = cTime;
                  e.watchLo = EMPTY_VALUE; e.watchHi = EMPTY_VALUE;
                 }
               else if(IsNa(e.boxLo) || cPrice < e.boxLo)
                 {
                  if(IsNa(e.watchLo) || cPrice < e.watchLo) e.watchLo = cPrice;
                 }
              }
            if(e.state == 2 && cType == -1 && (IsNa(e.boxLo) || cPrice < e.boxLo))
              {
               e.boxLo = cPrice; e.boxHi = e.lastHi;
               e.boxLoT = cTime; e.boxHiT = hiT;
               e.watchHi = EMPTY_VALUE;
              }
            if(e.state == 2 && cType == 1)
              {
               bool breakUp = (!IsNa(e.watchHi) && cPrice > e.watchHi);
               if(breakUp)
                 {
                  if(collectBoxes && InpShowBox && InpBoxMode == BOX_ALL &&
                     !IsNa(e.boxHi) && e.boxHiT != 0 && e.boxLoT != 0)
                    {
                     int sz = ArraySize(e.pastBoxes);
                     ArrayResize(e.pastBoxes, sz + 1);
                     e.pastBoxes[sz].left = (e.boxHiT < e.boxLoT ? e.boxHiT : e.boxLoT);
                     e.pastBoxes[sz].right = bars[i].t;
                     e.pastBoxes[sz].hi = e.boxHi;
                     e.pastBoxes[sz].lo = e.boxLo;
                     e.pastBoxes[sz].state = 2;
                    }
                  e.state = 1;
                  e.boxHi = cPrice; e.boxLo = e.lastLo;
                  e.boxHiT = cTime; e.boxLoT = loT;
                  e.watchHi = EMPTY_VALUE; e.watchLo = EMPTY_VALUE;
                 }
               else if(IsNa(e.boxHi) || cPrice > e.boxHi)
                 {
                  if(IsNa(e.watchHi) || cPrice > e.watchHi) e.watchHi = cPrice;
                 }
              }
            if(e.flagHi && e.flagLo && !IsNa(e.evalHi) && !IsNa(e.evalLo) && e.state == 0)
              {
               bool hh = e.lastHi > e.evalHi;
               bool hl = e.lastLo > e.evalLo;
               bool lh = e.lastHi < e.evalHi;
               bool ll = e.lastLo < e.evalLo;
               if(hh && hl) e.state = 1;
               if(lh && ll) e.state = 2;
               if(e.state == 1 || e.state == 2)
                 {
                  e.boxHi = e.lastHi; e.boxLo = e.lastLo;
                  e.boxHiT = hiT; e.boxLoT = loT;
                 }
              }
            if(e.flagHi && e.flagLo)
              {
               e.evalHi = e.lastHi; e.evalLo = e.lastLo;
               e.flagHi = false; e.flagLo = false;
              }
            int sz = ArraySize(e.ptState);
            if(sz > 0)
              {
               e.ptState[sz - 1] = e.state;
               int w = (!IsNa(e.watchLo) || !IsNa(e.watchHi)) ? 1 : 0;
               e.ptWarn[sz - 1] = MathMax(e.ptWarn[sz - 1], w);
              }
           }
        }

      // live candidate tracking (non-SMA modes)
      if(active && InpZzMode != ZZ_SMA && e.lastPtType == 1 &&
         (IsNa(e.genExt) || srcL < e.genExt))
        { e.genExt = srcL; e.genExtBar = i; e.genExtTime = bars[i].t; }
      if(active && InpZzMode != ZZ_SMA && e.lastPtType == -1 &&
         (IsNa(e.genExt) || srcH > e.genExt))
        { e.genExt = srcH; e.genExtBar = i; e.genExtTime = bars[i].t; }
     }
  }

int DispState(int state, double boxHi, double boxLo, double curHi, double curLo)
  {
   if(state == 1 && !IsNa(boxLo) && curLo < boxLo) return 3;
   if(state == 2 && !IsNa(boxHi) && curHi > boxHi) return 4;
   return state;
  }

//+------------------------------------------------------------------+
void DrawTrend(string name, datetime t1, double p1, datetime t2, double p2,
               color clr, int width, ENUM_LINE_STYLE style, bool rayRight)
  {
   if(ObjectFind(0, name) < 0)
      ObjectCreate(0, name, OBJ_TREND, 0, t1, p1, t2, p2);
   ObjectSetInteger(0, name, OBJPROP_TIME, 0, t1);
   ObjectSetDouble(0, name, OBJPROP_PRICE, 0, p1);
   ObjectSetInteger(0, name, OBJPROP_TIME, 1, t2);
   ObjectSetDouble(0, name, OBJPROP_PRICE, 1, p2);
   ObjectSetInteger(0, name, OBJPROP_COLOR, clr);
   ObjectSetInteger(0, name, OBJPROP_WIDTH, width);
   ObjectSetInteger(0, name, OBJPROP_STYLE, style);
   ObjectSetInteger(0, name, OBJPROP_RAY_RIGHT, rayRight);
   ObjectSetInteger(0, name, OBJPROP_ZORDER, 10);
   ObjectSetInteger(0, name, OBJPROP_SELECTABLE, false);
   ObjectSetInteger(0, name, OBJPROP_HIDDEN, true);
  }

void DrawRect(string name, datetime t1, double p1, datetime t2, double p2, color clr)
  {
   if(ObjectFind(0, name) < 0)
      ObjectCreate(0, name, OBJ_RECTANGLE, 0, t1, p1, t2, p2);
   ObjectSetInteger(0, name, OBJPROP_TIME, 0, t1);
   ObjectSetDouble(0, name, OBJPROP_PRICE, 0, p1);
   ObjectSetInteger(0, name, OBJPROP_TIME, 1, t2);
   ObjectSetDouble(0, name, OBJPROP_PRICE, 1, p2);
   ObjectSetInteger(0, name, OBJPROP_COLOR, clr);
   ObjectSetInteger(0, name, OBJPROP_FILL, true);
   ObjectSetInteger(0, name, OBJPROP_BACK, true);
   ObjectSetInteger(0, name, OBJPROP_ZORDER, 0);
   ObjectSetInteger(0, name, OBJPROP_SELECTABLE, false);
   ObjectSetInteger(0, name, OBJPROP_HIDDEN, true);
  }

string TfLabel(ENUM_TIMEFRAMES tf)
  {
   switch(tf)
     {
      case PERIOD_M1:  return "1";
      case PERIOD_M2:  return "2";
      case PERIOD_M3:  return "3";
      case PERIOD_M4:  return "4";
      case PERIOD_M5:  return "5";
      case PERIOD_M6:  return "6";
      case PERIOD_M10: return "10";
      case PERIOD_M12: return "12";
      case PERIOD_M15: return "15";
      case PERIOD_M20: return "20";
      case PERIOD_M30: return "30";
      case PERIOD_H1:  return "60";
      case PERIOD_H2:  return "120";
      case PERIOD_H3:  return "180";
      case PERIOD_H4:  return "240";
      case PERIOD_H6:  return "360";
      case PERIOD_H8:  return "480";
      case PERIOD_H12: return "720";
      case PERIOD_D1:  return "D";
      case PERIOD_W1:  return "W";
      case PERIOD_MN1: return "M";
     }
   return EnumToString(tf);
  }

void DrawTable(const Bar &cur)
  {
   int cellW, cellH, fontSize;
   if(InpPanelSize == PANEL_LARGE)
     { cellW = MathMax(40, InpCellWidth * 24); cellH = 44; fontSize = 13; }
   else if(InpPanelSize == PANEL_MEDIUM)
     { cellW = MathMax(30, InpCellWidth * 18); cellH = 34; fontSize = 11; }
   else
     { cellW = MathMax(24, InpCellWidth * 11); cellH = 24; fontSize = 9; }
   int margin = 12;
   ENUM_BASE_CORNER corner = CORNER_RIGHT_LOWER;
   if(InpTablePos == TABLE_BOTTOM_LEFT) corner = CORNER_LEFT_LOWER;
   if(InpTablePos == TABLE_TOP_RIGHT)   corner = CORNER_RIGHT_UPPER;
   if(InpTablePos == TABLE_TOP_LEFT)    corner = CORNER_LEFT_UPPER;
   bool isRight = (corner == CORNER_RIGHT_LOWER || corner == CORNER_RIGHT_UPPER);
   bool isLower = (corner == CORNER_RIGHT_LOWER || corner == CORNER_LEFT_LOWER);

   for(int i = 0; i < 7; i++)
     {
      bool invalid = PeriodSeconds(gTf[i]) < PeriodSeconds((ENUM_TIMEFRAMES)_Period);
      int dsp = 0;
      if(!invalid && gHtf[i].valid)
        {
         double hi = iHigh(_Symbol, gTf[i], 0);
         double lo = iLow(_Symbol, gTf[i], 0);
         dsp = DispState(gHtf[i].state, gHtf[i].boxHi, gHtf[i].boxLo, hi, lo);
        }
      string glyph = "";
      color cellCol = InpTblNeutralCol;
      if(!invalid)
        {
         glyph = (dsp == 1) ? "▲" : (dsp == 3) ? "△" : (dsp == 2) ? "▼" :
                 (dsp == 4) ? "▽" : "―";
         cellCol = (dsp == 1 || dsp == 3) ? InpTblUpCol :
                   (dsp == 2 || dsp == 4) ? InpTblDownCol : InpTblNeutralCol;
        }
      int x = isRight ? margin + (7 - i) * cellW : margin + i * cellW;
      // 左上配置ではON/OFFスイッチ（左上10,10・高さ24）の下へずらす
      bool sameTop = (InpTablePos == InpSwitchPos) &&
                     (InpTablePos == TABLE_TOP_LEFT ||
                      InpTablePos == TABLE_TOP_RIGHT);
      int y = sameTop ? margin + 34 : margin;

      // One button object per cell: MT5 centers the text itself,
      // so background and glyph can never drift apart.
      ObjectDelete(0, PREFIX + "celltxt" + IntegerToString(i));
      string bg = PREFIX + "cell" + IntegerToString(i);
      if(ObjectFind(0, bg) < 0)
         ObjectCreate(0, bg, OBJ_BUTTON, 0, 0, 0);
      ObjectSetInteger(0, bg, OBJPROP_CORNER, corner);
      ObjectSetInteger(0, bg, OBJPROP_XDISTANCE, x);
      ObjectSetInteger(0, bg, OBJPROP_YDISTANCE, isLower ? y + cellH : y);
      ObjectSetInteger(0, bg, OBJPROP_XSIZE, cellW);
      ObjectSetInteger(0, bg, OBJPROP_YSIZE, cellH);
      ObjectSetString(0, bg, OBJPROP_TEXT, glyph + TfLabel(gTf[i]));
      ObjectSetString(0, bg, OBJPROP_FONT, "Arial");
      ObjectSetInteger(0, bg, OBJPROP_FONTSIZE, fontSize);
      ObjectSetInteger(0, bg, OBJPROP_COLOR, cellCol);
      ObjectSetInteger(0, bg, OBJPROP_BGCOLOR, Argb(cellCol, InpTblBgTransparency));
      ObjectSetInteger(0, bg, OBJPROP_BORDER_COLOR,
                       Argb(InpTblFrameCol, InpTblFrameTransparency));
      ObjectSetInteger(0, bg, OBJPROP_STATE, false);
      ObjectSetInteger(0, bg, OBJPROP_BACK, false);
      ObjectSetInteger(0, bg, OBJPROP_ZORDER, 90);
      ObjectSetInteger(0, bg, OBJPROP_SELECTABLE, false);
      ObjectSetInteger(0, bg, OBJPROP_HIDDEN, true);
     }
  }

//+------------------------------------------------------------------+
void FullCalc(const Bar &bars[], int n, int bufOffset, int ratesTotal)
  {
   ProcessBars(bars, n, gChart, true);

   // SMA buffer
   double sma[], atr[], smaTmp[], fvgAtr[];
   CalcSmaAtr(bars, n, sma, atr, InpAtrLen);
   CalcSmaAtr(bars, n, smaTmp, fvgAtr, 14);
   for(int i = 0; i < ratesTotal; i++) SmaBuffer[i] = EMPTY_VALUE;
   for(int i = 0; i < n; i++)
      SmaBuffer[bufOffset + i] = (InpZzMode == ZZ_SMA && InpShowSMA &&
                                  sma[i] != EMPTY_VALUE) ? sma[i] : EMPTY_VALUE;

   // HTF results
   for(int k = 0; k < 7; k++)
     {
      gHtf[k].valid = false;
      gHtf[k].state = 0;
      gHtf[k].boxHi = EMPTY_VALUE; gHtf[k].boxLo = EMPTY_VALUE;
      gHtf[k].highLevel = EMPTY_VALUE; gHtf[k].lowLevel = EMPTY_VALUE;
      gHtf[k].timeHigh = 0; gHtf[k].timeLow = 0;
      if(PeriodSeconds(gTf[k]) < PeriodSeconds((ENUM_TIMEFRAMES)_Period)) continue;
      int want = (InpHistBars == 0) ? 10000 : InpHistBars + 500;
      MqlRates rates[];
      int copied = CopyRates(_Symbol, gTf[k], 0, want, rates);
      if(copied <= 0) continue;
      Bar hb[];
      ArrayResize(hb, copied);
      for(int i = 0; i < copied; i++)
        {
         hb[i].t = rates[i].time;
         hb[i].o = rates[i].open; hb[i].h = rates[i].high;
         hb[i].l = rates[i].low;  hb[i].c = rates[i].close;
        }
      Engine e;
      ProcessBars(hb, copied, e, false);
      gHtf[k].valid = true;
      gHtf[k].state = e.state;
      gHtf[k].boxHi = e.boxHi; gHtf[k].boxLo = e.boxLo;
      gHtf[k].highLevel = e.highLevel; gHtf[k].lowLevel = e.lowLevel;
      gHtf[k].timeHigh = e.timeHigh; gHtf[k].timeLow = e.timeLow;
     }

   // FVG (last 5000 chart bars, same span as Pine free chart)
   ArrayResize(gFvg, 0);
   if(InpShowFvg)
     {
      int start = MathMax(3, n - 5000);
      int bullCnt = 0, bearCnt = 0;
      for(int i = start; i < n; i++)
        {
         bool bull = bars[i - 1].l > bars[i - 3].h &&
                     (InpFvgMinAtr <= 0 ||
                      (fvgAtr[i] != EMPTY_VALUE &&
                       bars[i - 1].l - bars[i - 3].h >= InpFvgMinAtr * fvgAtr[i]));
         bool bear = bars[i - 1].h < bars[i - 3].l &&
                     (InpFvgMinAtr <= 0 ||
                      (fvgAtr[i] != EMPTY_VALUE &&
                       bars[i - 3].l - bars[i - 1].h >= InpFvgMinAtr * fvgAtr[i]));
         int pushDir = 0;
         if(bull)
           {
            int sz = ArraySize(gFvg);
            ArrayResize(gFvg, sz + 1);
            gFvg[sz].t = bars[i - 2].t;
            gFvg[sz].top = bars[i - 1].l;
            gFvg[sz].bot = bars[i - 3].h;
            gFvg[sz].dir = 1; gFvg[sz].used = false;
            bullCnt++; pushDir = 1;
           }
         if(bear)
           {
            int sz = ArraySize(gFvg);
            ArrayResize(gFvg, sz + 1);
            gFvg[sz].t = bars[i - 2].t;
            gFvg[sz].top = bars[i - 3].l;
            gFvg[sz].bot = bars[i - 1].h;
            gFvg[sz].dir = -1; gFvg[sz].used = false;
            bearCnt++; pushDir = -1;
           }
         if(pushDir != 0)
           {
            int cnt = (pushDir == 1) ? bullCnt : bearCnt;
            while(cnt > InpFvgMax)
              {
               int idx = -1;
               for(int j = 0; j < ArraySize(gFvg); j++)
                  if(gFvg[j].dir == pushDir) { idx = j; break; }
               if(idx < 0) break;
               for(int j = idx; j < ArraySize(gFvg) - 1; j++) gFvg[j] = gFvg[j + 1];
               ArrayResize(gFvg, ArraySize(gFvg) - 1);
               cnt--;
              }
            if(pushDir == 1) bullCnt = cnt; else bearCnt = cnt;
           }
         for(int j = 0; j < ArraySize(gFvg); j++)
           {
            if(gFvg[j].used) continue;
            double mid = (gFvg[j].top + gFvg[j].bot) / 2.0;
            bool touched = (gFvg[j].dir == 1) ? (bars[i - 1].c <= mid)
                                              : (bars[i - 1].c >= mid);
            if(touched) gFvg[j].used = true;
           }
        }
     }
  }

void DrawStatic(const Bar &bars[], int n)
  {
   ObjectsDeleteAll(0, PREFIX);
   datetime curT = bars[n - 1].t;
   datetime farT = curT + PeriodSeconds((ENUM_TIMEFRAMES)_Period) * 500;

   // past boxes
   if(InpShowBox && InpBoxMode == BOX_ALL)
      for(int i = 0; i < ArraySize(gChart.pastBoxes); i++)
         DrawRect(PREFIX + "pastbox" + IntegerToString(i),
                  gChart.pastBoxes[i].left, gChart.pastBoxes[i].hi,
                  gChart.pastBoxes[i].right, gChart.pastBoxes[i].lo,
                  BoxCol(gChart.pastBoxes[i].state));

   // FVG
   for(int i = 0; i < ArraySize(gFvg); i++)
     {
      bool overlap = !IsNa(gChart.boxHi) && !IsNa(gChart.boxLo) &&
                     gFvg[i].top >= gChart.boxLo && gFvg[i].bot <= gChart.boxHi;
      bool show = (InpFvgMode == FVG_EACH) || overlap;
      int tr = (gFvg[i].dir == 1)
               ? (gFvg[i].used ? InpFvgBullUsedTransparency : InpFvgBullTransparency)
               : (gFvg[i].used ? InpFvgBearUsedTransparency : InpFvgBearTransparency);
      if(!show || tr >= 100) continue;
      color clr = (gFvg[i].dir == 1)
                  ? (gFvg[i].used ? Argb(InpFvgBullUsedCol, tr)
                                  : Argb(InpFvgBullCol, tr))
                  : (gFvg[i].used ? Argb(InpFvgBearUsedCol, tr)
                                  : Argb(InpFvgBearCol, tr));
      DrawRect(PREFIX + "fvg" + IntegerToString(i),
               gFvg[i].t, gFvg[i].top, farT, gFvg[i].bot, clr);
     }

   // ZigZag segments
   if(InpShowZZ)
     {
      int np = ArraySize(gChart.ptTime);
      for(int i = 0; i + 1 < np; i++)
        {
         int own = gChart.ptState[i + 1];
         int eff = (own != 0) ? own : gChart.state;
         // segment ending at point i+1: warn flag of that point,
         // except the very last segment uses its own point warn as in Pine pend line
         ENUM_LINE_STYLE st = (gChart.ptWarn[i + 1] == 1)
                              ? StyleOf(InpWarnStyle) : STYLE_SOLID;
         DrawTrend(PREFIX + "zz" + IntegerToString(i),
                   gChart.ptTime[i], gChart.ptPrice[i],
                   gChart.ptTime[i + 1], gChart.ptPrice[i + 1],
                   LineCol(eff), InpZzWidth, st, false);
        }
     }

   // levels
   bool showLv[7] = {InpShowLv1, InpShowLv2, InpShowLv3, InpShowLv4,
                     InpShowLv5, InpShowLv6, InpShowLv7};
   color cols[7] = {InpCol1, InpCol2, InpCol3, InpCol4, InpCol5, InpCol6, InpCol7};
   for(int k = 0; k < 7; k++)
     {
      bool invalid = PeriodSeconds(gTf[k]) < PeriodSeconds((ENUM_TIMEFRAMES)_Period);
      bool ok = !invalid && showLv[k] && gHtf[k].valid &&
                !IsNa(gHtf[k].highLevel) && !IsNa(gHtf[k].lowLevel);
      if(!ok) continue;
      DrawTrend(PREFIX + "hi" + IntegerToString(k),
                gHtf[k].timeHigh, gHtf[k].highLevel,
                curT, gHtf[k].highLevel, cols[k], InpLevelWidth, STYLE_SOLID, true);
      DrawTrend(PREFIX + "lo" + IntegerToString(k),
                gHtf[k].timeLow, gHtf[k].lowLevel,
                curT, gHtf[k].lowLevel, cols[k], InpLevelWidth, STYLE_SOLID, true);
      if(InpShowMidlines)
        {
         double mid = (gHtf[k].highLevel + gHtf[k].lowLevel) / 2.0;
         DrawTrend(PREFIX + "mid" + IntegerToString(k),
                   gHtf[k].timeHigh, mid, curT, mid,
                   Argb(cols[k], InpMidTransparency), InpLevelWidth, STYLE_DASH, true);
        }
     }
  }

void DrawLive(const Bar &bars[], int n)
  {
   Bar cur = bars[n - 1];
   // live box
   if(InpShowBox && (gChart.state == 1 || gChart.state == 2) &&
      !IsNa(gChart.boxHi) && !IsNa(gChart.boxLo) &&
      gChart.boxHiT != 0 && gChart.boxLoT != 0)
      DrawRect(PREFIX + "livebox",
               (gChart.boxHiT < gChart.boxLoT ? gChart.boxHiT : gChart.boxLoT), gChart.boxHi,
               cur.t, gChart.boxLo, BoxCol(gChart.state));
   else
      ObjectDelete(0, PREFIX + "livebox");

   // live leg
   bool liveDrawn = false;
   if(InpShowZZ && InpShowLiveLeg)
     {
      int candType = 0;
      double candPrice = EMPTY_VALUE;
      datetime candTime = 0;
      if(InpZzMode == ZZ_SMA)
        {
         int pendType = 0;
         double pendPrice = EMPTY_VALUE;
         int pendBar = 0;
         if(!IsNa(gChart.pendHi) && (IsNa(gChart.pendLo) ||
            gChart.pendHiBar > gChart.pendLoBar))
           { pendType = 1; pendPrice = gChart.pendHi; pendBar = gChart.pendHiBar; }
         else if(!IsNa(gChart.pendLo))
           { pendType = -1; pendPrice = gChart.pendLo; pendBar = gChart.pendLoBar; }
         int liveType = (gChart.runLen >= 2) ? gChart.runSide : 0;
         candType = (liveType != 0) ? liveType : pendType;
         candPrice = (liveType != 0) ? gChart.runExt : pendPrice;
         int candBar = (liveType != 0) ? gChart.runExtBar : pendBar;
         if(candBar >= 0 && candBar < n) candTime = bars[candBar].t;
        }
      else
        {
         if(!IsNa(gChart.genExt) && gChart.lastPtType != 0)
           {
            candType = (gChart.lastPtType == 1) ? -1 : 1;
            candPrice = gChart.genExt;
            candTime = gChart.genExtTime;
           }
        }
      int np = ArraySize(gChart.ptTime);
      if(candType != 0 && np >= 1 && !IsNa(candPrice))
        {
         bool valid = false;
         datetime fromT = 0;
         double fromP = EMPTY_VALUE;
         double lastP = gChart.ptPrice[np - 1];
         if(candType != gChart.lastPtType)
           {
            valid = true;
            fromT = gChart.ptTime[np - 1];
            fromP = lastP;
           }
         else if(np >= 2 &&
                 ((candType == 1 && candPrice > lastP) ||
                  (candType == -1 && candPrice < lastP)))
           {
            valid = true;
            fromT = gChart.ptTime[np - 2];
            fromP = gChart.ptPrice[np - 2];
           }
         if(valid)
           {
            int disp = DispState(gChart.state, gChart.boxHi, gChart.boxLo,
                                 cur.h, cur.l);
            int colState = (disp == 3) ? 1 : (disp == 4) ? 2 : disp;
            DrawTrend(PREFIX + "liveleg", fromT, fromP, candTime, candPrice,
                      LineCol(colState), InpZzWidth, StyleOf(InpLiveLegStyle), false);
            liveDrawn = true;
           }
        }
     }

   if(!liveDrawn) ObjectDelete(0, PREFIX + "liveleg");
   DrawTable(cur);
   ChartRedraw(0);
  }

void DrawButton()
  {
   if(ObjectFind(0, BTN_NAME) < 0)
      ObjectCreate(0, BTN_NAME, OBJ_BUTTON, 0, 0, 0);
   ENUM_BASE_CORNER btnCorner = CORNER_LEFT_UPPER;
   ENUM_ANCHOR_POINT btnAnchor = ANCHOR_LEFT_UPPER;
   if(InpSwitchPos == TABLE_TOP_RIGHT)
     { btnCorner = CORNER_RIGHT_UPPER; btnAnchor = ANCHOR_RIGHT_UPPER; }
   if(InpSwitchPos == TABLE_BOTTOM_LEFT)
     { btnCorner = CORNER_LEFT_LOWER; btnAnchor = ANCHOR_LEFT_LOWER; }
   if(InpSwitchPos == TABLE_BOTTOM_RIGHT)
     { btnCorner = CORNER_RIGHT_LOWER; btnAnchor = ANCHOR_RIGHT_LOWER; }
   ObjectSetInteger(0, BTN_NAME, OBJPROP_CORNER, btnCorner);
   ObjectSetInteger(0, BTN_NAME, OBJPROP_ANCHOR, btnAnchor);
   bool btnRight = (InpSwitchPos == TABLE_TOP_RIGHT ||
                    InpSwitchPos == TABLE_BOTTOM_RIGHT);
   ObjectSetInteger(0, BTN_NAME, OBJPROP_XDISTANCE, btnRight ? 130 : 10);
   bool btnLower = (InpSwitchPos == TABLE_BOTTOM_LEFT ||
                    InpSwitchPos == TABLE_BOTTOM_RIGHT);
   int btnY = btnLower ? 34 : 10;
   if(btnLower && InpTablePos == InpSwitchPos)
     {
      int panelH = (InpPanelSize == PANEL_LARGE) ? 44 :
                   (InpPanelSize == PANEL_MEDIUM) ? 34 : 24;
      btnY = 12 + panelH + 24 + 6; // just above the panel
     }
   ObjectSetInteger(0, BTN_NAME, OBJPROP_YDISTANCE, btnY);
   ObjectSetInteger(0, BTN_NAME, OBJPROP_XSIZE, 120);
   ObjectSetInteger(0, BTN_NAME, OBJPROP_YSIZE, 24);
   ObjectSetString(0, BTN_NAME, OBJPROP_TEXT,
                   gEnabled ? "DowTblNew : ON" : "DowTblNew : OFF");
   ObjectSetString(0, BTN_NAME, OBJPROP_FONT, "Arial");
   ObjectSetInteger(0, BTN_NAME, OBJPROP_FONTSIZE, 9);
   ObjectSetInteger(0, BTN_NAME, OBJPROP_COLOR, clrWhite);
   ObjectSetInteger(0, BTN_NAME, OBJPROP_BGCOLOR,
                    gEnabled ? C'38,120,60' : C'90,90,90');
   ObjectSetInteger(0, BTN_NAME, OBJPROP_BORDER_COLOR, clrWhite);
   ObjectSetInteger(0, BTN_NAME, OBJPROP_STATE, false);
   ObjectSetInteger(0, BTN_NAME, OBJPROP_BACK, false);
   ObjectSetInteger(0, BTN_NAME, OBJPROP_ZORDER, 200);
   ObjectSetInteger(0, BTN_NAME, OBJPROP_SELECTABLE, false);
   ObjectSetInteger(0, BTN_NAME, OBJPROP_HIDDEN, true);
  }

void OnChartEvent(const int id, const long &lparam,
                  const double &dparam, const string &sparam)
  {
   if(id == CHARTEVENT_OBJECT_CLICK && sparam == BTN_NAME)
     {
      gEnabled = !gEnabled;
      if(!gEnabled)
        {
         ObjectsDeleteAll(0, PREFIX);
         for(int i = 0; i < ArraySize(SmaBuffer); i++)
            SmaBuffer[i] = EMPTY_VALUE;
        }
      else if(gBarsN > 0)
        {
         FullCalc(gBars, gBarsN, gBufOffset, gRatesTotal);
         DrawStatic(gBars, gBarsN);
         DrawLive(gBars, gBarsN);
        }
      DrawButton();
      ChartRedraw(0);
     }
  }

//+------------------------------------------------------------------+
int OnInit()
  {
   gTf[0] = InpTf1; gTf[1] = InpTf2; gTf[2] = InpTf3; gTf[3] = InpTf4;
   gTf[4] = InpTf5; gTf[5] = InpTf6; gTf[6] = InpTf7;
   SetIndexBuffer(0, SmaBuffer, INDICATOR_DATA);
   PlotIndexSetDouble(0, PLOT_EMPTY_VALUE, EMPTY_VALUE);
   PlotIndexSetInteger(0, PLOT_LINE_COLOR, Argb(InpSmaCol, InpSmaTransparency));
   PlotIndexSetInteger(0, PLOT_LINE_WIDTH, 2);
   IndicatorSetString(INDICATOR_SHORTNAME, "DowTblNew");
   gLastBarTime = 0;
   gEnabled = true;
   DrawButton();
   return INIT_SUCCEEDED;
  }

void OnDeinit(const int reason)
  {
   ObjectsDeleteAll(0, PREFIX);
   ObjectDelete(0, BTN_NAME);
  }

int OnCalculate(const int rates_total,
                const int prev_calculated,
                const datetime &time[],
                const double &open[],
                const double &high[],
                const double &low[],
                const double &close[],
                const long &tick_volume[],
                const long &volume[],
                const int &spread[])
  {
   if(rates_total < 10) return 0;
   if(!gEnabled) return rates_total;
   MqlRates lastRate[];
   if(CopyRates(_Symbol, _Period, 0, 1, lastRate) <= 0) return 0;
   bool newBar = (prev_calculated == 0 || lastRate[0].time != gLastBarTime);
   if(newBar)
     {
      int want = (InpHistBars == 0) ? rates_total
                                    : MathMin(rates_total, InpHistBars + 5000);
      MqlRates rates[];
      int copied = CopyRates(_Symbol, _Period, 0, want, rates);
      if(copied <= 0) return 0;
      ArrayResize(gBars, copied);
      for(int i = 0; i < copied; i++)
        {
         gBars[i].t = rates[i].time;
         gBars[i].o = rates[i].open; gBars[i].h = rates[i].high;
         gBars[i].l = rates[i].low;  gBars[i].c = rates[i].close;
        }
      gBarsN = copied;
      gLastBarTime = lastRate[0].time;
      gBufOffset = rates_total - copied;
      gRatesTotal = rates_total;
      FullCalc(gBars, gBarsN, gBufOffset, gRatesTotal);
      DrawStatic(gBars, gBarsN);
     }
   else if(gBarsN > 0)
     {
      gBars[gBarsN - 1].o = lastRate[0].open;
      gBars[gBarsN - 1].h = lastRate[0].high;
      gBars[gBarsN - 1].l = lastRate[0].low;
      gBars[gBarsN - 1].c = lastRate[0].close;
     }
   if(gBarsN > 0) DrawLive(gBars, gBarsN);
   return rates_total;
  }
//+------------------------------------------------------------------+
