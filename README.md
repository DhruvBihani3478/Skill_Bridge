# SkillBridge -- Peer-to-Peer Skill Exchange Platform

SkillBridge is a Java-based web application that supports peer-to-peer
learning. Users list the skills they can **TEACH** and the skills they
want to **LEARN**. The application compares these profiles to identify
potential learning partners and supports sending, viewing, accepting,
and rejecting exchange requests.

Developed as an academic web application using Java, Jakarta Servlets,
JSP, JDBC, and Oracle Database.

## Features

-   User registration, login, and logout.
-   BCrypt password hashing and verification.
-   Dashboard for account information and application navigation.
-   Add and delete skills classified as `TEACH` or `LEARN`.
-   Find partners whose `TEACH` skills match the current user's `LEARN`
    interests.
-   Send exchange requests and manage incoming and outgoing requests.
-   Accept or reject received requests; persist request status.
-   Password recovery using an expiring, one-time-use reset-token
    workflow.
-   Login-attempt protection: temporary restriction after five failed
    attempts for 15 minutes.
-   CSRF checks on selected authenticated POST operations.
-   Email notification integration through `EmailService`; actual
    delivery depends on mail configuration and the deployment
    environment.

## Technology Stack

  Technology           Purpose
  -------------------- -----------------------------------------
  Java                 Backend application logic
  Jakarta Servlets     HTTP request handling
  JSP                  Dynamic web pages
  HTML, CSS            User interface
  JDBC                 Java-to-Oracle connectivity
  Oracle Database      Relational data storage
  Apache Tomcat 10.1   Servlet container
  Maven                Dependency management and WAR packaging
  BCrypt               Password hashing
  Git and GitHub       Version control
  Render               Hosting platform used for the project

## Application Workflow

1.  A user registers or logs in.
2.  After authentication, the user reaches the dashboard.
3.  The user adds skills under `TEACH` and `LEARN`.
4.  SkillBridge compares the user's `LEARN` skills with other users'
    `TEACH` skills.
5.  The user sends an exchange request to a potential partner.
6.  The recipient views the request and accepts or rejects it.
7.  The request status is stored as `PENDING`, `ACCEPTED`, or
    `REJECTED`.

## Project Structure

This tree reflects the files shown in the project folder and report.
Generated build output such as `target/`, `bin/`, and WAR files should
generally not be committed.

``` text
Skill_Bridge/
├── pom.xml
└── src/
    ├── database/
    │   └── skillbridge.sql
    └── main/
        ├── java/
        │   └── com/
        │       └── skillbridge/
        │           ├── CsrfFilter.java
        │           ├── DashboardServlet.java
        │           ├── DBConnection.java
        │           ├── EmailService.java
        │           ├── ExchangeRequest.java
        │           ├── ExchangeRequestServlet.java
        │           ├── ForgotPasswordServlet.java
        │           ├── LoginServlet.java
        │           ├── LogoutServlet.java
        │           ├── PartnerServlet.java
        │           ├── RegisterServlet.java
        │           ├── RequestServlet.java
        │           ├── ResetPasswordServlet.java
        │           ├── Skill.java
        │           ├── SkillServlet.java
        │           ├── TestDBConnection.java
        │           └── User.java
        └── webapp/
            ├── css/
            ├── WEB-INF/
            ├── dashboard.jsp
            ├── forgot-password.jsp
            ├── index.html
            ├── login.html
            ├── partners.jsp
            ├── register.html
            ├── requests.jsp
            ├── reset-password.jsp
            └── skills.jsp
```

Keep this tree synchronized with the final repository. Remove any entry
that is not present in the submitted project.

## Database Design

The core Oracle schema supplied for the project contains four main
tables:

  -----------------------------------------------------------------------
  Table                   Purpose                 Primary key
  ----------------------- ----------------------- -----------------------
  `USERS`                 Registered user and     `USER_ID`
                          authentication details  

  `SKILLS`                Skill names and         `SKILL_ID`
                          descriptions            

  `USER_SKILLS`           User-to-skill mapping   `USER_SKILL_ID`
                          and `TEACH` / `LEARN`   
                          classification          

  `EXCHANGE_REQUESTS`     Request participants,   `REQUEST_ID`
                          offered/requested       
                          skills, and status      
  -----------------------------------------------------------------------

### Relationships

-   `USER_SKILLS.USER_ID` references `USERS.USER_ID`.
-   `USER_SKILLS.SKILL_ID` references `SKILLS.SKILL_ID`.
-   `EXCHANGE_REQUESTS.SENDER_ID` references `USERS.USER_ID`.
-   `EXCHANGE_REQUESTS.RECEIVER_ID` references `USERS.USER_ID`.
-   `EXCHANGE_REQUESTS.OFFERED_SKILL_ID` references `SKILLS.SKILL_ID`.
-   `EXCHANGE_REQUESTS.REQUESTED_SKILL_ID` references `SKILLS.SKILL_ID`.

The schema also defines uniqueness and check constraints, including
allowed skill types (`TEACH`, `LEARN`), request statuses (`PENDING`,
`ACCEPTED`, `REJECTED`), and a rule preventing a user from sending a
request to themselves.

### Database Setup

1.  Open Oracle Database using your Oracle account.
2.  Open `src/database/skillbridge.sql`.
3.  Review and execute the table-creation statements in the intended
    schema.
4.  Verify that the required tables and constraints were created.
5.  Configure the application's database connection.

**Schema note:** The four-table definition describes the core
application data. The project report also describes password-reset token
storage and login-attempt tracking. Before claiming a fresh database
setup is fully reproducible, check whether `skillbridge.sql` contains
any additional tables required by those features. The four core table
definitions alone do not document those additional storage structures.

## Configuration and Secrets

Database credentials must not be committed to GitHub. Configure the
Oracle connection using the mechanism expected by `DBConnection.java`.
The project report states that credentials are loaded separately from
source code; check `DBConnection.java` for the exact configuration
method and variable names.

Before pushing the repository:

-   Remove hard-coded database usernames and passwords.
-   Do not commit email passwords, API keys, reset tokens, or other
    secrets.
-   Do not upload real user data or database exports containing personal
    information.
-   Keep local secret/configuration files out of version control.

## Run Locally

### Prerequisites

-   A JDK compatible with the Java version configured in `pom.xml`.
-   Apache Maven.
-   Oracle Database access and the required schema.
-   Apache Tomcat 10.1.
-   The Oracle JDBC driver and other dependencies declared in `pom.xml`.

### Steps

1.  Clone the repository:

    ``` bash
    git clone https://github.com/<your-username>/<your-repository>.git
    cd Skill_Bridge
    ```

2.  Configure the Oracle database connection as described above.

3.  Execute `src/database/skillbridge.sql` in the intended Oracle
    schema.

4.  From the directory containing `pom.xml`, build the project:

    ``` bash
    mvn clean package
    ```

5.  After a successful build, locate the generated WAR file under
    `target/`.

6.  Deploy the WAR to Apache Tomcat 10.1, or use the deployment
    configuration for your environment.

7.  Start Tomcat and open the application using the deployed context
    path.

The exact JDK version, dependency versions, connection variable names,
WAR filename, and context path must match the final `pom.xml`,
`DBConnection.java`, and server configuration. Check those files rather
than assuming values.

## Security

-   Passwords are stored using BCrypt hashes.
-   Parameterised `PreparedStatement` queries are used for user-supplied
    database values.
-   Password-reset tokens are described as hashed, expiring, and
    single-use.
-   Five failed login attempts trigger a temporary 15-minute
    restriction.
-   CSRF checks protect selected authenticated POST operations.
-   Error handling should not expose stack traces, credentials, tokens,
    or other sensitive implementation details.

## Future Enhancements

-   Real-time chat between matched users.
-   User ratings and reviews.
-   Session scheduling and calendar integration.
-   More advanced partner recommendation logic.
-   Additional administrative features.

## Academic Project

-   **Project:** SkillBridge -- Peer-to-Peer Skill Exchange Platform
-   **Student:** Dhruv Bihani
-   **Institute:** Thapar Institute of Engineering & Technology
-   **Course:** UCS553 -- Enterprise Web Application

------------------------------------------------------------------------

Keep credentials and private configuration values outside the public
repository.
