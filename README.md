# Job Portal Web Application

A web application that connects job seekers (students) and employers. This project is built using Spring Boot and provides a full-stack job portal experience.

## Tech Stack

*   **Java Version:** 17
*   **Framework:** Spring Boot 3.2.3
*   **Web Framework:** Spring Web MVC
*   **Templating Engine:** Thymeleaf (with Spring Security integration)
*   **Database Access:** Spring Data JPA
*   **Security:** Spring Security
*   **Database:** MySQL
*   **Boilerplate reduction:** Lombok

## Prerequisites

*   Java Development Kit (JDK) 17
*   Maven
*   MySQL Server

## Setup and Configuration

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd milestone_poj2
    ```
2.  **Database Configuration:**
    Ensure you have a MySQL server running. Update the `src/main/resources/application.properties` file with your database credentials.
    ```properties
    spring.datasource.url=jdbc:mysql://localhost:3306/job_portal
    spring.datasource.username=your_username
    spring.datasource.password=your_password
    ```
3.  **Build the application:**
    ```bash
    mvn clean install
    ```

## Running the Application

You can run the application directly using Maven:

```bash
mvn spring-boot:run
```

The application will start on the default port (usually `8080`). You can access it at `http://localhost:8080` in your web browser.

## Features

*   **Job Seekers (Students):** Create profiles, search for jobs, and apply to job postings.
*   **Employers:** Create company profiles, post job openings, and review job applications.
*   **Security:** Role-based access control leveraging Spring Security.
