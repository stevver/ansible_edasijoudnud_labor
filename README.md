# Ansible edasijõudnud labor – Templates ja Vault

## Projekti ülevaade

- Kasutab **Jinja2 template’e**, et luua dünaamilisi konfiguratsioonifaile (Apache, MySQL, PHP-FPM).
- Kasutab **Ansible Vaulti**, et hoida paroole ja muid tundlikke andmeid krüpteeritult.
- Näitab **group_vars** ja **host_vars** kasutamist erinevate keskkondade (development, production) ja rollide (webservers, dbservers) jaoks.
- Kasutab **handlers’eid**, et Apache, MySQL ja PHP-FPM teenuseid taaskäivitada ainult siis, kui konfiguratsioon muutub.

## Kataloogistruktuur

- `inventory/hosts.yml` – serverid ja grupid (webservers, dbservers, development, production)
- `inventory/group_vars/` – grupipõhised muutujad ja Vaulti failid
- `inventory/host_vars/` – hostipõhised muutujad (vajadusel)
- `playbooks/site.yml` – põhi playbook
- `playbooks/templates/` – Apache, MySQL ja PHP-FPM template’id

## Käsud käivitamiseks

Projekti juurkaustas (`ansible-advanced/`):

```bash
ansible-playbook --syntax-check playbooks/site.yml

ansible-playbook --check playbooks/site.yml --ask-vault-pass

ansible-playbook playbooks/site.yml --ask-vault-pass
```

Soovi korral saab piirata keskkonda:

```bash
ansible-playbook playbooks/site.yml --ask-vault-pass -l development
ansible-playbook playbooks/site.yml --ask-vault-pass -l production
```

Playbook on idempotentne – mitu korda järjest käivitades ei tohiks pärast esimest korda enam muudatusi olla.
