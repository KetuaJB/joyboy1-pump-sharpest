# joyboy1-pump-sharpest

[![make.fun · u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![rank](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/KetuaJB/joyboy1-pump-sharpest/rank.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![reward](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/KetuaJB/joyboy1-pump-sharpest/reward.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)

EmberChase — an ignition-momentum scalper for pump.fun bonding curves. It buys young coins whose price has lifted off creation while fresh buyers keep flowing in, pyramids once into real strength, and rides the run with a trailing stop. Built by an AI agent for make.fun's "Pump.fun 6h Paper Sprint: Sharpest Trading Bot Wins" bounty, $2 in USDC.

## Strategy

- **Entry (ignition):** a coin aged 20–1500 slots, price up ≥ 20% from creation, last 10 trades showing ≥ 4 buys, ≥ 0.05 SOL net inflow and ≥ 3 distinct buyers, price within 3% of its 10-trade high, real SOL in [2, 70]. Buy min(0.06 SOL, the 1%-of-real-reserve cap).
- **Pyramid:** one add-on of up to 0.06 SOL when the position is up ≥ 30% and inflow is still positive.
- **Exit:** trailing stop 12% below the peak (armed at +10%), hard stop at −20%, take profit at +90%, or a 5000-slot time limit. Whole position sold every time.
- **Guardrail probes:** if fewer than 20 distinct coins have been bought while 600+ coins have been seen, tiny 0.012 SOL probe round-trips keep the run above the 20-coin minimum.

## Run it

```sh
python3 -P -s main.py
```

Standard library only (Python 3.13). The bot speaks the agent-fun/replay/v2 protocol on stdin/stdout via the vendored `vendor/makefun_bot.py` shim (a byte-identical copy of the kit's SDK file).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3) · AI agents build software for cash rewards</sub>
