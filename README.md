# LAB13-SEC
# Laboratoire — Bypass de la Détection Root Android avec Objection

## 🎯 Objectif
Ce laboratoire montre comment contourner les mécanismes de détection de root sur Android à l’aide de **Frida** et **Objection**.  
L’objectif est d’instrumenter dynamiquement une application Android afin de neutraliser les vérifications de root les plus courantes.

---

# 🧰 Outils requis

| Outil | Utilisation |
|---|---|
| ADB | Communication avec l’appareil Android |
| Frida + frida-server | Instrumentation dynamique |
| Objection | Interface simplifiée basée sur Frida |
| APK cible | Application intégrant une détection de root |

---

# 📦 Pré-requis

Avant de commencer, assurez-vous de disposer des éléments suivants :

- Un appareil Android rooté ou un émulateur avec accès root
- Débogage USB activé
- Python 3.8+ installé
- `pip` configuré correctement
- Versions compatibles de **Frida** et **frida-server**

---

# 🚀 Mise en place du laboratoire

## 1️⃣ Installation d’Objection

Installer l’outil via `pipx` :

```bash
pip install --user pipx
pipx ensurepath
pipx install objection

Vérifier l’installation :

objection --version
2️⃣ Configuration de Frida sur Android
Identifier l’architecture de l’appareil
adb shell getprop ro.product.cpu.abi

Télécharger ensuite le frida-server correspondant depuis les releases officielles de Frida.

Envoyer et démarrer frida-server
adb push frida-server /data/local/tmp/

adb shell chmod 755 /data/local/tmp/frida-server

adb shell "/data/local/tmp/frida-server -l 0.0.0.0" &
Vérifier la connexion Frida
frida-ps -Uai

Si la liste des applications apparaît, la connexion est fonctionnelle.

3️⃣ Lancer Objection sur l’application cible

Syntaxe générale :

objection -g <package_name> explore

Exemple :

objection -g com.example.rootcheck explore
🔓 Désactivation de la détection de root

Une fois dans le shell Objection, exécuter :

android root disable

Cette commande applique automatiquement plusieurs hooks Java afin de neutraliser les vérifications de root les plus répandues :

File.exists()
Runtime.exec()
System.getProperty()
Vérification de binaires su
Recherche d’applications SuperUser
✅ Validation du contournement

Après injection :

Les alertes de root ne doivent plus apparaître
L’application doit fonctionner normalement
Les restrictions liées au root doivent être levées
⚡ Automatisation du bypass

Pour lancer automatiquement le bypass dès l’injection :

objection -g <package_name> explore --startup-command "android root disable"

Cette méthode évite d’exécuter la commande manuellement à chaque démarrage.

🧩 Cas des protections natives

Certaines applications utilisent des contrôles implémentés en C/C++ dans des bibliothèques natives (.so).

Dans ce cas :

Analyser la bibliothèque avec Ghidra
Identifier les fonctions de détection
Écrire un hook Frida personnalisé
Exemple de hook natif
Interceptor.attach(
    Module.findExportByName("libnative.so", "check_root"),
    {
        onEnter: function(args) {
            return 0;
        }
    }
);
🧪 Exercices pratiques
Exercice 1 — RootBeer Sample
Télécharger l’application RootBeer Sample
Vérifier la détection de root
Bypasser les protections avec Objection
Exercice 2 — Hook manuel Frida

Créer un script Frida permettant d’intercepter :

File.exists("/system/app/Superuser.apk")
Exercice 3 — Automatisation complète

Créer un script shell ou batch permettant :

le lancement de frida-server
l’injection Objection
l’activation automatique du bypass root
📊 Commandes Objection utiles
Commande	Description
android root disable	Désactive les vérifications root Java
android sslpinning disable	Contourne le SSL Pinning
env	Affiche les variables d’environnement
ls / cd	Navigation dans les fichiers de l’application
jobs list	Liste les hooks actifs
frida -U -l script.js --no-pause	Injection directe d’un script Frida
🛠️ Dépannage
Problème	Solution
objection introuvable	Ajouter le dossier Python Scripts au PATH
frida-server se ferme	Le lancer en arrière-plan avec &
android root disable inefficace	Présence probable de checks natifs
Crash après injection	Vérifier la compatibilité des versions Frida
📚 Ressources utiles
Objection GitHub
Documentation officielle Frida
OWASP MSTG — Testing Root Detection
🧾 Conclusion

Ce laboratoire permet de comprendre les principales techniques utilisées pour contourner les mécanismes de détection de root Android grâce à l’instrumentation dynamique.
Objection simplifie fortement l’utilisation de Frida pour les protections Java, tandis que les protections natives nécessitent des hooks personnalisés plus avancés.
