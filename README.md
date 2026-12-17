# DevConnect

DevConnect is a Spring Boot project that provides APIs to manage developers and projects.

The main purpose of this project is to make it easier to store and manage developer information, their skills, and the projects they are involved in.

## Technologies Used

- Java
- Spring Boot
- Spring Data JPA
- PostgreSQL
- Maven
- REST APIs

## Project Features

### Developer Module
- Create a new developer.
- Get the list of all developers.
- Get developer details using their ID.
- Search developers based on their skills.
- Update developer information.

### Project Module
- Create and manage projects.
- Get project details.
- Get projects associated with a developer.

## Project Structure

The project is organised into different packages:

- **controller** – Handles incoming API requests.
- **service** – Contains the application logic.
- **repository** – Communicates with the database.
- **model** – Contains the entity classes.
- **dto** – Contains request and response objects.

## Database

This project uses PostgreSQL to store developer and project information.

The database connection details are configured in `application.properties`.

For security, the database password is read from an environment variable called `DB_PASSWORD`.

## How to Run the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/hamsinivmothkur-stack/Devconnect.git
   ```

2. Open the project folder:

   ```bash
   cd Devconnect
   ```

3. Set your database password as an environment variable.

   **Windows PowerShell:**

   ```powershell
   $env:DB_PASSWORD="your_database_password"
   ```

4. Make sure PostgreSQL is running and the database is configured.

5. Start the Spring Boot application:

   ```powershell
   .\mvnw.cmd spring-boot:run
   ```

6. The application runs at:

   `http://localhost:8080`

## Author

Hamsini V. Mothkur
