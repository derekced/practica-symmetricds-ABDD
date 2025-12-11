# Practica Symmetric — local setup notes

Status (current):
- PostgreSQL (root node) is run in Docker and mapped to host port 5433 -> container 5432.
- MySQL (store node) runs from a custom image that includes `my.cnf` with
  `log_bin_trust_function_creators=1` so SymmetricDS can create functions safely.

Changed files:
- `docker-compose.yml` — Postgres host port: `5433:5432`, MySQL service configured to build from `mysql/`.
- `engines/corp-000.properties` — `db.url` points to `localhost:5433`.
- `engines/store-001.properties` — new engine file for the MySQL store.
- `mysql/Dockerfile` and `mysql/my.cnf` — custom MySQL image and config.

Quick commands

- Start services (Postgres + MySQL):
```powershell
Set-Location 'C:\Users\derek\Desktop\practica-symmetric'
docker-compose -f docker-compose.yml up -d postgres-db mysql-db
```

- Rebuild MySQL custom image after changing `mysql/my.cnf`:
```powershell
Set-Location 'C:\Users\derek\Desktop\practica-symmetric'
docker-compose -f docker-compose.yml build mysql-db
docker-compose -f docker-compose.yml up -d mysql-db
```

- Verify MySQL variable (should show ON):
```powershell
docker exec -e MYSQL_PWD=rootpassword nodo_client_mysql mysql -u root -e "SHOW VARIABLES LIKE 'log_bin_trust_function_creators';"
```

- Run SymmetricDS table creation for engines (from symmetric-server folder):
```powershell
Set-Location 'C:\Users\derek\Desktop\practica-symmetric\symmetric-server-3.16.8'
.\bin\symadmin.bat --engine corp-000 create-sym-tables
.\bin\symadmin.bat --engine store-001 create-sym-tables
```

List tables (examples):
- PostgreSQL `sym_` tables:
```powershell
docker exec -e PGPASSWORD=password_pg nodo_root_pg psql -U admin_pg -d sym_root_db -c "SELECT table_name FROM information_schema.tables WHERE table_schema='public' AND table_name LIKE 'sym_%' ORDER BY table_name;"
```
- MySQL `sym_` tables:
```powershell
docker exec -e MYSQL_PWD=password_mysql nodo_client_mysql mysql -u admin_mysql -D sym_client_db -e "SHOW TABLES LIKE 'sym_%';"
```

Credentials (from `docker-compose.yml`):
- Postgres user: `admin_pg`, password: `password_pg`, database: `sym_root_db` (host port `5433`).
- MySQL user: `admin_mysql`, password: `password_mysql`, database: `sym_client_db`.
- MySQL root: `rootpassword`.

Notes and recommendations:
- I left Postgres mapped to host `5433` to avoid colliding with a local Postgres on `5432`.
  If you prefer `5432`, stop your local Postgres and change `docker-compose.yml` mapping back to `5432:5432`.
- The custom MySQL image includes `my.cnf` so `log_bin_trust_function_creators` persists across restarts. If you change `mysql/my.cnf`, rebuild the image as shown above.
- The current setup is ready: `symadmin` ran successfully for both `corp-000` and `store-001` during setup.

If you want, I can:
- revert Postgres to `5432` mapping (I will stop local Postgres if you confirm), or
- add a short script to automate rebuild+start steps.
