# 🎯 Tâches restantes – Phase 2 Gestion DSI

## 📌 Bloc D — Équipements et Techniciens dans les Incidents
- [ ] **`incidents/create.blade.php`** – permettre la **sélection multiple d’équipements** et le **choix de l’état** de chaque équipement (via le pivot `etat_equipement_id`).
- [ ] **`incidents/index.blade.php`** – ajouter des colonnes affichant les **équipements associés** ainsi que leurs **états**, et éventuellement les techniciens liés.
- [ ] **`incidents/show.blade.php`** – page de détail montrant la liste des équipements avec leurs états et la liste des techniciens assignés.
- [ ] **`IncidentController.php`** – implémenter la synchronisation du pivot `equipement_incident` (avec `etat_equipement_id`) lors du `store` et du `update`, et récupérer correctement les relations dans les vues.

## 📦 Bonus / Améliorations futures
- Ajouter des **tests fonctionnels** couvrant la création d’un incident avec plusieurs équipements et états.
- Mettre en place une **validation côté front** (JavaScript) pour éviter les conflits de dates/horaires.
- Créer un **rapport d’audit** affichant le nombre d’incidents par état d’équipement.

---
*Cette liste sera maintenue à jour dans le dépôt GitHub.*
