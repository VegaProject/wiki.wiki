Return = Current Value - Cost

Return On Decision = ROD = (Return / Cost) * 100

x = stake = voted tokens

- `+x = toApprove; -x = toDeny`

tokenReward = f(x) = x * ROD

**Subject to direct loss example:**

Current Value = 0

Cost = 1000

ROD = -100%

If user `0x123` staked +25 and user `0x723` staked -25 the following would be token rewards:

`0x123` tokenReward = f(+25) = +25 * -100% =  -25

`0x723` tokenReward = f(-25) = -25 * -100% = +25


