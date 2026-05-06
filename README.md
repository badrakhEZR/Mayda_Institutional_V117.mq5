# Mayda_Institutional_V117.mq5
Trading bot on MQL5
//+------------------------------------------------------------------+
//|              Mayda_Institutional_V117.mq5                        |
//|              Research EA for Prop-Firm Style Risk Control         |
//|              Author: Badrakh Ireedui                              |
//|                                                                  |
//|  Disclaimer:                                                     |
//|  This EA is for research, backtesting, and portfolio purposes.    |
//|  It is not financial advice and does not guarantee profit.        |
//|  Always forward-test on demo before using on funded accounts.     |
//+------------------------------------------------------------------+
#property copyright "Copyright 2026, Badrakh Ireedui"
#property version   "117.0"
#property strict

#include <Trade\Trade.mqh>
#include <Trade\PositionInfo.mqh>
#include <Trade\HistoryOrderInfo.mqh>

//===================================================================
// INPUTS — RISK MANAGEMENT
//===================================================================
input double InpRiskPerTrade      = 0.75;   // Risk per trade %
input double InpDailyTarget       = 0.50;   // Stop trading after daily profit target %
input double InpMaxDailyLoss      = 4.0;    // Hard daily loss lock %
input int    InpMaxConsecLoss     = 2;      // Stop after consecutive losses
input int    InpMaxSpreadPoints   = 30;     // Max spread in points

//===================================================================
// INPUTS — TIME FILTERS
//===================================================================
input int    LondonOpen_Server    = 9;      // Broker server London open hour
input int    NewYorkOpen_Server   = 14;     // Broker server New York open hour
input bool   InpAvoidDecemberJan  = true;   // Avoid December and January

//===================================================================
// INPUTS — STRATEGY FILTERS
//===================================================================
input int    InpHTF_EMA_Period    = 200;
input int    InpATR_Period        = 14;
input double InpATR_SL_Multiplier = 1.5;
input double InpRR                = 3.0;
input int    InpMinSL_Points      = 100;
input int    InpBreakEvenPoints   = 10;
input double InpBreakEvenAtR      = 1.5;

//===================================================================
// GLOBALS
//===================================================================
CTrade        trade;
CPositionInfo posInfo;

int      magic_number        = 117117117;
datetime last_trade_time     = 0;
double   daily_start_balance = 0.0;
int      last_day            = -1;

// Indicator handles
int h_ema_h1   = INVALID_HANDLE;
int h_atr_d1   = INVALID_HANDLE;
int h_atr_m15  = INVALID_HANDLE;

//===================================================================
// ENUMS
//===================================================================
enum ENUM_REGIME
{
   TRENDING = 0,
   CHOPPY   = 1,
   NEWS_HUNT = 2
};

enum ENUM_SWEEP_TYPE
{
   NONE = 0,
   TYPE1_SNIPER = 1,
   TYPE2_INDUCEMENT = 2,
   TYPE3_MEGA = 3
};

//+------------------------------------------------------------------+
//| Expert initialization                                            |
//+------------------------------------------------------------------+
int OnInit()
{
   trade.SetExpertMagicNumber(magic_number);
   daily_start_balance = AccountInfoDouble(ACCOUNT_BALANCE);

   h_ema_h1 = iMA(_Symbol, PERIOD_H1, InpHTF_EMA_Period, 0, MODE_EMA, PRICE_CLOSE);
   h_atr_d1 = iATR(_Symbol, PERIOD_D1, InpATR_Period);
   h_atr_m15 = iATR(_Symbol, PERIOD_M15, InpATR_Period);

   if(h_ema_h1 == INVALID_HANDLE || h_atr_d1 == INVALID_HANDLE || h_atr_m15 == INVALID_HANDLE)
   {
      Print("[ERROR] Failed to create indicator handles.");
      return INIT_FAILED;
   }

   Print("[Mayda V117] Initialized. Symbol=", _Symbol, " Magic=", magic_number);
   return INIT_SUCCEEDED;
}

//+------------------------------------------------------------------+
//| Expert deinitialization                                          |
//+------------------------------------------------------------------+
void OnDeinit(const int reason)
{
   if(h_ema_h1 != INVALID_HANDLE)  IndicatorRelease(h_ema_h1);
   if(h_atr_d1 != INVALID_HANDLE)  IndicatorRelease(h_atr_d1);
   if(h_atr_m15 != INVALID_HANDLE) IndicatorRelease(h_atr_m15);

   Print("[Mayda V117] Deinitialized. Reason=", reason);
}

//+------------------------------------------------------------------+
//| Expert tick                                                      |
//+------------------------------------------------------------------+
void OnTick()
{
   ManageExitsAndTrailing();

   if(IsHardLocked()) return;

   if(SymbolInfoInteger(_Symbol, SYMBOL_SPREAD) > InpMaxSpreadPoints) return;

   if(IsFridayClose())
   {
      CloseAllPositions();
      return;
   }

   if(!IsInTradingWindow()) return;

   int news_impact = CheckNewsAndSentiment();
   if(news_impact == 3) return;

   bool isBuyTrend = false;
   if(!IsWithHTFTrend(isBuyTrend)) return;

   if(IsADRExhausted()) return;

   ENUM_REGIME current_regime = GetMarketRegime();
   ENUM_SWEEP_TYPE sweep_type = DetectSweepType(current_regime, isBuyTrend);

   if(sweep_type != NONE)
   {
      if(ConfirmMSS_2Candle(current_regime, isBuyTrend))
      {
         ExecuteTradeBasedOnSweep(sweep_type, isBuyTrend);
      }
   }
}

//+------------------------------------------------------------------+
//| Indicator helper                                                 |
//+------------------------------------------------------------------+
bool GetIndicatorValue(const int handle, const int shift, double &value)
{
   if(handle == INVALID_HANDLE) return false;

   double buffer[];
   ArraySetAsSeries(buffer, true);

   int copied = CopyBuffer(handle, 0, shift, 1, buffer);
   if(copied <= 0)
   {
      Print("[WARN] CopyBuffer failed. handle=", handle, " err=", GetLastError());
      return false;
   }

   value = buffer[0];

   if(value == EMPTY_VALUE || value <= 0.0)
      return false;

   return true;
}

//+------------------------------------------------------------------+
//| HTF trend filter — H1 EMA                                        |
//+------------------------------------------------------------------+
bool IsWithHTFTrend(bool &isBuy)
{
   double ema = 0.0;
   if(!GetIndicatorValue(h_ema_h1, 1, ema)) return false;

   double price = SymbolInfoDouble(_Symbol, SYMBOL_BID);

   if(price > ema)
   {
      isBuy = true;
      return true;
   }

   if(price < ema)
   {
      isBuy = false;
      return true;
   }

   return false;
}

//+------------------------------------------------------------------+
//| Previous Day High/Low sweep detection                            |
//+------------------------------------------------------------------+
ENUM_SWEEP_TYPE DetectSweepType(ENUM_REGIME regime, bool isBuyTrend)
{
   double pdh = iHigh(_Symbol, PERIOD_D1, 1);
   double pdl = iLow(_Symbol, PERIOD_D1, 1);

   if(pdh <= 0.0 || pdl <= 0.0) return NONE;

   MqlRates r[];
   ArraySetAsSeries(r, true);

   if(CopyRates(_Symbol, PERIOD_M15, 0, 3, r) < 3) return NONE;

   // BUY: sweep previous day low, then close back above it
   if(isBuyTrend)
   {
      if(r[1].low < pdl && r[1].close > pdl)
      {
         if(regime == TRENDING) return TYPE1_SNIPER;
         if(regime == CHOPPY)   return TYPE2_INDUCEMENT;
      }
   }
   // SELL: sweep previous day high, then close back below it
   else
   {
      if(r[1].high > pdh && r[1].close < pdh)
      {
         if(regime == TRENDING) return TYPE1_SNIPER;
         if(regime == CHOPPY)   return TYPE2_INDUCEMENT;
      }
   }

   return NONE;
}

//+------------------------------------------------------------------+
//| MSS confirmation                                                 |
//+------------------------------------------------------------------+
bool ConfirmMSS_2Candle(ENUM_REGIME regime, bool isBuyTrend)
{
   MqlRates r[];
   ArraySetAsSeries(r, true);

   if(CopyRates(_Symbol, PERIOD_M15, 0, 4, r) < 4) return false;

   double current_bid = SymbolInfoDouble(_Symbol, SYMBOL_BID);

   if(regime == CHOPPY)
   {
      if(isBuyTrend)
      {
         if(current_bid > r[1].high) return true;
      }
      else
      {
         if(current_bid < r[1].low) return true;
      }

      return false;
   }

   return true;
}

//+------------------------------------------------------------------+
//| Hard lock / daily risk                                           |
//+------------------------------------------------------------------+
bool IsHardLocked()
{
   MqlDateTime dt;
   TimeToStruct(TimeCurrent(), dt);

   if(dt.day != last_day)
   {
      daily_start_balance = AccountInfoDouble(ACCOUNT_BALANCE);
      last_day = dt.day;
      Print("[Mayda V117] New trading day. Daily balance reset=", daily_start_balance);
   }

   if(daily_start_balance <= 0.0) return true;

   double current_equity = AccountInfoDouble(ACCOUNT_EQUITY);
   double daily_pnl_percent = ((current_equity - daily_start_balance) / daily_start_balance) * 100.0;

   if(daily_pnl_percent >= InpDailyTarget)
   {
      Print("[LOCK] Daily target reached: ", DoubleToString(daily_pnl_percent, 2), "%");
      return true;
   }

   if(daily_pnl_percent <= -InpMaxDailyLoss)
   {
      Print("[LOCK] Max daily loss hit: ", DoubleToString(daily_pnl_percent, 2), "%");
      CloseAllPositions();
      return true;
   }

   if(GetConsecutiveLosses() >= InpMaxConsecLoss)
   {
      Print("[LOCK] Consecutive loss limit hit.");
      return true;
   }

   return false;
}

//+------------------------------------------------------------------+
//| Trading window                                                   |
//+------------------------------------------------------------------+
bool IsInTradingWindow()
{
   MqlDateTime dt;
   TimeToStruct(TimeCurrent(), dt);

   int month = dt.mon;
   int hour  = dt.hour;

   if(InpAvoidDecemberJan && (month == 1 || month == 12))
      return false;

   // Summer/choppy mode: narrower windows
   if(month >= 4 && month <= 8)
   {
      bool is_london_choppy = (hour >= LondonOpen_Server && hour < LondonOpen_Server + 2);
      bool is_ny_choppy     = (hour >= NewYorkOpen_Server && hour < NewYorkOpen_Server + 2);
      return (is_london_choppy || is_ny_choppy);
   }

   bool is_london_trend = (hour >= LondonOpen_Server && hour < LondonOpen_Server + 4);
   bool is_ny_trend     = (hour >= NewYorkOpen_Server && hour < NewYorkOpen_Server + 3);

   return (is_london_trend || is_ny_trend);
}

//+------------------------------------------------------------------+
//| ADR exhaustion filter                                            |
//+------------------------------------------------------------------+
bool IsADRExhausted()
{
   MqlDateTime dt;
   TimeToStruct(TimeCurrent(), dt);

   int month = dt.mon;

   double adr_limit = ((month >= 2 && month <= 5) || (month >= 9 && month <= 11)) ? 1.2 : 0.9;

   double adr = 0.0;
   if(!GetIndicatorValue(h_atr_d1, 1, adr)) return true;

   double today_high = iHigh(_Symbol, PERIOD_D1, 0);
   double today_low  = iLow(_Symbol, PERIOD_D1, 0);

   if(today_high <= 0.0 || today_low <= 0.0) return true;

   double today_range = today_high - today_low;

   if(today_range >= adr * adr_limit)
   {
      Print("[FILTER] ADR exhausted. TodayRange=", today_range, " ADR=", adr);
      return true;
   }

   return false;
}

//+------------------------------------------------------------------+
//| Execute trade                                                    |
//+------------------------------------------------------------------+
void ExecuteTradeBasedOnSweep(ENUM_SWEEP_TYPE type, bool isBuyTrend)
{
   if(HasOpenPositionForMagic()) return;

   double atr_m15 = 0.0;
   if(!GetIndicatorValue(h_atr_m15, 1, atr_m15)) return;

   ENUM_ORDER_TYPE order_type = isBuyTrend ? ORDER_TYPE_BUY : ORDER_TYPE_SELL;

   double dynamic_sl = MathMax(atr_m15 * InpATR_SL_Multiplier, InpMinSL_Points * _Point);

   double ask = SymbolInfoDouble(_Symbol, SYMBOL_ASK);
   double bid = SymbolInfoDouble(_Symbol, SYMBOL_BID);

   double price = (order_type == ORDER_TYPE_BUY) ? ask : bid;
   double sl    = (order_type == ORDER_TYPE_BUY) ? price - dynamic_sl : price + dynamic_sl;
   double tp    = (order_type == ORDER_TYPE_BUY) ? price + (dynamic_sl * InpRR) : price - (dynamic_sl * InpRR);

   double lot = CalculateLotByRisk(dynamic_sl);

   if(lot <= 0.0)
   {
      Print("[SKIP] Invalid lot calculated.");
      return;
   }

   sl = NormalizeDouble(sl, _Digits);
   tp = NormalizeDouble(tp, _Digits);
   price = NormalizeDouble(price, _Digits);

   Print("[Mayda Strike] Sweep confirmed. Type=", EnumToString(type),
         " Direction=", (isBuyTrend ? "BUY" : "SELL"),
         " Lot=", DoubleToString(lot, 2),
         " SL=", DoubleToString(sl, _Digits),
         " TP=", DoubleToString(tp, _Digits));

   bool sent = false;

   if(order_type == ORDER_TYPE_BUY)
      sent = trade.Buy(lot, _Symbol, 0.0, sl, tp, "Mayda_V117_Buy");
   else
      sent = trade.Sell(lot, _Symbol, 0.0, sl, tp, "Mayda_V117_Sell");

   if(!sent)
   {
      Print("[ERROR] Trade send failed. Retcode=", trade.ResultRetcode(),
            " Desc=", trade.ResultRetcodeDescription());
   }
   else
   {
      last_trade_time = TimeCurrent();
   }
}

//+------------------------------------------------------------------+
//| Lot calculation                                                  |
//+------------------------------------------------------------------+
double CalculateLotByRisk(double sl_distance_price)
{
   double balance = AccountInfoDouble(ACCOUNT_BALANCE);
   double risk_money = balance * (InpRiskPerTrade / 100.0);

   double tick_size  = SymbolInfoDouble(_Symbol, SYMBOL_TRADE_TICK_SIZE);
   double tick_value = SymbolInfoDouble(_Symbol, SYMBOL_TRADE_TICK_VALUE);

   double min_lot = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_MIN);
   double max_lot = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_MAX);
   double step    = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_STEP);

   if(tick_size <= 0.0 || tick_value <= 0.0 || step <= 0.0)
      return 0.0;

   double loss_per_lot = (sl_distance_price / tick_size) * tick_value;

   if(loss_per_lot <= 0.0)
      return 0.0;

   double raw_lot = risk_money / loss_per_lot;

   double lot = MathFloor(raw_lot / step) * step;
   lot = MathMax(min_lot, MathMin(max_lot, lot));

   return NormalizeDouble(lot, 2);
}

//+------------------------------------------------------------------+
//| Regime                                                           |
//+------------------------------------------------------------------+
ENUM_REGIME GetMarketRegime()
{
   MqlDateTime dt;
   TimeToStruct(TimeCurrent(), dt);

   if(dt.mon >= 4 && dt.mon <= 8)
      return CHOPPY;

   return TRENDING;
}

//+------------------------------------------------------------------+
//| News placeholder                                                 |
//+------------------------------------------------------------------+
int CheckNewsAndSentiment()
{
   // Placeholder:
   // 0 = normal
   // 1 = low impact
   // 2 = medium impact
   // 3 = high impact, skip trading
   return 0;
}

//+------------------------------------------------------------------+
//| Consecutive losses                                               |
//+------------------------------------------------------------------+
int GetConsecutiveLosses()
{
   int losses = 0;

   datetime day_start = iTime(_Symbol, PERIOD_D1, 0);
   if(!HistorySelect(day_start, TimeCurrent()))
      return 0;

   for(int i = HistoryDealsTotal() - 1; i >= 0; i--)
   {
      ulong ticket = HistoryDealGetTicket(i);
      if(ticket == 0) continue;

      string sym = HistoryDealGetString(ticket, DEAL_SYMBOL);
      long magic = HistoryDealGetInteger(ticket, DEAL_MAGIC);
      long entry = HistoryDealGetInteger(ticket, DEAL_ENTRY);

      if(sym != _Symbol || magic != magic_number) continue;
      if(entry != DEAL_ENTRY_OUT) continue;

      double profit = HistoryDealGetDouble(ticket, DEAL_PROFIT)
                    + HistoryDealGetDouble(ticket, DEAL_SWAP)
                    + HistoryDealGetDouble(ticket, DEAL_COMMISSION);

      if(profit < 0.0)
         losses++;
      else if(profit > 0.0)
         break;
   }

   return losses;
}

//+------------------------------------------------------------------+
//| Friday close                                                     |
//+------------------------------------------------------------------+
bool IsFridayClose()
{
   MqlDateTime dt;
   TimeToStruct(TimeCurrent(), dt);

   if(dt.day_of_week == 5 && dt.hour >= LondonOpen_Server + 8)
      return true;

   return false;
}

//+------------------------------------------------------------------+
//| Has open position                                                |
//+------------------------------------------------------------------+
bool HasOpenPositionForMagic()
{
   for(int i = PositionsTotal() - 1; i >= 0; i--)
   {
      if(posInfo.SelectByIndex(i))
      {
         if(posInfo.Symbol() == _Symbol && posInfo.Magic() == magic_number)
            return true;
      }
   }

   return false;
}

//+------------------------------------------------------------------+
//| Close all positions for this EA                                  |
//+------------------------------------------------------------------+
void CloseAllPositions()
{
   for(int i = PositionsTotal() - 1; i >= 0; i--)
   {
      if(posInfo.SelectByIndex(i))
      {
         if(posInfo.Symbol() == _Symbol && posInfo.Magic() == magic_number)
         {
            trade.PositionClose(posInfo.Ticket());
         }
      }
   }
}

//+------------------------------------------------------------------+
//| Break-even management                                            |
//+------------------------------------------------------------------+
void ManageExitsAndTrailing()
{
   for(int i = PositionsTotal() - 1; i >= 0; i--)
   {
      if(!posInfo.SelectByIndex(i)) continue;
      if(posInfo.Symbol() != _Symbol || posInfo.Magic() != magic_number) continue;

      double open = posInfo.PriceOpen();
      double cur  = posInfo.PriceCurrent();
      double sl   = posInfo.StopLoss();
      double tp   = posInfo.TakeProfit();

      if(sl <= 0.0) continue;

      double sl_dist = MathAbs(open - sl);
      if(sl_dist <= 0.0) continue;

      double current_r = MathAbs(cur - open) / sl_dist;

      if(current_r >= InpBreakEvenAtR)
      {
         double be = 0.0;

         if(posInfo.PositionType() == POSITION_TYPE_BUY)
            be = open + (InpBreakEvenPoints * _Point);
         else
            be = open - (InpBreakEvenPoints * _Point);

         be = NormalizeDouble(be, _Digits);

         bool should_modify = false;

         if(posInfo.PositionType() == POSITION_TYPE_BUY && sl < be)
            should_modify = true;

         if(posInfo.PositionType() == POSITION_TYPE_SELL && sl > be)
            should_modify = true;

         if(should_modify)
         {
            bool ok = trade.PositionModify(posInfo.Ticket(), be, tp);
            if(ok)
               Print("[BE] Position moved to break-even. Ticket=", posInfo.Ticket());
            else
               Print("[BE ERROR] Modify failed. Retcode=", trade.ResultRetcode(),
                     " Desc=", trade.ResultRetcodeDescription());
         }
      }
   }
}
//+------------------------------------------------------------------+
