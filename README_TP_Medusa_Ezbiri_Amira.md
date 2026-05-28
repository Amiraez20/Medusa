# TP - Bypass de la détection root Android avec Medusa

## Auteur
**Ezbiri Amira**

## Objectif
Ce TP a pour but de documenter, dans un environnement de test autorisé, la mise en place de Frida et Medusa afin de valider un bypass de détection root sur Android.

## Contenu du dossier
- `report_medusa.tex` : source LaTeX du rapport
- `report_medusa.pdf` : version PDF du rapport
- captures d'écran utilisées dans le rapport :
  - `01_frida_version.png`
  - `02_frida_server.png`
  - `03_early_output.png`
  - `04_medusa_output1.png`
  - `05_frida_ps_apps.png`
  - `06_medusa_cli.png`
  - `07_medusa_banner.png`
  - `08_medusa_modules.png`
  - `09_medusa_logs.png`
  - `10_insecurebankv2.png`

## Résumé des étapes
1. Vérification de l'installation de Frida.
2. Préparation et lancement de `frida-server`.
3. Contrôle de la communication avec l'émulateur via `frida-ps`.
4. Lancement de Medusa.
5. Activation du module de bypass root.
6. Validation finale sur l'application cible `InsecureBankv2`.

## Remarque
Ce TP doit être réalisé uniquement sur des appareils et applications pour lesquels vous avez une autorisation explicite.
