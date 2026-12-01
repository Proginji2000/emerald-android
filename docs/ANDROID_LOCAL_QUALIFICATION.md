# Qualification locale et déploiement Emerald Extended

**État au 24/11/2026 :** plan de qualification préparé. Référence EE-002 / issue #9. Ne pas confondre accès GitHub, CI 3DS, compilation Android et essais matériels.

## Périmètre et limites
- Utiliser un environnement de compilation local compatible. Conserver la ROM française, les clés de signature et les données de test hors des dépôts.
- Sélectionner un seul appareil ADB explicitement autorisé par son propriétaire.
- L'application officielle com.cer0.emerald et toutes ses données sont hors périmètre. Seul com.cer0.emerald.dev peut être piloté. Les scénarios avec sauvegarde exigent une fixture de test et un mécanisme de restauration démontré.

## Étapes de qualification

| Phase | Critères |
| --- | --- |
| A — Inventaire | Checkout, outils, SDK, ADB et appareil identifié ; commandes de lecture uniquement |
| C — Build | Commit exact et CI qualifiée, preflight_fr.sh --build avec VOXEL_LOCAL=1 et ROM locale ; vérifier package Dev et signature, archiver empreinte APK et log local |
| D — Déploiement | Détecter et valider l'appareil ADB ; vérifier sauvegardes Dev et APK précédent, espace et signature ; installer uniquement le package Dev en conservant ses données, vérifier démarrage |
| E — Tests | Smoke test, commandes, capture écran haut/bas, logs horodatés ; scénarios reproductibles ; vérifier assertions et absence de crash |
| F — Rollback | Retour à un APK compatible signé par la même clé et restauration qualifiée des données Dev ; ne jamais désinstaller/effacer les données en cas d'échec |

## Briques vérifiées dans la branche PR #7
- android_port/tools/preflight_fr.sh : build FR debug, sans installation.
- android_port/tools/build.sh : constructeur existant, installation ADB optionnelle. Conserver --no-install pour contrôler explicitement le résultat avant déploiement.
- android_port/tools/capture.sh : déclenchement et récupération des deux écrans ; adapter sélection ADB, fraîcheur des fichiers et validation des dimensions.
- android_port/tools/newgame.sh : injection de touches et lecture des logs ; il efface actuellement le journal logcat et lance une nouvelle partie. **Ne pas exécuter sans fixture et protections.** Ne pas assimiler son message final à un test réussi.
- android_port/src/android_log.c : tag logcat Emerald, et port.log si debug.txt existe. Collecter les logs de la session Dev, sans effacer le journal global.
- 3ds_port/src/3ds_scenario.c : mécanisme de record/play/queue, sauvegarde mémoire en lecture playback et digests. Le build Android inclut cette source via android_port/android.mk et android_platform.c initialise le scénario. Qualifier réellement sur Thor avant utilisation. Un scénario peut contenir une sauvegarde : conserver localement uniquement.

## Première action — diagnostic local, sans modification de configuration
Depuis un environnement de compilation compatible, avec Thor allumée et reliée en USB :
```bash
cd /chemin/vers/emerald-android || exit 1
printf '\n=== CHECKOUT ===\n'
git branch --show-current
git rev-parse --short HEAD
git status --short
printf '\n=== SDK / ADB ===\n'
SDK="${ANDROID_HOME:-$HOME/Android/Sdk}"
if command -v adb >/dev/null 2>&1; then
    adb version
    adb devices -l
elif [[ -x "$SDK/platform-tools/adb" ]]; then
    "$SDK/platform-tools/adb" version
    "$SDK/platform-tools/adb" devices -l
else
    echo 'ADB Linux absent ou non accessible'
fi
```
ADB peut démarrer son daemon local. Ne pas accepter de clé d'une machine inconnue. Si aucun appareil n'est détecté, vérifier la connexion USB et la configuration ADB avant de continuer.

## Conditions STOP
- Identité de console ambiguë, package incorrect, signature différente, build/CI FAIL, sauvegarde non préservée, appareil indisponible, exécution concurrente.
- Le défaut SAVE EE-001 bloque la validation de déploiement automatique avec sauvegarde. Les diagnostics en lecture seule restent autorisés.
- Ne publier ni ROM, sauvegarde, captures contenant données de jeu privées, clé debug, ni APK local. Les rapports publics ne contiennent que résultats et preuves expurgées. Ne pas publier d’identifiant matériel, de chemin personnel ou de détail de l’environnement interne.
