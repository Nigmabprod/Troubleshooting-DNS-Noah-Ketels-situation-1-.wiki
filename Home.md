# Troubleshooting DNS (situation 1)

**Auteur : Noah Ketels**
**Date : 25 novembre 2025**
**Usage d’IAG : uniquement pour la rédaction du rapport**

---

## 1. Bug Report

### Retour utilisateurs

Le poste **Direction** signale un problème de navigation Web :

* Le **DHCP fonctionne** (adresse IP correctement attribuée).
* Le **ping vers 8.8.8.8** fonctionne.
* Le **ping vers [www.google.com]** échoue systématiquement.

<img width="1311" height="486" alt="Capture d’écran 2025-11-25 161817" src="https://github.com/user-attachments/assets/a6b683e8-b945-432c-a88a-4f8600caa790" />

Le dernier changement effectué concernait la configuration du **serveur DNS résolveur**.

### Reproduction du bug

Pour reproduire le problème sur la topologie GNS3 :

1. Démarrer la VM GNS3 avec accès Internet.
2. Lancer les deux postes clients, le serveur DHCP et le résolveur DNS.
3. Sur le résolveur DNS, exécuter :

   ```bash
   named -g
   ```
4. Depuis le poste **Direction**, exécuter :

   ```bash
   ping www.google.com
   ```

   → **Échec : erreur de résolution DNS.**

La capture Wireshark ci-dessous (fournie) illustre que **toutes les requêtes DNS retournent “Refused”** :

![Wireshark](attachment:/mnt/data/Capture d’écran 2025-11-25 161817.png)

---

## 2. Collecte des symptômes

### 2.1. Connectivité réseau (Layer 3)

Vérification via un ping vers un hôte public :

```bash
ping 8.8.8.8
```

**Résultat :** réponse ICMP correcte → la connectivité IP est fonctionnelle.
Le réseau n’est donc pas en cause.

---

### 2.2. Couche Transport (Layer 4)

Le DHCP étant fonctionnel et le poste recevant correctement son adresse IP, la couche transport n’est pas suspectée ici.
Les tests ICMP montrent également que le transport vers l’extérieur fonctionne.

---

### 2.3. Couche Applicative (Layer 7)

L’échec du ping vers un nom de domaine implique un **problème DNS**.

Examinons le message d’erreur :

```bash
ping www.google.com
Temporary failure in name resolution
```

### 2.3.1. Vérification du résolveur DNS

Depuis le client Direction :

```bash
dig @192.168.0.2 www.google.com
```

Dans notre cas, au début du troubleshooting, **aucune réponse valide n’était reçue**.
La capture Wireshark confirme que le serveur renvoyait **REFUSED**.

![Refused](attachment:/mnt/data/Capture d’écran 2025-11-25 161817.png)

---

### 2.3.2. Suspicion sur la configuration du résolveur

En investiguant le fichier **/etc/bind/named.conf**, on constate que la directive suivante était incorrecte :

```bash
allow-recursion { 192.168.1.0/24; };
```

Or, le réseau utilisé dans la topologie est **192.168.0.0/24**.
→ Le résolveur ne considérait donc **aucun client comme autorisé** à effectuer des requêtes récursives.

La capture ci-dessous montre la correction :

![named.conf](attachment:/mnt/data/Capture d’écran 2025-11-25 163041.png)

Après modification :

```bash
allow-recursion { 192.168.0.0/24; 127.0.0.1; };
```

Le résolveur autorise enfin les clients internes à poser des requêtes.

---

## 3. Identification et description du problème

### Résumé des observations :

* **La connectivité IP fonctionne** (ping 8.8.8.8 OK).
* **DHCP fonctionne** correctement.
* **DNS échoue** et les requêtes DNS reçoivent la réponse **REFUSED**.
* Dans le fichier `named.conf`, l’IP autorisée pour la récursion est **192.168.1.0/24**, ce qui ne correspond pas au réseau utilisé (192.168.0.0/24).

### **Conclusion :**

Le résolveur BIND refusait toutes les requêtes DNS provenant des clients, car **leur plage d’adresses n’était pas autorisée dans `allow-recursion`**.

---

## 4. Proposition de solution

### Étapes correctives

1. Modification du fichier `/etc/bind/named.conf` :

   ```bash
   allow-recursion { 192.168.0.0/24; 127.0.0.1; };
   ```
2. Redémarrage du service :

   ```bash
   systemctl restart named
   ```
3. Nouveau test de résolution depuis le poste Direction :

```bash
ping [www.google.com](http://www.google.com/)
```

Résultat après correction :

![Ping OK](attachment:/mnt/data/Capture d’écran 2025-11-25 162825.png)

Le nom de domaine **[www.google.com](http://www.google.com)** est désormais résolu et les paquets ICMP atteignent leur destination.

### Re-test DNS

```bash
dig www.google.com
```

→ Réponse valide, temps de propagation normal.

### Re-test ICMP

```bash
ping www.google.com
```

→ **Succès :** le ping fonctionne, preuve que la résolution DNS est corrigée.

Conclusion :

Le dysfonctionnement provenait d’une **erreur de configuration dans BIND** :
la directive `allow-recursion` ne contenait pas la plage réseau correcte.

Après mise à jour du fichier et redémarrage du service, la navigation Web fonctionne à nouveau et la résolution DNS est pleinement opérationnelle.
