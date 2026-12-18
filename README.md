# xspo-reminder

**Flair maker:** put the xSPO Alliance ring round your pool logo for a profile picture at
https://jadjei.github.io/xspo-reminder/ (runs in your browser, nothing is uploaded).

A small reminder for members of the **xSPO** stake pool rotation. It reads
[Hamster's xSPO Delegation API](https://xspoapi.hamster-stake-pool.de/xspo-openapi-doc.json)
and tells you when your wallet needs to move, so you delegate in time.

It sends a message when:

- your wallet is not on the current target pool (once per epoch and target)
- it still isn't with under 24 hours of the epoch left (last call)
- your balance is below the amount you declared in the sheet
- your own pool becomes the target, or the API reports it unhealthy while it is
- the API hasn't answered for 12 hours (a short outage stays quiet)

Each message is sent once, so running it often doesn't spam you. It only reminds:
delegating is still done by you, from your wallet.

One Python 3.9+ file, standard library only.

## You need

- A bearer token for the API. Ask Hamster in the xSPO Discord. A token has an hourly
  request limit, and every two hours is plenty.
- Somewhere to send messages: a Discord webhook (Channel settings > Integrations >
  Webhooks), an [ntfy](https://ntfy.sh) topic, or neither, in which case it prints to
  stdout for cron mail or the journal.

## Try it

```sh
export XSPO_TICKER=YOURTICKER
export XSPO_TOKEN_FILE=~/.config/xspo-token   # file holding only the token, chmod 600
./xspo-reminder --show       # your row, the current epoch and target pool health
./xspo-reminder --dry-run    # what it would send right now
```

## Configuration

| Variable | Default | Meaning |
|---|---|---|
| `XSPO_TICKER` | (required) | Your pool's ticker, as in the rotation sheet |
| `XSPO_TOKEN` / `XSPO_TOKEN_FILE` | | The API token, or a file holding it. Under systemd, a credential named `xspo-token` is used instead |
| `XSPO_DISCORD_WEBHOOK` | | Discord webhook URL. Mentions are switched off |
| `XSPO_NTFY_URL` | | ntfy topic URL, e.g. `https://ntfy.sh/a-long-private-topic` |
| `XSPO_LAST_CALL_HOURS` | `24` | When the last-call reminder fires |
| `XSPO_STALE_HOURS` | `12` | How long the API can be down before you hear about it |
| `XSPO_STATE` | `~/.local/state/xspo-reminder/state.json` | What has already been sent |

Keep the token out of shell history and out of the repo. A file with `chmod 600`, or a
systemd encrypted credential, is better than an environment variable.

## Run it on a schedule

**cron** (every two hours, 08:05 to 22:05):

```cron
5 8-22/2 * * * XSPO_TICKER=YOURTICKER XSPO_TOKEN_FILE=/home/you/.config/xspo-token XSPO_DISCORD_WEBHOOK=https://discord.com/api/webhooks/... /usr/local/bin/xspo-reminder >> /home/you/.local/state/xspo-reminder.log 2>&1
```

**systemd**, with the token encrypted at rest:

```sh
sudo install -m 755 xspo-reminder /usr/local/bin/
sudo systemd-creds encrypt --name=xspo-token token.txt /etc/credstore.encrypted/xspo-token && shred -u token.txt
sudo cp systemd/xspo-reminder.{service,timer} /etc/systemd/system/
sudo systemctl edit xspo-reminder.service    # set XSPO_TICKER and a webhook or ntfy URL
sudo systemctl enable --now xspo-reminder.timer
journalctl -u xspo-reminder -n 20
```

## Notes

- The API caches for 15 minutes, and the first call after a quiet spell is slow while it
  refreshes from Koios. The script waits up to two minutes.
- A failed request still counts towards your hourly limit, so don't run it every minute.
- Thanks to Hamster for building and running the API.

MIT licence. Written by the FLUID stake pool.
