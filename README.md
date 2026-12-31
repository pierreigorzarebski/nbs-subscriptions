# NBS Subscriptions

Track renewal dates, reminders and yearly costs. Part of the [No Bullshit Suite](https://github.com/pierreigorzarebski/no-bullshit-suite).

[Windows download](https://github.com/pierreigorzarebski/nbs-subscriptions/releases/latest/download/nbs-subscriptions.exe) · [Python source archive](https://github.com/pierreigorzarebski/nbs-subscriptions/releases/latest/download/nbs-subscriptions.pyz) · [Hashes and releases](https://github.com/pierreigorzarebski/nbs-subscriptions/releases)

![NBS Subscriptions on Windows](preview.png)

## Run from source

Use Python 3.11+ with Tk. No pip dependencies, account or network connection required.

```powershell
python main.py
```

Or run the downloadable archive with `python nbs-subscriptions.pyz`. You can inspect its files with `python -m zipfile -l nbs-subscriptions.pyz`.

## Keep track of renewals

Add a service, the charge per renewal, currency, billing cycle, next renewal and reminder window. Reminders appear on opening the app and refresh when the local date changes. **Reminders only** shows upcoming and overdue items. There is no background notification service.

Select a row and choose **Mark renewed** to advance one billing period. Short months preserve the original day for later renewals. Double-click to edit. Removing a plan affects only the tracker. It cannot cancel a real subscription.

The yearly estimate multiplies each price by 52, 12, 4 or 1 for weekly, monthly, quarterly or yearly billing. Select a currency to see its subtotal. There is no currency conversion. Amounts use decimal arithmetic with up to three fractional places.

## Data

`ledger.py` stores plans in `%LOCALAPPDATA%\NBS\data\Subscriptions\plans.db`. Export a portable JSON backup or import one to merge new service names. Both formats are local and unencrypted. Don't enter passwords, payment credentials or account numbers.

## Hacking on a fork

`main.py` handles interaction. The local copy of `desktop.py` contains the suite's Tk widgets so you can change the interface without installing a shared package. Run `python -m unittest discover -v` for the tests. The [suite build guide](https://github.com/pierreigorzarebski/no-bullshit-suite/blob/main/BUILD.md) covers packaging.

This is a personal project. Forks are welcome. I don't actively review unsolicited pull requests.

[GPL-3.0-or-later](LICENSE) · No warranty.
