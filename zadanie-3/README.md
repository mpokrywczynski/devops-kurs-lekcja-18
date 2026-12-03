# Zadanie 3 – raport o flocie

`raport.yml` ma dwie gry:
1. `hosts: all` – zbiera fakty ze wszystkich węzłów (przykładowe `web1` i `db1`,
   oba z `ansible_connection=local`, więc pokazują dane tej samej maszyny),
2. `hosts: localhost` – szablon `templates/raport-floty.md.j2` tworzy `raport-floty.md`
   (pętla po `groups['all']`, dane każdego hosta z `hostvars`).

Plik generuje szablon, nie `shell`; przy każdym uruchomieniu jest porównywany z aktualnymi faktami.

## Uruchomienie
    ansible-playbook raport.yml
    cat raport-floty.md
