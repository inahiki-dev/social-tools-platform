# Social Tools Platform

A full-stack platform of social tools for personal hobbies and recreation.
Designed for video bloggers, streamers, and regular users to manage content calendars, moderation workflows, and community interactions.

---

## 🚀 Features

* 🔐 Authentication (username/password + OAuth planned)
* 👤 User profile management
* 📅 Personal and shared calendars
* 🎥 Content management (video links, previews, metadata)
* 🛡 Moderation system (roles, permissions, invites)
* 💡 Content suggestions workflow
* 🔔 Notification system

---

## 🛠 Tech Stack

### Backend

* Java 21 (Amazon Corretto)
* Spring Boot 4
* Spring Security
* Spring Data JPA
* Flyway (database migrations)

### Frontend

* Thymeleaf
* HTML / CSS / JavaScript
* AJAX

### Database

* MariaDB

### Build Tool

* Gradle 8

---

## ⚙️ Getting Started

### 1. Clone repository

```bash
git clone https://github.com/inahiki-dev/social-tools-platform.git
cd social-tools-platform
```

### 2. Configure environment

Create a local configuration file:

```yaml
application-local.yml
```

Example:

```yaml
spring:
  datasource:
    url: jdbc:mariadb://localhost:3306/social_db
    username: your_user
    password: your_password
```

---

### 3. Run the application

#### IntelliJ IDEA (recommended)

Add VM option:

```bash
-Dspring.profiles.active=local
```

#### Or via terminal:

```bash
./gradlew bootRun --args='--spring.profiles.active=local'
```

---

## 🧠 Architecture

The project follows a **feature-based structure**:

```
auth/
user/
profile/
calendar/
content/
moderation/
suggestion/
notification/
common/
```

---

## 🗄 Database

* Relational database design (MariaDB)
* Managed via Flyway migrations
* Entities include:

    * User
    * Calendar
    * Content
    * Suggestion
    * Moderator
    * Notification

---

## 📌 Roadmap

* [x] Base project setup
* [ ] User system
* [ ] Authentication (JWT)
* [ ] OAuth integration
* [ ] Calendar management
* [ ] Moderation system
* [ ] Notifications
* [ ] Docker support
* [ ] CI/CD

---

## 📷 Screenshots

*(Coming soon)*

---

## 📡 API Documentation

*(Planned: Swagger / OpenAPI)*

---

## 👤 Author

**Inahiki**
