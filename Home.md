Welcome to the amcloud-invitation wiki!
# Documentation Complète — amcloud-invitation

Ce document décrit l’architecture, la structure, la configuration et les bonnes pratiques pour le service **amcloud-invitation** de la plateforme amcloud-platform, ainsi que la prise en compte d’un dossier **frontend** à venir.

---

## 1. Présentation générale

`amcloud-invitation` est un microservice Java Spring Boot dédié à la gestion du cycle de vie des invitations sur la plateforme amcloud.  
Il permet la création, l’envoi, le suivi et la validation d’invitations (par email, SMS, etc.) pour les utilisateurs, partenaires ou autres entités.

Le projet prévoit également un **frontend** (ex : React, Angular, Vue…) dans un dossier dédié, offrant une interface web pour la gestion et le suivi des invitations.

---

## 2. Structure du projet

```
amcloud-invitation/
├── backend/
│   ├── .mvn/wrapper/
│   │   └── maven-wrapper.properties
│   ├── src/
│   │   ├── main/java/cm/amcloud/platform/invitation/
│   │   │   ├── config/
│   │   │   │   ├── InvitationConfig.java
│   │   │   │   └── SecurityConfig.java
│   │   │   ├── controller/
│   │   │   │   └── InvitationController.java
│   │   │   ├── dto/
│   │   │   │   └── InvitationDTO.java
│   │   │   ├── model/
│   │   │   │   └── Invitation.java
│   │   │   ├── repository/
│   │   │   │   └── InvitationRepository.java
│   │   │   ├── service/
│   │   │   │   └── InvitationService.java
│   │   │   ├── integration/
│   │   │   │   └── EmailSender.java
│   │   │   │   └── SmsSender.java
│   │   │   └── InvitationApplication.java
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── application.yml
│   │       ├── data.sql
│   │       └── schema.sql
│   └── test/
│       └── java/cm/amcloud/platform/invitation/
│           └── InvitationApplicationTests.java
├── frontend/   
│  
└── README.md
```

---

## 3. Description des principaux dossiers/fichiers

- **backend/** : Service Spring Boot pour la gestion des invitations.
- **frontend/** : Dossier prévu pour l’application web de gestion/consultation des invitations.
- **config/** : Configuration globale et sécurité.
- **controller/** : Endpoints REST pour créer, envoyer et suivre les invitations.
- **dto/** : Objets de transfert pour les échanges API.
- **model/** : Entité de persistance Invitation.
- **repository/** : Interface Spring Data JPA pour l’accès aux invitations.
- **service/** : Logique métier (création, envoi, suivi, validation…).
- **integration/** : Connecteurs pour l’envoi effectif (email, SMS, etc.).
- **resources/** : Fichiers de configuration Spring Boot, schéma et données SQL.
- **InvitationApplication.java** : Point d’entrée du backend.

---

## 4. Lancement local du Backend

1. **Base de données**
   ```bash
   docker run --name amcloud-invitation-postgres -e POSTGRES_DB=amcloud-invitation -e POSTGRES_USER=admin -e POSTGRES_PASSWORD=admin -p 5436:5432 -d postgres:15
   ```

2. **Configurer le backend**
   - Modifier `application.properties` ou `application.yml` selon l’environnement (connexion DB, SMTP, etc.).

3. **Compiler et démarrer**
   ```bash
   cd backend
   mvn clean install
   mvn spring-boot:run
   ```
   - L’API est accessible sur [http://localhost:8086](http://localhost:8085) par défaut.
   Note: l'API est variable

---

## 5. Points clés et sécurité

- **API REST sécurisée** (JWT recommandé pour l’accès aux endpoints)
- **Gestion multi-canal** : email, SMS (via `integration/`)
- **Suivi d’état des invitations** (envoyée, acceptée, expirée...)
- **Configuration des providers** (SMTP, SMS gateway, etc.) dans `application.yml`

---

## 6. Exemples d’API

**Créer et envoyer une invitation**
```http
POST /api/invitations
Authorization: Bearer <JWT>
Content-Type: application/json

{
  "recipient": "invite@example.com",
  "channel": "EMAIL",
  "message": "Vous êtes invité à rejoindre la plateforme.",
  "expirationDate": "2025-06-15T23:59:59"
}
```

**Valider une invitation**
```http
POST /api/invitations/validate
Content-Type: application/json

{
  "token": "abcdef123456"
}
```

**Lister les invitations**
```http
GET /api/invitations?status=sent
Authorization: Bearer <JWT>
```

---

## 7. Lancement des tests backend

```bash
mvn test
```

---

## 10. Bonnes pratiques

- Factorisez les canaux d’envoi dans `integration/` pour ajouter facilement de nouveaux moyens d’invitation.
- Testez et documentez chaque nouvel endpoint.
- Séparez bien logique métier et intégration technique.
- Utilisez les variables d’environnement pour toute information sensible.

---

## 11. Ressources complémentaires

- [Guide de Démarrage Rapide](https://github.com/Project-In3-Uds/amcloud-platform/wiki/Guide-de-D%C3%A9marrage-Rapide)
- [Architecture générale plateforme](https://github.com/Project-In3-Uds/amcloud-platform/wiki/Architecture-G%C3%A9n%C3%A9rale)
- [Spring Boot](https://spring.io/projects/spring-boot)

---

_N’hésitez pas à enrichir cette documentation ou à ajouter des instructions spécifiques dès la création du frontend._