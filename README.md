# Django News Publishing Platform

A Django application for news publishing with role-based access control, article approval workflow, and RESTful API.

## Features

- User management with three roles (Reader, Editor, Journalist)
- Article approval workflow
- Publisher management
- Subscription system for readers
- Email notifications on article approval
- RESTful API with JWT authentication
- Optional Twitter/X integration

## Installation

### Requirements

- Python 3.8 or higher
- Django 5.0+
- Django REST Framework
- djangorestframework-simplejwt

### Setup

1. Install dependencies:

    pip install -r requirements.txt

2. Run migrations:

    python manage.py makemigrations
    python manage.py migrate

3. Set up user groups and permissions:

    python manage.py setup_groups

4. Create a superuser:

    python manage.py createsuperuser

5. Run the development server:

    python manage.py runserver

Access the application at: http://127.0.0.1:8000/

## User Roles

### Reader
- Can view published articles and newsletters
- Can subscribe to publishers and journalists
- Receives personalized content feed

### Editor
- Can review and approve articles
- Can edit articles and newsletters
- Belongs to a publisher

### Journalist
- Can create articles and newsletters
- Can publish independently or through a publisher
- Belongs to a publisher (optional)

## Usage

### Creating Test Data

Run this in the Django shell:

    python manage.py shell

Then paste this code:
from news_app.models import Publisher, CustomUser, Article

# Create publisher
pub = Publisher.objects.create(
    name="Tech News",
    description="Technology news and updates"
)

# Create editor
editor = CustomUser.objects.create_user(
    username="editor1",
    password="pass123",
    role="editor",
    publisher=pub
)

# Create journalist
journalist = CustomUser.objects.create_user(
    username="journalist1",
    password="pass123",
    role="journalist",
    publisher=pub
)

# Create reader
reader = CustomUser.objects.create_user(
    username="reader1",
    password="pass123",
    role="reader"
)

# Reader subscribes
reader.subscriptions_to_publishers.add(pub)

# Create article
article = Article.objects.create(
    title="Sample Article",
    content="Article content here...",
    summary="Brief summary",
    author=journalist,
    publisher=pub
)

# Approve article
article.approve(editor)

## API Documentation

### Authentication

Get JWT token:

    curl -X POST http://127.0.0.1:8000/api/v1/auth/login/ -H "Content-Type: application/json" -d '{"username":"reader1","password":"pass123"}'

Response includes "access" and "refresh" tokens.

### Using the API

Include the token in requests:

    curl -H "Authorization: Bearer YOUR_TOKEN" http://127.0.0.1:8000/api/v1/articles/

### Endpoints

- `POST /api/v1/auth/login/` - Get JWT token
- `POST /api/v1/auth/refresh/` - Refresh token
- `GET /api/v1/articles/` - List articles (subscription-based for readers)
- `GET /api/v1/articles/{id}/` - Article details
- `GET /api/v1/publishers/` - List publishers
- `POST /api/v1/publishers/{id}/subscribe/` - Subscribe to publisher
- `GET /api/v1/journalists/` - List journalists

## Configuration

### Email

By default, emails print to the console. Check your terminal for email output when articles are approved.

### Twitter Integration (Optional)

Create a .env file in the project root with your Twitter API credentials, then install python-dotenv:

    pip install python-dotenv

## Testing

Run the test suite:

    python manage.py test

## Project Structure

news_project/
├── news_app/
│   ├── models.py          # Database models
│   ├── views.py           # View functions
│   ├── urls.py            # URL routing
│   ├── forms.py           # Django forms
│   ├── admin.py           # Admin configuration
│   ├── signals.py         # Signal handlers
│   ├── serializers.py     # API serializers
│   ├── api_views.py       # API views
│   ├── tests.py           # Test suite
│   └── templates/         # HTML templates
├── news_project/
│   ├── settings.py        # Project settings
│   └── urls.py            # Main URL configuration
└── manage.py

## Notes

- The email backend is set to console output for development
- Twitter integration requires API credentials
- Database uses SQLite by default
- For production, update SECRET_KEY and set DEBUG=False
