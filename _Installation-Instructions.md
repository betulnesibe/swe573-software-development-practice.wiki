# Installation Instructions

## Installation of the Main Branch (Deployed Version)

Since the main branch does not dockerized version of the project due to the issue mentioned above, the project installation of the deployed version can be conducted as follows (Note: Terminal commands may vary for MacOS/Linux system, use equivalents for these systems):

### Prerequisites
-	Python
-	Pip
-	PostgreSQL
-	Git

### 1. Clone the Repository

Copy and paste the following on terminal:

`git clone https://github.com/betulnesibe/swe573-software-development-practice.git`

`cd swe573-software-development-practice`

### 2. Create a Virtual Environment

Copy and paste the following on terminal:

`python -m venv venv`

`\venv\Scripts\activate`

### 3. Install Dependencies

Copy and paste the following on terminal:

`pip install -r requirements.txt`

### 4. Create PostgreSQL Database
-	Using the pgAdmin, create a blank database named as “eureka_nexus_db”.
-	Using the PostgreSQL command prompt enter the following:

`CREATE DATABASE eureka_nexus_db`

Make sure PostgreSQL service is running before starting the application.

### 5. Setup Environment Variables
1. Create a “.env” file in the root directory and add the following configuration to it using text editor or notepad.

Database Configuration
> DB_USER= ## add username of the PostgreSQL database
>
> DB_PASSWORD= ## add password of the PostgreSQL database

Django Configuration
>
> SECRET_KEY= ## add secret key for the project
>
> DEBUG=True

2. In settings.py file in the project directory, change the following:
-	ALLOWED_HOSTS= [127.0.0.1, 127.0.0.1:8000, localhost]
-	Uncomment the first “DATABASES” dictionary under the # Database comment. 
-	Comment out the second “DATABASES” dictionary.

Note that if the deployment will be done on render.com, steps for environment variables should be followed from this link (https://render.com/docs/deploy-django#updating-an-existing-django-project).

### 6. Run Migrations

Copy and paste the following on terminal:

`python manage.py makemigrations`

`python manage.py migrate`

### 7. Create a Superuser (Admin)

Copy and paste the following on terminal:

`python manage.py createsuperuser`

### 8. Run Development Server

Copy and paste the following on terminal:

`python manage.py runserver`

After following these steps, the application should now be running from `http://127.0.0.1:8000/`. The admin page can be accessed from `http://127.0.0.1:8000/admin`

-----

## Installation of the Eureka-nexus-m Branch

### Prerequisites
-	Docker
-	Docker Compose
-	Git

### 1. Clone the Repository and Switch Branch

Copy and paste the following on terminal:

`git clone https://github.com/betulnesibe/swe573-software-development-practice.git`

`cd swe573-software-development-practice`

`git checkout eureka-nexus-m`

### 2. Setup the Environment Variables

Follow step [5](https://github.com/betulnesibe/swe573-software-development-practice/wiki/_Installation-Instructions#5-setup-environment-variables)

### 3. Build and Run with Docker Compose

Copy and paste the following on terminal:

`docker-compose up --build`

### 4. Run Initial Migrations

Copy and paste the following on terminal:

`docker-compose exec web python manage.py migrate`

### 5. Create a Superuser (Admin)

Copy and paste the following on terminal:

`docker-compose exec web python manage.py createsuperuser`