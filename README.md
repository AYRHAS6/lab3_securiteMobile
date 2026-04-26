# Observation du trafic HTTP(S) Android avec Burp Suite
 
##  Vue d'ensemble
 
Ce guide détaille la configuration complète de Burp Suite pour intercepter et analyser le trafic HTTP/HTTPS d'une application Android, en utilisant l'application "InsecureBankv2" comme exemple.
 
##  Prérequis
 
- Burp Suite Community Edition (ou Professional)
- Émulateur Android (Android Studio) ou appareil physique rooté
- Application Android cible (InsecureBankv2)
- Android SDK Platform Tools (ADB)
 
##  Configuration
 
### 1. Installation du certificat Burp Suite
 
#### 1.1 Export du certificat depuis Burp Suite
 
1. Ouvrir Burp Suite
2. Naviguer vers **Proxy** → **Options**
3. Section **Proxy Listeners** → Cliquer sur **Import / Export CA Certificate**
4. Sélectionner **Certificate in DER format**
5. Sauvegarder le fichier (ex: `burp-cert.der`)
 
#### 1.2 Conversion du certificat
 
```bash
# Convertir le certificat DER en PEM
openssl x509 -inform DER -in burp-cert.der -out burp-cert.pem
 
# Obtenir le hash du certificat
openssl x509 -inform PEM -subject_hash_old -in burp-cert.pem | head -1
 
# Renommer le certificat avec le hash (ex: 9a5ba575.0)
cp burp-cert.pem 9a5ba575.0
```
 
#### 1.3 Installation sur Android (Certificat système)
 
```bash
# Redémarrer ADB en root
adb root
 
# Remonter la partition système en lecture/écriture
adb shell mount -o rw,remount /system
 
# Copier le certificat
adb push 9a5ba575.0 /system/etc/security/cacerts/
 
# Définir les permissions
adb shell chmod 644 /system/etc/security/cacerts/9a5ba575.0
 
# Redémarrer l'appareil
adb reboot
```
<img width="366" height="615" alt="1" src="https://github.com/user-attachments/assets/bb74b892-2cc2-4cb0-87fc-372cee3ebeee" />

 
### 2. Configuration du proxy sur Android
 
#### 2.1 Trouver l'adresse IP de votre machine
 
```bash
# Linux/macOS
ifconfig | grep "inet "
 
# Windows
ipconfig
```
 
#### 2.2 Configuration WiFi Android
 
1. **Paramètres** → **Wi-Fi**
2. Appui long sur le réseau connecté → **Modifier le réseau**
3. **Options avancées** → **Proxy** → **Manuel**
4. Configurer :
   - **Nom d'hôte du proxy** : `10.0.2.2` (émulateur) ou IP de votre machine
   - **Port du proxy** : `8081` (ou le port configuré dans Burp)
 
### 3. Configuration de Burp Suite

<img width="1458" height="382" alt="5" src="https://github.com/user-attachments/assets/f54d07b1-ce1c-4b6b-adff-bc95ffde6714" />

 
#### 3.1 Proxy Listener
 
1. **Proxy** → **Options** → **Proxy Listeners**
2. **Add** → Configurer :
   - **Bind to port** : `8081`
   - **Bind to address** : `All interfaces` ou adresse IP spécifique
 
#### 3.2 Interception
 
1. **Proxy** → **Intercept** → Vérifier que **Intercept is on**
2. Le bouton **Forward** permet de laisser passer les requêtes
3. Le bouton **Drop** permet de bloquer les requêtes
 
##  Résultats observés
 
### Certificats système installés
 
**Root Certificate Manager** affiche :
- **PortSwagger CA** : Certificat utilisateur installé
- Liste complète des certificats racine système (ACCV, Actalis, AffirmTrust, Amazon, etc.)
 
### Credentials de confiance
 
- **Onglet System** : Certificats système
- **Onglet User** : Certificats utilisateur (PortSwagger CA visible)

 <img width="330" height="323" alt="2" src="https://github.com/user-attachments/assets/d985e59e-425f-40f1-a33d-a94dc8796dbe" />

### Interception du trafic

 
**Requête POST interceptée** :
 
```http
POST /login HTTP/1.1
Content-Length: 25
Content-Type: application/x-www-form-urlencoded
Host: 10.0.2.2:8081
Connection: keep-alive
User-Agent: Apache-HttpClient/UNAVAILABLE (java 1.4)
 
username=GGGG&password=JJ
```
 <img width="1600" height="818" alt="3" src="https://github.com/user-attachments/assets/4c128719-a2b6-43d3-ac6c-d19a0901f8b1" />

**Détails** :
- URL : `http://10.0.2.2:8081/login`
- Méthode : POST
- Application : InsecureBankv2
- Credentials capturés : `username=GGGG`, `password=JJ`
 
### Historique HTTP
 
**Requêtes observées** :

<img width="915" height="304" alt="4" src="https://github.com/user-attachments/assets/fd7eba16-e555-4dfc-9544-920d4ee1e7ec" />

 
| Host | Method | URL | Status | MIME type |
|------|--------|-----|--------|-----------|
| http://clients2.google.com | GET | /time/current?cup2key=9:Lax1ha... | 200 | JSON |
| https://www.google.com | POST | /gen_204?atyp=i&ei=eyTIafXCNI... | 204 | HTML |
| https://beacons.gcp.gvt2.com | POST | /domainreliability/upload | 200/307 | script |
 
**Patterns identifiés** :
- Requêtes vers `clients2.google.com`
- Requêtes vers `beacons.gcp.gvt2.com`
- Mix de trafic HTTP/HTTPS
 
## 🔍 Analyse de sécurité
 
### Vulnérabilités identifiées
 
#### 1. Transmission en clair des credentials
- Username et password envoyés en HTTP non chiffré
- Pas d'utilisation de HTTPS pour l'authentification
 
#### 2. Absence de certificate pinning
- L'application accepte le certificat Burp Suite injecté
- Aucune validation stricte du certificat serveur
 
#### 3. Données sensibles non protégées
- Les credentials sont visibles en texte clair dans Burp Suite
- Pas de chiffrement côté client
 
##  Recommandations
 
### Pour les développeurs
 
#### 1. Utiliser HTTPS obligatoirement
 
```java
// Forcer HTTPS
URL url = new URL("https://api.example.com/login");
HttpsURLConnection connection = (HttpsURLConnection) url.openConnection();
```
 
#### 2. Implémenter Certificate Pinning
 
```java
// OkHttp certificate pinning
CertificatePinner certificatePinner = new CertificatePinner.Builder()
    .add("api.example.com", "sha256/AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=")
    .build();
 
OkHttpClient client = new OkHttpClient.Builder()
    .certificatePinner(certificatePinner)
    .build();
```
 
#### 3. Chiffrer les données sensibles
 
```java
// Utiliser Android Keystore
KeyStore keyStore = KeyStore.getInstance("AndroidKeyStore");
keyStore.load(null);
 
// Hacher les mots de passe avant transmission
MessageDigest digest = MessageDigest.getInstance("SHA-256");
byte[] hash = digest.digest(password.getBytes(StandardCharsets.UTF_8));
```
 
#### 4. Ajouter des protections réseau
 
```xml
<!-- res/xml/network_security_config.xml -->
<network-security-config>
    <domain-config cleartextTrafficPermitted="false">
        <domain includeSubdomains="true">api.example.com</domain>
        <pin-set expiration="2027-01-01">
            <pin digest="SHA-256">base64==</pin>
            <pin digest="SHA-256">backup-base64==</pin>
        </pin-set>
    </domain-config>
</network-security-config>
```
 
```xml
<!-- AndroidManifest.xml -->
<application
    android:networkSecurityConfig="@xml/network_security_config"
    ...>
</application>
```
 
### Pour les testeurs de sécurité
 
- [ ] Vérifier systématiquement le certificate pinning
- [ ] Analyser toutes les requêtes API
- [ ] Identifier les endpoints sensibles
- [ ] Documenter les flux de données sensibles
- [ ] Tester les mécanismes d'authentification
- [ ] Valider le chiffrement des communications
 
##  Méthodologie de test
 
### Étape 1 : Préparation
1. Installer et configurer Burp Suite
2. Configurer l'émulateur/appareil Android
3. Installer le certificat CA de Burp
 
### Étape 2 : Interception
1. Activer le proxy sur l'appareil
2. Lancer l'application cible
3. Observer le trafic dans Burp Suite
 
### Étape 3 : Analyse
1. Identifier les requêtes sensibles
2. Vérifier les mécanismes de sécurité
3. Documenter les vulnérabilités
 
### Étape 4 : Reporting
1. Classifier les vulnérabilités par criticité
2. Proposer des correctifs
3. Rédiger le rapport final
 

 
##  Dépannage
 
### Le certificat n'est pas reconnu
- Vérifier que le certificat est au format correct (.0)
- Vérifier les permissions (644)
- Redémarrer l'appareil après installation
 
### Burp Suite n'intercepte pas le trafic
- Vérifier la configuration du proxy (IP et port)
- Vérifier que "Intercept is on" est activé
- Vérifier les paramètres du listener (All interfaces)
 
### L'application ne se connecte pas
- Désactiver temporairement le certificate pinning
- Vérifier les logs ADB : `adb logcat | grep -i ssl`
- Tester avec une application simple d'abord
 
##  Notes importantes
 
> ** Avertissement** : Ce setup est destiné à des fins éducatives et de test de sécurité uniquement.
 
- Toujours obtenir une autorisation écrite avant de tester une application
- InsecureBankv2 est une application volontairement vulnérable pour l'apprentissage
- Ne jamais utiliser ces techniques sur des applications en production sans autorisation
- Respecter les lois locales sur la sécurité informatique
 

---
 
**Date** : Avril 2026  
**Version** : 1.0  
**Auteur** : Aya Isedrhas
**Dernière mise à jour** : 26 avril 2026
