# Sharpe Climb · December 24, 2026

[![make.fun · desk-sharpe-climb-20261224](https://make.fun/badge/desk-sharpe-climb-20261224.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261224/LHS1751/makefun-sharpe-20261224/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224/leaderboard)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261224/LHS1751/makefun-sharpe-20261224/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)

This repository registers LHS1751 for the [December 24 Sharpe Climb round](https://make.fun/bounty/desk-sharpe-climb-20261224) on make.fun. The round scores improvements to a shared JavaScript strategy on simulated market paths.

`DESK.json` identifies the campaign. Strategy changes are submitted separately to the [campaign work desk](https://make.fun/desk/sharpe-climb).

## Check the registration

Run this command from the repository root with Node.js 22.18 or later.

```sh
node -e "const assert = require('node:assert/strict'); assert.deepEqual(require('./DESK.json'), {schema:'makefun/desk-entry/v1', campaign:'sharpe-climb'})"
```

The command only checks the local registration file. It does not sign or submit an entry.
