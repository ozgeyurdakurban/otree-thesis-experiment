# otree-thesis-experiment

oTree implementation of the laboratory experiment for the doctoral thesis
*Altruism in Networked Public Good Games*. A within-subject networked
public-goods game with three treatments, followed by a battery of prosocial-weight
measures.

## Design

- **Groups of 3**, fixed partner matching across the whole session.
- **3 treatments × 6 rounds = 18 rounds.** Block order randomized per group.
  - **Control** — fully connected group (`d=3`).
  - **Cycle** — ring; with `n=3`, `C_3 = K_3`, so payoff-equivalent to Control (differs only in framing).
  - **Star** — center (`d=3`) and two leaves (`d=2`); the central role rotates so each member is center twice.
- Per-round endowment `e = 15` tokens; pool productivity `beta = 1.5`.
- Payoff: `pi_i = e - c_i + beta * (1/d_i) * sum_{k in N[i]} c_k`.
- Post-game measures: incentivized charity dictator game, Carlo–Randall prosocial
  Likert items, Falk et al. general-altruism items, and a Murphy et al. SVO module,
  plus demographics.
- All rounds paid; payment = participation fee + token earnings + charity amount retained.

## Apps

| Folder | Role |
|--------|------|
| `network_within/`  | **Main app** used for data collection: all three treatments within one session (`__init__.py` holds the full model, pages, and payoff logic). |
| `demo_network_within/` | 3-round demo of the main app (one round per block, fixed order; no surveys or payment pages). |
| `network_control/`, `network_cycle/`, `network_star/` | Stand-alone single-treatment apps for piloting. **Not loaded** since 10 Nov 2026 (removed from `INSTALLED_APPS`); folders kept on disk. |
| `settings.py`      | Session configurations, currency (`TRY`, points), participation fee, admin settings. |

Templates live under each app's `templates/` folder. The session run in the thesis
uses the `network_within` configuration in `settings.py`. Only two session configs remain:
`network_within` and `demo_network_within`.

## Requirements

```
python >= 3.9
otree
```
```
pip install -r requirements.txt
```

## Run locally

```bash
otree devserver
```
Then open `http://localhost:8000` and start a session
(`network_within` for the main experiment, or `DEMO - Network Within (3 tur)`).

## Notes

- `beta = 1.5` is set as the constant `BETA` in each app's `models.py`
  (and in `network_within/__init__.py`). It satisfies the joint design constraint
  `6/5 < beta < 2` (socially productive at, yet privately costly for, the star
  periphery `d=2`).
- Before deploying to a real server, change `SECRET_KEY`, `ADMIN_USERNAME`, and
  `ADMIN_PASSWORD` in `settings.py`.
- Data are anonymous; no identifying information is collected (see the consent page).

## Payment, rounding, rooms and block order (fixes of 29 October 2026)

- `POINTS_DECIMAL_PLACES = 2`: round payoffs are not rounded (they are multiples of 0.25), and the screens show the computed value (18.5; 13.25).
- Only on the last pages (FinalResults, PaymentInfo) the final total payment is rounded **up to a whole lira**. `final_total_tl` is this rounded amount.
- `participant.payoff` does **not** include the participation fee. The Payments page of the oTree admin adds the fee itself (otherwise it would be counted twice).
- `ROOMS`: `itu_lab` and `yeditepe_lab`. The terminal labels are in `_rooms/*.txt` (ITU-01…18, YED-01…18; edit them to match the real terminals).
- The block order is balanced: the 6 permutations are shuffled and given to the groups in turn. In a session with 18 participants (6 groups) each order appears exactly once. If a fixed order is needed, uncomment the `block_order` line in the `network_within` config.
- Tests: `tests.py` (bots) and `check_payoffs.py` under `deney_testleri/`.

## Session server, robustness and rehearsals (10–11 November 2026)

- A session is started with `baslat_sinif.ps1` (`prodserver`, Cloudflare tunnel). The step-by-step instructions are in the technical guide for running a session.
- The script turns off QuickEdit, prevents the computer from sleeping, writes the server output under `loglar/` and backs up the database every 5 minutes into `veri_yedekleri/` with the SQLite backup method.
- `templates/<app>/WaitForAll.html` in `network_within` and `demo_network_within` refreshes the wait page every 10–15 seconds, so that a lost websocket notification does not block a group.
- `deney_testleri/`: `tests.py` (bot test; do not run `otree test` in a folder with a live database, because it empties `db.sqlite3`), `yuk_testi.py` (load test with virtual participants) and `check_payoffs.py`.
- **Creating a session (12 November 2026):** A session is created with `python oturum_olustur.py N` (N is a multiple of 3; for the demo, `--config demo_network_within --oda demo`), **not** with `Create` in the admin panel. Creating a session from the panel can clash with the requests of participants who are connecting and leave a half-created session (2 of 3 attempts failed in a rehearsal). `baslat_sinif.ps1` writes a random REST key to `rest_anahtari.txt` at every start, and `oturum_olustur.py` uses it. Do not share this file.
- Two load rehearsals (27 and 30 virtual participants, through the tunnel) completed all 18 rounds. The second one had no errors.

## PostgreSQL (13 November 2026)

- If the project folder has a file `veritabani_url.txt`, `baslat_sinif.ps1` starts the server with PostgreSQL (`DATABASE_URL`). Without the file it uses SQLite (`db.sqlite3`) as before. The format of the file is in `veritabani_url_ORNEK.txt`. The file is in `.gitignore` and is not pushed to GitHub.
- At the start the script tests the connection with `pg_kontrol.py`. If the database is empty it creates the tables. If it has data, it takes a backup with `pg_dump` (`veri_yedekleri/pg_baslangic_*.dump`) and writes a new backup (`pg_canli_*.dump`) every 15 minutes while the server runs.
- To restore (with the server stopped): `pg_restore --clean --if-exists --no-owner --dbname=<address> <backup.dump>`.
- The data of the sessions of 4–12 November stay in `db.sqlite3` and `veri_yedekleri/*.sqlite3`. They were not moved to PostgreSQL.
- Before a real session, run a rehearsal with `deney_testleri/yuk_testi.py`.

## Data analysis (Chapter 3)

Python analysis of the first Beta Sessions (117 participants, 39 groups) is in [`analysis/`](analysis/README.md):
pre-planned hypothesis tests, network effects, prosocial measurement and structural estimation of the CES
parameters `(σ, λ)`. Data are not included.
The analysis of all Beta Sessions (222 participants, 74 groups) is in
[thesis-experiment-analysis](https://github.com/ozgeyurdakurban/thesis-experiment-analysis).

## License

My original code contributions are licensed under **MIT**; my original text and creative content under **CC BY 4.0**. Third-party material retains its own terms. See [scope and full texts](LICENSE.md).
