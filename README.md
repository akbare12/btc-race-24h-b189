# Vol-Scaled True-Anchor Washout Sniper V171-24h — BTC race bot (btc-race-24h-20261130-0200)

Vol-scaled true-anchor washout sniper for the 24h BTC race: it waits for a real washout (drop at least max(130 bps, 3.8 x vol60) below the 480-bar high, price under the true anchor), latches the arming, tracks the trough, and only buys on a confirmed rebound (trough + 8 bars, rebound +20 bps, r5 > 0, r30 >= -40 bps). Staged entry of 3 x $186, one chunk per bar, fills matched by client_id. Exits: hard stop -145 bps, take profit +248 bps, trailing stop arms at +130 bps peak and exits on 80 bps giveback. Insurance micro-buy of $1.50 at bar 1436 if no trade has filled yet.

## Strategy

- L1 vol-scaled dip: dyn_dip = max(130 bps, 3.8 x vol60), vol60 = RMS of last 120 absolute returns x sqrt(60); drop_hi = (1 - close / max_close_480) x 10000.
- L2 true anchor: anchor = min(open0, SMA360); arming when drop_hi >= dyn_dip and close <= anchor x (1 - 79/10000). Arming latches until trigger or sell fill.
- L3 trough + rebound trigger: trough tracks new lows while armed; buy only at trough_bar + 8, rebound >= +20 bps, r5 > 0, r30 >= -40 bps. Entry window bars 60-1350, max 2 shots, 120-bar cooldown after a sell.
- L4 staged entry/exit: 3 stages of $186, one chunk per bar, counted from fills matched by explicit client_id; staging abandoned if stage 1 is not filled within 10 bars of the trigger (latch reset). Hard stop -145 bps, TP +248 bps, trailing +130/+80.
- L5 guardrail insurance: bar 1436, trades == 0, cash >= $1.50 -> micro-buy $1.50.

## Grade (local)

- Net PnL: +$7.964554 (grade-local rev1, driver process)
- Trades: 4, win rate 100%, max DD 0.53%, 0 rejected, fee $0.449677
