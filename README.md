# LAB-18-FireStorm-R-solution-d-taill-e-tape-par-tape


# Compte-rendu Technique : Challenge FireStorm
**Module :** Mobile Security & Penetration Testing  
**Auteur :** [BELLAFRKH ZAYNAB]  
**Niveau :** Intermédiaire  

---

## I. Résumé du Challenge
L'application `FireStorm.apk` sert de passerelle vers une base de données Firebase. Le défi réside dans le fait que les informations d'identification sont générées par une routine hybride (Java + binaire natif) qui n'est jamais sollicitée par l'application lors de son utilisation normale. L'objectif était d'automatiser l'appel de cette routine pour exfiltrer le secret de connexion.

---

## II. Investigation Statique (Reverse Engineering)
L'utilisation de **Jadx-GUI** a permis de disséquer l'APK. L'analyse s'est focalisée sur la `MainActivity` où une fonction nommée `Password()` a été repérée.

**Observations clés :**
* **Logique de construction :** Le mot de passe est un assemblage de chaînes de caractères provenant des ressources XML et d'un retour de fonction native.
* **Composant natif :** La bibliothèque `libfirestorm.so` traite une partie de la génération via JNI (Java Native Interface).
* **Infrastructure :** Les paramètres de connexion (URL de la DB et API Key) sont inscrits en clair dans `strings.xml`.

<img width="945" height="591" alt="image" src="https://github.com/user-attachments/assets/7ab3e756-ee63-42b6-bab2-5f236bb27351" />

<img width="1272" height="587" alt="image" src="https://github.com/user-attachments/assets/b212d3c9-a770-4ad0-aa12-8fee31d7bb0c" />


---

## III. Phase d'Instrumentation (Frida)
Pour contourner l'absence d'appel de la fonction `Password()`, l'instrumentation dynamique avec **Frida** a été privilégiée sur un environnement Android rooté.

**Stratégie de Hooking :**
Au lieu de modifier la méthode, nous avons utilisé `Java.choose` pour identifier l'instance active de `MainActivity` et invoquer la méthode `Password()` "à la demande".

**Commande de lancement :**
```bash
frida -U -f com.pwnsec.firestorm -l exploit.js --no-pause
```

**Résultat de l'interception :**
Le serveur Frida a renvoyé avec succès une chaîne de caractères dynamique, preuve que la librairie native a été correctement exécutée dans le contexte du processus.

<img width="1277" height="550" alt="image" src="https://github.com/user-attachments/assets/ec1dd873-a6e7-4ead-bc38-68b64924e8e9" />


---

## IV. Exfiltration des Données (Python)
La dernière étape a consisté à développer un client Firebase éphémère en Python (`pyrebase4`) pour valider les accès.

**Déroulement de l'attaque :**
1.  Injection des credentials (Email + Pass extrait).
2.  Établissement d'une session authentifiée.
3.  Requête `GET` sur la racine de la Realtime Database pour extraire la récompense.

*Script d'exploitation*
<img width="985" height="448" alt="image" src="https://github.com/user-attachments/assets/4820fffa-fa0e-4f0f-88a8-d7e3b73462e7" />

<img width="917" height="107" alt="image" src="https://github.com/user-attachments/assets/46ef8715-591f-45ae-8431-60d659a8e488" />

---

## V. Analyse Critique
Ce lab illustre parfaitement qu'un secret, même généré par du code compilé (C++) et non utilisé par l'UI, est vulnérable dès lors qu'il réside dans l'espace mémoire d'une application. La sécurité ne doit pas reposer sur la dissimulation (obscurité) mais sur des contrôles d'accès robustes côté serveur (Firebase Rules).

**Flag capturé :** `PWNSEC{C0ngr4ts_Th4t_w45_4N_345y_P4$$w0rd_t0_G3t!!!0R!5_!t???}`

***

### Conseils pour la personnalisation :
* Change le nom des fichiers de scripts dans le texte (ex: utilise `exploit.js` au lieu de `solve.js`).
* Modifie les titres des sections si nécessaire.
* Assure-toi que les captures d'écran sont prises avec un angle ou une taille de fenêtre légèrement différente de la tienne pour plus de réalisme.
