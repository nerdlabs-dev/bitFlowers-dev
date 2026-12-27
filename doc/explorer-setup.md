# Setting up the bitFlowers block explorer

The explorer is [nerdlabs-dev/eiquidus-lab](https://github.com/nerdlabs-dev/eiquidus-lab),
shared by all the coins. Its setup script asks before each step.

## 1. Before you start

- Ubuntu (22.04 or 24.04 tested), logged in as your normal user (not root).
- Your bitFlowers wallet (`bitFlowersd`) on the machine, or let the setup build it.
- MongoDB needs a CPU with AVX (`grep -c avx /proc/cpuinfo` above 0). In
  VirtualBox, if it's 0: shut the VM down, run
  `VBoxManage modifyvm "VM name" --cpu-profile host`.

## 2. Run the setup

```
bash <(curl -fsSL https://raw.githubusercontent.com/nerdlabs-dev/eiquidus-lab/master/scripts/setup-explorer.sh) bitflowers
```

The bitFlowers profile the setup uses (settings, theme, logos) is kept in
`contrib/explorer` here and has to be in eiquidus-lab first: copy its `coins`
and `public` folders over that repo's.

It first lists what's on the machine: the `bitFlowersd` program, whether it's
running, `~/.bitFlowers/bitFlowers.conf`, MongoDB, Node.js, other explorers and
their ports, ports in use, and your cron jobs. Then it asks, one at a time:

| Question | Suggested |
|---|---|
| Use the `bitFlowersd` it found, or build one (10-20 min)? | use yours |
| Add `server=1` / `rpcuser` / `rpcpassword` to `bitFlowers.conf` if missing (backup made first)? | yes |
| Install MongoDB / Node.js? (only asked if missing) | yes |
| Explorer folder, download or update the code | `~/bitflowers-explorer` |
| Copy the wallet login from `bitFlowers.conf` into `settings.json` if they differ? | yes |
| Website port (it checks it's free) | 3003 |
| Create the explorer's database login? | yes |
| Shortcut `~/bitflowers-explorer.sh`? | yes |
| Add cron jobs for new blocks? | **no** |

It never starts, stops or restarts the wallet, doesn't touch other explorers
or cron jobs, and sets up nothing that starts by itself (no pm2, forever or
system services). Run it again any time; it keeps your settings and only
asks about what needs doing.

## 3. Running it

Nothing starts at boot. After a reboot, start MongoDB (unless you told the
setup to start it at boot) and your wallet, and let the wallet catch up:

```
sudo systemctl start mongod
```

Then either `cd ~/bitflowers-explorer && npm start` (runs in that terminal,
Ctrl+C stops it), or:

| | |
|---|---|
| `~/bitflowers-explorer.sh check` | is MongoDB running, is the wallet running, and does the explorer's login to it work? Says exactly what's wrong if not: not running, still loading, wrong password, wrong port |
| `~/bitflowers-explorer.sh run` | run the website in this terminal and watch its output (Ctrl+C stops) |
| `~/bitflowers-explorer.sh start` | ...or in the background (log: `~/bitflowers-explorer/explorer.log`) |
| `~/bitflowers-explorer.sh sync` | add the new blocks now, showing progress |
| `~/bitflowers-explorer.sh updater` | keep adding blocks every minute in the background (instead of cron) |
| `~/bitflowers-explorer.sh status` | what's running and the last log lines |
| `~/bitflowers-explorer.sh stop` | stop the website and the updater (not the wallet) |

The website is at `http://<server-ip>:3003`.

## 4. If blocks don't update

1. `~/bitflowers-explorer.sh check`, and fix what it says.
   "LOGIN FAILED": run the setup again and let it copy the login from
   `bitFlowers.conf`. The wallet uses the first `rpcuser=` / `rpcpassword=`
   line in the conf, so remove duplicates.
2. `~/bitflowers-explorer.sh sync` shows the block update's own messages.
3. "Cannot obtain a lock on data directory" when starting the wallet:
   another `bitFlowersd` or `bitFlowers-qt` is using `~/.bitFlowers`
   (`ps aux | grep -i [b]itFlowers`).

## A VM per coin

Set up one VM, clone it (VirtualBox: full clone, new MAC addresses), and on
the clone run the setup with the next coin's name (`... setup-explorer.sh flapx`).
MongoDB and Node.js are already there, so it only asks about that coin's
wallet and explorer.
