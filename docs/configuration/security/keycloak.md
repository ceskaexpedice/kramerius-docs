[Úvod](../../index.md) > [Konfigurace](../../configuration/index.md)

# Keycloak configuration

## Realm

Každá instalace má vlastní realm.

---

## Clients

- krameriusClient (UI)
- account

---

## Role model

- realm roles
- client roles

---

## Identity federation

- SAML
- LDAP (volitelně)

---

## Protocol mappers

- roles
- attributes (eduPerson*)

---

## Protocol mappers

- roles
- attributes (eduPerson*)

---
## Nastavení sledování uživatelkých událostí

Pro události typu přihlášení, získání tokenu je nutné zapnout sledování událostí.  To je možné dle následujícího nastavení:

```
Realm settings > User events settings > Save settings = On 
```

   ![Event keycloak](assets/Keycloak-events.png)

---

## Údaje pro připojení aplikace Uživatelské účty
Aplikace se ke Keycloaku připojuje pomocí servisního účtu. Přihlašovací údaje a URL se nastavují v souboru configuration.properties:
➡️ [Uživatelské účty](../../guides/admin/security/keycloak-users.md)

```properties
keycloak.admin.url=https://eduid.xxx
keycloak.admin.clientId=<client_id>
keycloak.admin.secret=<client_secret>
```

Servisní účet musí mít v příslušném realm přiřazené role z klienta realm-management:

| Role | Význam |
|---|---|
| `manage-authorization` | Správa autorizačních oprávnění a politik |
| `query-users` | Vyhledávání a čtení uživatelů |
| `realm-admin` | Plná správa realmu |
| `manage-clients` | Správa klientů |
| `create-client` | Vytváření klientů |
| `query-realms` | Vyhledávání realmů |
| `manage-users` | Správa uživatelů |
| `manage-identity-providers` | Správa identity providerů |
| `impersonation` | Přihlašování jako jiný uživatel |
| `query-groups` | Vyhledávání skupin |
| `view-authorization` | Čtení autorizačních nastavení |
| `query-clients` | Vyhledávání klientů |
| `view-identity-providers` | Čtení nastavení identity providerů |
| `view-realm` | Čtení nastavení realmu |
| `view-clients` | Čtení nastavení klientů |
| `view-events` | Čtení událostí |
| `manage-events` | Správa událostí a jejich konfigurace |

## Správa autorizace
➡️ [Správa autorizace](../../guides/admin/security/keycloak-role-mapping.md)

## Konfigurační soubor `keycloak.json`

Konfigurace OAuth klienta může být alternativně načítána ze souboru `keycloak.json`.

Soubor keycloak.json definuje propojení Krameria s identity providerem a je uložen v pracovním adresáři Krameria.

```
{
  "realm": "kramerius",
  "auth-server-url": "http://localhost:8083/auth/",
  "ssl-required": "external",
  "resource": "krameriusClient",
  "verify-token-audience": false,
  "confidential-port": 0,
  "policy-enforcer": {}
}
```

V produkčním prostředí je tedy třeba příslušně upravit hodnoty `secret`  a  `auth-server-url`
Obsahuje zejména:
- název realmu
- URL autentizačního serveru
- identifikaci klienta
  V produkčním prostředí je nutné upravit zejména:
- auth-server-url
- secret pokud je použit

---

## Shrnutí

Konfigurace Keycloak definuje identitu a role uživatelů.
