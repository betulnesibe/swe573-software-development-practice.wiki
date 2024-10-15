# Introduction

The purpose of this research is to get informed about REST API frameworks, database systems (PostgreSQL and MySQL), and programming languages with their associated frameworks (Python with Django and Java with Spring/Spring Boot) in order to make informed decisions for the implementation phase of the project, which requires building a website that supports user registration, multimedia support, moderation, and community interaction.

# REST API

REST (Representational State Transfer) APIs are architectural styles for designing networked applications. REST APIs are designed to facilitate interaction between the frontend (client) and the backend (server). They enable the client to send requests to the server and receive responses, allowing for efficient communication and data exchang using standard HTTP methods (GET, POST, PUT, DELETE).

- Python with Django REST Framework:
  - It is an extension of Django, providing tools to build REST APIs quickly.
  - It has built-in support for serialization, authentication, and API routing.
  - It is good for rapid development and integration with Django's ORM for database interactions.

- Java with Spring Boot:
  - It is a part of the larger Spring ecosystem, focusing on rapid API development.
  - It provides robust tools for building RESTful services, including security features, dependency injection, and integration with databases.
  - It is good for enterprise-level applications requiring high performance and flexibility.

- Comparison:

| Criteria | Django REST Framework | Spring Boot |
|-|-|-|
| Level | Beginner-friendly | More complex |
| Development Speed| Fast, beginner-friendly | Slower, but offers greater control|
| Scalability | Suitable for medium-scale apps| Suitable for large-scale, enterprise apps|

---

# Database 

Two main relational databases are being considered for this project: PostgreSQL and MySQL.

- PostgreSQL:
  - Advanced features like JSON support, complex queries, and better handling of concurrent connections.
  - Strong support for data integrity, scalability, and integration with Django and Spring Boot.
  - Recommended for complex applications where flexibility and reliability are critical.

- MySQL:
  - Well-known for its speed and simplicity.
  - Often chosen for simpler applications where high transaction rates are needed.
  - Compatible with both Django and Spring Boot, but may lack some advanced features of PostgreSQL.

- Comparison:

| Criteria | PostgreSQL | MySQL |
|-|-|-|
| Level | More complex | Beginner-friendly |
| Additional Features| JSON, full-text search | Limited JSON support |
| Performance | Optimized for complex queries| Faster for simple queries |
| Compatibility | Integrates well with Django and Spring Boot| Integrates well but has fewer features|

# Language and Related Framework

## Python and Django Framework

- Django:
  - A high-level Python web framework that encourages rapid development and clean, pragmatic design.
  - Features include built-in admin interface, ORM, and middleware support.
  
- Pros:
  - Easy to learn and use, making it suitable for quick development.
  - Comes with built-in support for REST APIs via Django REST Framework.
  - Compatible with PostgreSQL and MySQL, making it versatile for different database needs.

- Cons:
  - May not be as flexible as other frameworks when it comes to custom solutions.

## Java and Spring/Spring Boot Framework

- Spring Boot:
  - A subproject of Spring, designed to simplify the setup and development of Java applications.
  - Ideal for building robust, scalable, and secure web applications with RESTful services.

- Pros:
  - Extensive ecosystem with modules for security, data management, and testing.
  - Highly customizable and flexible, suitable for large and complex applications.
  - Integrates well with both PostgreSQL and MySQL databases.

- Cons:
  - Requires a steeper learning curve compared to Python/Django.
  - Development may be slower initially due to configuration and setup.

## Comparison

| Criteria | Python & Django | Java & Spring Boot |
|-|-|-|
| Level | Beginner-friendly | Suitable for experienced developers|
| Development Speed | Faster due to built-in features | Slower, requires more configuration|
| Flexibility | High but constrained to Django’s ecosystem| Very high, integrates with other Spring modules|
| Database Support | Excellent integration with both PostgreSQL and MySQL| Strong integration with both databases|

# Conclusion

The technology stack selection may depend on the following criteria:
- If speed of development and ease of use are prioritized: Python with Django and PostgreSQL
- If flexibility, scalability, and customization are prioritized and experience in industry-standard stack is desired: Java with Spring Boot and PostgreSQL

# Resources for the paths
- Python with Django: [Social media app project](https://www.youtube.com/watch?v=xSUm6iMtREA&pp=ygUacmVkZGl0IGNsb25lIHB5dGhvbiBkamFuZ28%3D)
- Java with Spring Boot: [Reddit clone project](https://www.youtube.com/watch?v=DKlTBBuc32c&pp=ygUTcmVkZGl0IGNsb25lIHNwcmluZw%3D%3D)