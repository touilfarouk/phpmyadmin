# ⚠️ phpMyAdmin : Stockage de configuration non configuré

Le message que vous voyez dans **phpMyAdmin** :

> _"Le stockage de configurations phpMyAdmin n'est pas complètement configuré, certaines fonctionnalités ont été désactivées."_

signifie que certaines **fonctionnalités avancées** ne sont pas disponibles, car les **tables nécessaires** au stockage de configuration n’ont pas encore été créées.

---

## ❓ Pourquoi ces tables sont-elles nécessaires ?

Ces **tables spéciales** permettent à phpMyAdmin de stocker :

- 📌 Les **signets** (Bookmarks) pour les requêtes SQL  
- 🕘 L’**historique SQL**  
- 🔗 Les **relations entre tables**  
- 🗨️ Les **commentaires** sur les colonnes  
- 📄 La **génération de PDF**  
- 🔁 Les **transformations de colonnes**  
- 📊 Le **suivi de changements** (tracking)  
- ...et d'autres fonctionnalités avancées

---

## ✅ Comment résoudre ce problème ?

### 🛠️ Option 1 : Import manuel du script SQL

Si l’option automatique n’apparaît pas dans l’interface, vous pouvez importer **manuellement** le script SQL fourni avec phpMyAdmin.

#### Étapes :

1. Ouvrez phpMyAdmin
2. Sélectionnez la base de données de votre choix
3. Allez dans l'onglet **"Importer"**
4. Sélectionnez le fichier `create_tables.sql` situé dans :

```bash
/xampp/phpMyAdmin/sql/create_tables.sql

ou

/usr/share/phpmyadmin/sql/create_tables.sql

Cliquez sur "Exécuter" pour lancer l'importation

Dernière étape (facultative mais recommandée)

Configurez phpMyAdmin pour qu’il utilise la base de données contenant ces tables.


$cfg['Servers'][1]['controlhost'] = 'localhost';
$cfg['Servers'][1]['controluser'] = 'root';
$cfg['Servers'][1]['controlpass'] = ''; // mot de passe root, vide par défaut sous XAMPP
$cfg['Servers'][1]['pmadb'] = 'phpmyadmin';

$cfg['Servers'][1]['bookmarktable'] = 'pma__bookmark';
$cfg['Servers'][1]['relation'] = 'pma__relation';
$cfg['Servers'][1]['table_info'] = 'pma__table_info';
$cfg['Servers'][1]['table_coords'] = 'pma__table_coords';
$cfg['Servers'][1]['pdf_pages'] = 'pma__pdf_pages';
$cfg['Servers'][1]['column_info'] = 'pma__column_info';
$cfg['Servers'][1]['history'] = 'pma__history';
$cfg['Servers'][1]['table_uiprefs'] = 'pma__table_uiprefs';
$cfg['Servers'][1]['tracking'] = 'pma__tracking';
$cfg['Servers'][1]['userconfig'] = 'pma__userconfig';
$cfg['Servers'][1]['recent'] = 'pma__recent';
$cfg['Servers'][1]['favorite'] = 'pma__favorite';
$cfg['Servers'][1]['users'] = 'pma__users';
$cfg['Servers'][1]['usergroups'] = 'pma__usergroups';
$cfg['Servers'][1]['navigationhiding'] = 'pma__navigationhiding';
$cfg['Servers'][1]['savedsearches'] = 'pma__savedsearches';
$cfg['Servers'][1]['central_columns'] = 'pma__central_columns';
$cfg['Servers'][1]['designer_settings'] = 'pma__designer_settings';
$cfg['Servers'][1]['export_templates'] = 'pma__export_templates';
