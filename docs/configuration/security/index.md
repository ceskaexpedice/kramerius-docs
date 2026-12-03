# Konfigurace zabezpečení

Tato část popisuje, jak se bezpečnostní model Krameria nastavuje a spravuje v běžícím systému.

Na rozdíl od technické konfigurace (properties, deployment) jde o **datový model uložený v databázi a externím identity provideru**.
➡️ [Navody](../../guides/admin/security/index.md)

---

## Keycloak
Keycloak je externí komponenta, kterou Kramerius využívá pro autentizaci i autorizaci. Konfigurace spočívá přímo v nastavování
údajů v prostředí Keycloak a také v nastavování v Krameriu.
Konfigurace s přímou vazbou na Keycloak ➡️ [Keycloak](keycloak.md)  

### Co je spravováno externě
- uživatelé
- role
- autentizace (login, tokeny)

Kramerius tato data pouze využívá.

---

## Co je spravováno v Krameriu 

Kramerius obsahuje administrační model pro:

- mapování rolí na akce
- přiřazení kritérií k akcím
- definici oprávnění (rights)

Tato data jsou uložena v databázi. Potřebné informace viz navazující dokumentace na konci stránky.


---

## Navazujici dokumentace

- ➡️ [Základní pojmy](../../core-concepts/security/index.md)
- ➡️ [Architektura](../../architecture/security/index.md)
- ➡️ [Reference](../../reference/security/index.md)
- ➡️ [Navody](../../guides/admin/security/index.md)
