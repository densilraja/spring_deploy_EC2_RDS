# Spring Boot Store on AWS EC2 with Amazon RDS

A small Spring Boot and Thymeleaf web store, deployed to an AWS EC2 instance and backed by a
managed MySQL database on Amazon RDS instead of a database installed on the server.

Users can sign up, log in and browse products. An admin can add products with an image,
list and delete products, and list and delete users.

<!-- TODO(Densil): add a screenshot of the home page and, if you have one, an architecture diagram (EC2, RDS, security groups). -->

## Tech stack

| Layer | Technology |
| --- | --- |
| Language | Java 17 |
| Framework | Spring Boot 3.3 (Web, Data JPA, DevTools) |
| Views | Thymeleaf |
| Database | MySQL on Amazon RDS (any MySQL works locally) |
| Build | Maven (wrapper included) |
| Hosting | AWS EC2 (app), Amazon RDS (database), region ap-south-1 |
| Other | Lombok |

## Features

- Sign-up and login pages for customers
- Home page that lists every product with its image, description and price
- Admin dashboard to add a product with an image upload (up to 5 MB), view and delete products
- Admin user list with delete
- Product images stored in the database as BLOBs and shown as Base64 in the pages
- Tables created automatically by Hibernate (`ddl-auto=update`)

## Architecture

```mermaid
flowchart LR
    U[Browser] -- HTTP :8085 --> EC2[EC2 instance<br/>Spring Boot jar]
    EC2 -- JDBC :3306 --> RDS[(Amazon RDS<br/>MySQL)]
```

The app and the database run in the same AWS region. The RDS security group only needs to
accept MySQL traffic (port 3306) from the EC2 instance's security group.

## Project structure

```
src/main/java/com/sak
├── SpringSignupApplication.java   # entry point
├── controller
│   ├── HomeController.java        # /, /signup, /login
│   └── AdminController.java       # /admin/** pages
├── dto/ProductDto.java            # product data sent to the views (image as Base64)
├── entity                         # User, Product (JPA entities)
├── repository                     # Spring Data JPA repositories
└── service                        # UserService, ProductService and implementations
src/main/resources
├── application.properties
└── templates                      # Thymeleaf pages
```

## Routes

| Method and path | What it does |
| --- | --- |
| `GET /` | Home page with all products |
| `GET /signup`, `POST /signup` | Sign-up form and create a user |
| `GET /login`, `POST /login` | Login form; users go to their dashboard, the admin to `/admin/admin_dash` |
| `GET /admin/admin_dash` | Admin dashboard |
| `GET /admin/add_product`, `POST /admin/add_product` | Add a product with an image |
| `GET /admin/get_product` | List products |
| `POST /admin/delete_product/{id}` | Delete a product |
| `GET /admin/user_list` | List users |
| `POST /admin/delete_user/{id}` | Delete a user |

## Configuration

The database connection is read from environment variables:

| Variable | Example |
| --- | --- |
| `DB_URL` | `jdbc:mysql://<your-rds-endpoint>:3306/myapplication?createDatabaseIfNotExist=true` |
| `DB_USERNAME` | your database user |
| `DB_PASSWORD` | your database password |

The app listens on port **8085**.

## Run locally

Requirements: JDK 17 and a MySQL server.

```bash
git clone https://github.com/densilraja/spring_deploy_EC2_RDS.git
cd spring_deploy_EC2_RDS

export DB_URL="jdbc:mysql://localhost:3306/myapplication?createDatabaseIfNotExist=true"
export DB_USERNAME="root"
export DB_PASSWORD="<your-password>"

./mvnw spring-boot:run
```

Open http://localhost:8085.

## Deploy to AWS (EC2 + RDS)

1. **Create the database.** In RDS, create a MySQL instance in the same region and VPC as
   your EC2 instance. Note its endpoint, master user and password.
2. **Launch the server.** Start an EC2 instance (for example Amazon Linux or Ubuntu) and
   install Java 17.
3. **Open the network.**
   - EC2 security group: allow inbound TCP 8085 (and SSH 22 from your own IP).
   - RDS security group: allow inbound TCP 3306 from the EC2 security group only.
4. **Build the jar** on your machine or on the server:
   ```bash
   ./mvnw clean package -DskipTests
   ```
   and copy `target/spring_app_sak-0.0.1-SNAPSHOT.jar` to the instance.
5. **Run it** on the instance with the RDS details as environment variables:
   ```bash
   export DB_URL="jdbc:mysql://<rds-endpoint>:3306/myapplication?createDatabaseIfNotExist=true"
   export DB_USERNAME="<rds-user>"
   export DB_PASSWORD="<rds-password>"
   nohup java -jar spring_app_sak-0.0.1-SNAPSHOT.jar > app.log 2>&1 &
   ```
6. Open `http://<ec2-public-ip>:8085`.

<!-- TODO(Densil): add the live URL here if the instance is still running. -->

## Related projects

- [spring_deploy_EC2](https://github.com/densilraja/spring_deploy_EC2): the same kind of app with MySQL on the EC2 instance itself
- [Spring_Deploy_EC2_VPC_Jenkins](https://github.com/densilraja/Spring_Deploy_EC2_VPC_Jenkins): deployment in a custom VPC with a Jenkins pipeline

## Known limitations

This is a learning project, not production code:

- User passwords are stored and compared in plain text; there is no Spring Security.
- The admin login is checked with fixed values in `HomeController`.
- There are no automated tests.
