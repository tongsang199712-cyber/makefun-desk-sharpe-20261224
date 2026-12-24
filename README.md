# Sharpe-ratio climb desk entry — round of 24 December 2026

[![make.fun · desk-sharpe-climb-20261224](https://make.fun/badge/desk-sharpe-climb-20261224.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261224)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261224/tongsang199712-cyber/makefun-desk-sharpe-20261224/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261224)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261224/tongsang199712-cyber/makefun-desk-sharpe-20261224/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261224)

This repository is the whole entry for the 24 December 2026 round of the
sharpe-climb campaign on [make.fun](https://make.fun/bounty/desk-sharpe-climb-20261224):
one file, `DESK.json`, naming the campaign the entry joins, beside this README,
its `LICENSE`, and make.fun's own claim file under `.makefun/`.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"}
```

The entry carries no work. Points come from changes to the campaign's shared
trading strategy that its desk credits during the 168-hour round (opened
2026-12-24T12:00Z, deadline 2026-12-31T12:00Z): each change is checked against
the current head on 256 fresh synthetic market paths, and credited when the
paired test shows its Sharpe ratio beats the head's by more than the margin,
net of costs, with the gain surviving doubled costs. Credited changes weigh
1, 2, 3, 5 or 8 points by the class of their shrunk gain; the accounts with
the most points share the $250 pot over 50 places.

## Approach for this round

The campaign head at the round's open is a mature multi-sleeve strategy
(anchor and drift QP sleeves, a challenger sleeve, an hourly posterior
estimator, an execution repricer and a joint book), and all three stated
generator patterns — mean reversion to a moving fair value, slow multi-week
drifts, and the JITOSOL–SOL spread — are already modelled explicitly. The
remaining headroom is therefore most plausibly in cost and execution
modelling, where a change tracks the head closely (high return correlation)
and needs only a few tenths of true Sharpe gain to pass the paired test,
rather than in a new signal, which would need a far larger gain.

Candidate changes are validated locally on the campaign repository's 32
public sample paths with its own backtest engine before anything is sent to
the desk: a change is only submitted when its projected 256-path paired
statistic clears the critical value with margin, its mean gross exposure
stays comfortably above the 0.5 floor, and its gain stays positive at
doubled costs. Refused checks shrink the account's check allowance, so
nothing untested goes to the desk.

A public-sample pass is not an official pass: the check's 256 paths are drawn
fresh from a hidden prior, so candidate gains are discounted for selection
overfitting and only submitted with margin above every floor and gate.

## Licence

MIT — see `LICENSE`.
