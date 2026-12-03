# Zadanie 2 – inwentarz trzech środowisk

Grupy `dev`, `staging`, `prod`, każda z dziećmi `<środowisko>_web` i `<środowisko>_db`
(nazwy grup w Ansible są globalne, stąd prefiks). Wspólne grupy `web` i `db` zbierają hosty
wszystkich środowisk – na `web` działa playbook.

Różnice między środowiskami są tylko w `group_vars/<środowisko>/main.yml`:

| | dev | staging | prod |
|---|---|---|---|
| `worker_processes` | 1 | 2 | auto |
| poziom logowania | debug | info | warn |
| domena | dev.sklep.lab.local | staging.sklep.lab.local | sklep.lab.local |

`site.yml` nie zawiera `when` ani nazw środowisk. Hosty mają `ansible_connection: local`,
więc konfiguracja jest generowana do plików `<host>.conf` w tym katalogu.

## Uruchomienie
    ansible-playbook site.yml --limit dev
    ansible-playbook site.yml --limit prod
    diff dev-web1.conf prod-web1.conf
