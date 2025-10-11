# social_media_api (ALX task)

## Setup
1. Install dependencies:
   `pip install django djangorestframework djangorestframework-authtoken pillow`
2. Run migrations:
   `python manage.py makemigrations`
   `python manage.py migrate`
3. Create superuser:
   `python manage.py createsuperuser`
4. Run server:
   `python manage.py runserver`

## Endpoints
- `POST /api/accounts/register/` — register new user (returns token + user)
- `POST /api/accounts/login/` — login (returns token + user)
- `GET/PUT /api/accounts/profile/` — get or update authenticated user's profile (requires token header)

## Auth
Use header `Authorization: Token <token>`.

## User model fields
- `username`, `email`, `password`
- `bio` - text
- `profile_picture` - image
- `followers` - ManyToMany to User (asymmetric)
