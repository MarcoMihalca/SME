# Sistem de Monitorizare Energetică (SME) — Eaton `NZMH4-PX1600-TAZ` (PXR25)

Aplicație web modulară în **Python** pentru monitorizarea în timp real prin **USB–RS485 (Modbus RTU)** a unui lanț (daisy-chain) de disjunctoare **Eaton `NZMH4-PX1600-TAZ`** (unitate electronică **PXR25**) și module **`NZM4-XBSM-TAZ-N`**, cu interfață SCADA modernă, autentificare RBAC, persistență **TimescaleDB** și **Mod Demo Live**.

---

## Capturi de ecran

### 1. Autentificare (Temă Zi / Noapte)
![Autentificare SME](docs/screenshots/login.png)

### 2. Dashboard Telemetrie Live (KPI Energetici, Consum/Cost, Gauge Putere & Parametri Trifazați)
![Dashboard Telemetrie SME](docs/screenshots/dashboard-telemetry-light.png)

### 3. Grafice Live & Măsurători (Temă Noapte)
![Grafice Live Tema Noapte](docs/screenshots/dashboard-charts-dark.png)

### 4. Administrare Utilizatori, Roluri RBAC & Jurnal de Audit
![Utilizatori si Audit RBAC](docs/screenshots/users-rbac.png)

---

## Funcționalități Principale

- **Topologie RS-485 Daisy-Chain & Scanare Automată (`Slave ID 1, 2, 3, ...`)**: detectează automat dispozitivele active în lanț și afișează pop-up interactiv la pierderea unui dispozitiv, cu opțiune de oprire de siguranță pentru intervenție hardware.
- **Monitorizare Sarcină față de Pragul `Ir` (`Reg 403007 / 0x0BBE`)**: gauge radial + riglă vizuală cu repere la 80% (Atenție) și 100% (`Ir`), plus alertă sonoră (Web Audio API) cu Mute/Unmute, Test și Confirmare.
- **Analiză Perioadă, Tarif & Cost Energie**: selector interval (`Început` / `Sfârșit` + buton `Astăzi`), tarif configurabil (`lei/kWh`), calcul automat consum (`kWh`) și cost (`lei`), cu buton de resetare contor.
- **6 Carduri KPI & Mediu Tablou**: putere activă instantanee (`kW`), consum în perioada selectată (`kWh`), cost (`lei`), factor de putere (`cos φ` cu încadrare ANRE $\ge 0.92$), temperatură tablou (`°C`) și umiditate tablou (`%`).
- **Gauge Circular „Consum Instantaneu” + Grilă „Parametri Trifazați”**: 20 de parametri ai contorului (curenți pe faze R/S/T și nul, tensiuni fază-nul și linie-linie, puteri activă/reactivă/aparentă, energii totală/importată/exportată, frecvență, factor de putere, temperatură, umiditate).
- **Grafice Live Modulare + Mod Simplu / Mod Avansat**: grafice Canvas în timp real, 8 indicatori de calitate a energiei (NEMA / EN 50160 / ANRE), setări de protecție active (Tabel 27) și istoric declanșări.
- **Mod Demo Live & Simulare Depășire `Ir`**: permite testarea completă a interfeței fără hardware conectat pe USB.
- **Autentificare & Autorizare RBAC (`Login/users.db`)**: parole hash-uite `PBKDF2-HMAC-SHA256` (310.000 iterații), sesiuni cookie `HttpOnly`, protecție CSRF, blocare temporară după încercări eșuate, roluri `admin` și `user`, și jurnal de audit.
- **Persistență Duală**: export automat **CSV** (`pxr25_log.csv`) și scriere asincronă în loturi (*Batch Insert*) către **PostgreSQL 16 + TimescaleDB** (Docker).
- **Interfață Adaptivă**: temă **Zi (albă)** implicită + temă **Noapte (dark)**, responsivă pe desktop, tabletă și mobil.

---

## Structura Proiectului

```text
SME/
├── main.py                              # Entry-point — pornește Dashboard-ul Web (sau modul --console)
├── requirements.txt                     # Dependențe Python (pymodbus, pyserial, psycopg[binary])
├── render.yaml                          # Configurație automată de deploy pe Render.com
├── docker-compose.yml                   # Serviciu Docker PostgreSQL 16 + TimescaleDB (Container: SME)
├── docker/
│   └── init_timescaledb.sql             # Hypertable, Continuous Aggregates (1m/15m) și Retenție
├── docs/
│   └── screenshots/                     # Capturi de ecran pentru documentație
├── Login/
│   ├── database.py                      # Strat SQLite (PBKDF2, sesiuni, RBAC, audit, seed utilizatori)
│   └── main.py                          # Utilitar desktop Tkinter pentru administrare utilizatori
├── tests/
│   ├── test_bug_fixes.py                # Teste unitare și de regresie pentru stack-ul PXR25
│   ├── test_login_module.py             # Teste unitare pentru baza de date de autentificare
│   └── test_web_auth_rbac.py            # Teste de integrare pentru autentificare, CSRF și RBAC
└── src/
    └── eaton_pxr/
        ├── auth.py                      # Manager sesiuni HTTP, rate-limiting, CSRF și permisiuni RBAC
        ├── analytics.py                 # Indicatori de calitate a energiei și evaluare alarme
        ├── cli.py                       # Interfața CLI (--host, --web-port, --no-browser, --console)
        ├── connection.py                # Gestiune conexiune USB–RS485 și detecție porturi COM
        ├── csv_exporter.py              # Export automat în CSV
        ├── database.py                  # Coadă RAM (queue.Queue) + Bulk Insert TimescaleDB
        ├── decoder.py                   # Decodare registre 16/32 biți (Fixed-Point, Float, Protecții)
        ├── models.py                    # Modele de date (PxrSnapshot, EnergyIndicator, TripEvent)
        ├── reader.py                    # Citire Modbus RTU în blocuri contigue
        ├── registers.py                 # Harta registrelor Modbus PXR25 și tabelele de coduri Eaton
        ├── scanner.py                   # Scanare automată lanț Slave ID și calcul Average-uri
        └── web/
            ├── server.py                # Server HTTP multi-threaded, API REST, health check (/api/health)
            └── templates/
                ├── login.html           # Pagina de autentificare (Zi / Noapte)
                └── dashboard.html       # Interfața SCADA completă
```

---

## Rulare Locală

1. **Instalează dependențele**:
```powershell
python -m venv .venv
.\.venv\Scripts\pip.exe install -r requirements.txt
```

2. **(Opțional) Pornește TimescaleDB în Docker**:
```powershell
docker compose up -d
```

3. **Pornește Dashboard-ul Web**:
```powershell
.\.venv\Scripts\python.exe main.py
```
Aplicația pornește pe `http://127.0.0.1:8080` și deschide automat browserul.

---

## Deploy în Cloud (Render.com)

Proiectul include [render.yaml](render.yaml) și suport nativ pentru variabilele de mediu `PORT` și `--host 0.0.0.0 --no-browser`:

- **Build Command:** `pip install -r requirements.txt`
- **Start Command:** `python main.py --host 0.0.0.0 --no-browser`
- **Health Check Path:** `/api/health`

### Conturi Inițiale (create automat la prima pornire)

| Rol | Utilizator | Parolă implicită | Variabile de mediu (opțional) |
| :--- | :--- | :--- | :--- |
| `admin` | `admin` | `Admin123!` | `SME_DEFAULT_ADMIN_USER`, `SME_DEFAULT_ADMIN_PASSWORD` |
| `user` | `GribAlexandru` | `AlexandruGrib21!` | `SME_DEFAULT_USER_NAME`, `SME_DEFAULT_USER_PASSWORD` |

---

## Rulare Teste

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -p "test_*.py"
```
