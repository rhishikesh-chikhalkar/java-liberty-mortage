# Liberty-Mortage Java Project

'Liberty Mortage' has been designed to streamline and bring online the back-office activities of banking and finance companies offering various types of loans.

## Technologies Used

- **Java 17**
- **Maven**
- **Servlet/JSP (WAR packaging)**

## CI/CD and Deployment

This project uses **GitHub Actions** for automated deployment to an Ubuntu VM.

- `.github/workflows/deploy.yml`: Automatically builds the Maven project (`mvn clean package`) and restarts the application via `systemd` when changes are pushed to `main`.
- `.github/workflows/create-app.yml`: Initial VM provisioning workflow that sets up the required environment (Java 17, Maven, Nginx) and registers the application as a `systemd` service.

The server operates behind an **Nginx** reverse proxy using the domain `liberty-mortage-java.rceus.duckdns.org` on port `8080`.

## Building Locally

To build the project locally, ensure you have Java 17 and Maven installed, then run:

```bash
cd application-source
mvn clean package
```

This will output a `Liberty-Mortage.war` file in the `application-source/target/` directory, which can be deployed to any standard Java application server like Tomcat.

## Running Locally

To run the application locally using Maven's embedded Tomcat 7 plugin:

```bash
cd application-source
mvn tomcat7:run -Dmaven.tomcat.port=8080
```
