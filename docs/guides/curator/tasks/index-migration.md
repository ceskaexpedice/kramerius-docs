[Úvod](../../../index.md) > [Návody](../../../guides/index.md) / [Kurátor](../../curator/index.md) / [Úlohy](index.md)

# Migrace indexu

V jádře a admin prostředí lze nyní spustit kopírovací procesy z indexu do indexu. 
Využívat to lze v případech, kdy se během releasu mění schéma. (Pouze schéma a není nutná celá reindexace z Akubra repozitáře).

## Předpoklady

- máte roli kurátora
- je vytvořena cílová kolekce, kam chcete kopírovat 

---

## Postup

1. Otevřete **Admin klienta**
2. Přejděte do sekce **Repozitář**
3. Vyberte **Hromadné úpravy dat/Migrovat Solr Core**
   ![Index migration 1](assets/index-migration-1.png)
4. Dialog pro kopírování umožní kopírovat pouze indexy logs, process a search
   ![Index migration 2](assets/index-migration-2.png)

---

