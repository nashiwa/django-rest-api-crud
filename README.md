# Django REST API CRUD Project

This is a small Django REST Framework CRUD API for managing employee data.

## Features

- Create employee
- View all employees
- View single employee
- Update employee
- Partially update employee
- Delete employee

## Employee Fields

- name
- email
- position
- salary

## API Endpoints

| Method | URL | Description |
|---|---|---|
| GET | `/api/employees/` | Get all employees |
| POST | `/api/employees/` | Create new employee |
| GET | `/api/employees/<id>/` | Get single employee |
| PUT | `/api/employees/<id>/` | Update full employee |
| PATCH | `/api/employees/<id>/` | Update part of employee |
| DELETE | `/api/employees/<id>/` | Delete employee |

## Example JSON

```json
{
  "name": "Nashiwa Reza",
  "email": "nashiwa@example.com",
  "position": "Software Developer",
  "salary": "55000.00"
}