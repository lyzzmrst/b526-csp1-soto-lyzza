# 🎵 Recording Studio Management System

A Java-based console application for managing recording studio music records, including artists, albums, songs, and playlists. The system provides user authentication, role-based access, and database management using MySQL and JDBC.

🔗 **GitHub Repository:** [b526-csp1-soto-lyzza](https://github.com/lyzzmrst/b526-csp1-soto-lyzza)

---

## 📌 Project Overview

The Recording Studio Management System is a console-based application developed using Java and Object-Oriented Programming (OOP) principles.

It allows users to manage music-related records efficiently while providing administrators with additional management capabilities.

The application follows a layered architecture to separate user interaction, business logic, and database operations, making the code more organized, maintainable, and reusable.

## ✨ Features

### User Management
- User registration
- User login and authentication
- Role-based access control (USER and ADMIN)
- Password hashing using BCrypt

### Artist Management
- Add new artists
- View artist records
- Update artist information
- Delete artist records

### Album Management
- Add albums
- View album records
- Update album information
- Delete albums

### Song Management
- Add songs
- View song records
- Update song information
- Archive songs
- Restore archived songs
- Search song records

### Playlist Management
- Create and manage playlists
- View playlists
- Update playlist information
- Delete playlists
- Add songs to playlists
- Remove songs from playlists
- Search playlists
- Archive and restore playlists
- Manage playlist ownership

### Database Management
- MySQL database integration
- JDBC-based database operations
- PreparedStatement for SQL queries
- Relational database structure with foreign key constraints

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java 17 | Application development |
| Maven | Dependency management and build tool |
| MySQL | Relational database |
| JDBC | Database connectivity |
| BCrypt | Password hashing |
| XAMPP | Local MySQL database environment |
| IntelliJ IDEA | Development environment |
| Git & GitHub | Version control and collaboration |

## 🏗️ System Architecture

The project follows a three-layer architecture:

```text
┌─────────────────────────────┐
│          VIEW LAYER        │
│  Console User Interaction  │
│  Login, Menus, Input/Output│
└──────────────┬──────────────┘
               │
┌──────────────▼──────────────┐
│         SERVICE LAYER      │
│  Business Logic & Rules    │
│  Validation & Processing   │
└──────────────┬──────────────┘
               │
┌──────────────▼──────────────┐
│       REPOSITORY LAYER     │
│  JDBC Database Operations  │
│  CRUD & SQL Queries        │
└──────────────┬──────────────┘
               │
┌──────────────▼──────────────┐
│         MYSQL DATABASE     │
│  Persistent Data Storage   │
└─────────────────────────────┘
```

### Architecture Description

- **View Layer:** Handles console menus, user input, and application output.
- **Service Layer:** Contains business logic, validations, and application rules.
- **Repository Layer:** Handles database operations using JDBC.
- **Database Layer:** Stores users, artists, albums, songs, and playlists.

## 📂 Project Structure

```text
recordingapp/
├── src/
│   └── main/
│       └── java/
│           └── com/
│               └── joysistvi/
│                   └── recordingapp/
│                       ├── cliview/
│                       │   ├── AlbumView.java
│                       │   ├── ArtistView.java
│                       │   ├── PlaylistView.java
│                       │   ├── SongView.java
│                       │   └── UserView.java
│                       ├── config/
│                       │   └── DbConnection.java
│                       ├── model/
│                       │   ├── Album.java
│                       │   ├── Artist.java
│                       │   ├── Playlist.java
│                       │   ├── Song.java
│                       │   └── User.java
│                       ├── repository/
│                       │   ├── AlbumRepository.java
│                       │   ├── AlbumRepositoryImpl.java
│                       │   ├── ArtistRepository.java
│                       │   ├── ArtistRepositoryImpl.java
│                       │   ├── PlaylistRepository.java
│                       │   ├── PlaylistRepositoryImpl.java
│                       │   ├── SongRepository.java
│                       │   ├── SongRepositoryImpl.java
│                       │   ├── UserRepository.java
│                       │   └── UserRepositoryImpl.java
│                       ├── service/
│                       │   ├── AlbumService.java
│                       │   ├── AlbumServiceImpl.java
│                       │   ├── ArtistService.java
│                       │   ├── ArtistServiceImpl.java
│                       │   ├── PlaylistService.java
│                       │   ├── PlaylistServiceImpl.java
│                       │   ├── SongService.java
│                       │   ├── SongServiceImpl.java
│                       │   ├── UserService.java
│                       │   └── UserServiceImpl.java
│                       └── App.java
├── database/
│   └── recording_studio_db.sql
├── pom.xml
└── README.md
```

## 🗄️ Database

The application uses MySQL as its database management system.

### Database Name

`recording_studio_db`

### Main Tables

| Table | Description |
|---|---|
| users | Stores user accounts and roles |
| artists | Stores artist information |
| albums | Stores album records |
| songs | Stores song information |
| playlists | Stores user playlists |
| playlist_songs | Manages songs associated with playlists |

The database uses primary keys, foreign keys, and unique constraints to maintain data integrity and relationships between records.

## 🚀 Getting Started

### Prerequisites

Make sure the following are installed:

- Java Development Kit (JDK) 17
- IntelliJ IDEA or another Java IDE
- Maven
- XAMPP or a local MySQL server
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/lyzzmrst/b526-csp1-soto-lyzza.git
```

Navigate to the project directory:

```bash
cd b526-csp1-soto-lyzza
```

### 2. Set Up the Database

1. Open XAMPP Control Panel.
2. Start Apache and MySQL.
3. Open phpMyAdmin at http://localhost/phpmyadmin.
4. Import the SQL file located in the project's `database` directory.
5. Make sure the database is named `recording_studio_db`.

### 3. Configure Database Connection

Open the `DbConnection.java` file and verify the database connection settings.

Example:

```java
private static final String URL =
        "jdbc:mysql://localhost:3306/recording_studio_db";

private static final String USER = "root";

private static final String PASSWORD = "";
```

Update the username and password based on your local MySQL configuration.

### 4. Build the Project

Open the project in IntelliJ IDEA and allow Maven to download the required dependencies.

Or run:

```bash
mvn clean install
```

### 5. Run the Application

Run the `App.java` main class from your IDE.

The application will display the console menu and allow users to log in or register.

## 🔐 User Roles

### USER
- Access user menus
- Manage personal playlists
- Add songs to playlists
- Remove songs from playlists
- Browse music records

### ADMIN
- Manage artists
- Manage albums
- Manage songs
- Manage users
- Manage playlists
- Perform administrative operations

## 🎯 Project Objectives

- Develop a functional Java console application.
- Apply Object-Oriented Programming principles.
- Implement CRUD operations using JDBC.
- Practice layered architecture and separation of concerns.
- Implement user authentication and role-based access.
- Manage relational data using MySQL.
- Improve code organization, validation, and maintainability.

## 👥 Contributors

**Project Developer:** Lyzza Marie Soto


