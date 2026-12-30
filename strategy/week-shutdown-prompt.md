# End of trading week shutdown

At the end of the trading week, Toka goes automatically offline and every task is switched off.

This week: gold's last session ends Thursday 31 Dec 2026 at 22:00 Europe/London. Friday 1 Jan 2027 is a market holiday.

On shutdown:

1. Stop the 10-minute XAUUSD scan.
2. Close every timer and subscription.
3. Mark `/workspace/strategy/last-ltf-scan.json` status as `offline`.
4. Send one line: "Toka offline (HH:MM): trading week closed; all tasks off."
5. Do not scan, alert, or signal until the next trading week is opened.
