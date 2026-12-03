# Zadanie 1 – playbook wzmacniający system

Playbook `hardening.yml`: pakiety bazowe, strefa Europe/Warsaw, użytkownik `admin` z kluczem,
SSH bez roota i bez haseł, `MaxAuthTries 3`, automatyczne aktualizacje bezpieczeństwa.
Każda zmiana SSH jest sprawdzana (`validate`) i powiadamia handler, który przeładowuje usługę.

Adres w `inventory.ini` jest przykładowy. Playbook sprawdziłem przez `--syntax-check`
i `ansible-lint` (0 błędów), nie uruchamiałem go na serwerze.

## Uruchomienie
    ansible-playbook hardening.yml
