# Inventory Management System (IMS)

Welcome to the Inventory Management System (IMS), a project developed using Django and Bootstrap 5 to facilitate inventory management. This README provides essential information on how to set up and run the project in your local environment.

## Requirements

Ensure that you have the following requirements installed on your system:

- Python (recommended version: 3.7 or higher)
- Django (installed automatically by following the instructions below)
- Other dependencies listed in the `requirements.txt` file

## Installing Dependencies

With your virtual environment activated, install the project dependencies using the following command:
```bash
pip install -r requirements.txt
```

## Running the Project

After installing the dependencies, apply the database migrations using the following command:
```bash
python manage.py migrate
```

You can now start the project using the following command:
```bash
python manage.py runserver
```

Once done, the system will be accessible at:
[http://localhost:8000](http://localhost:8000)
