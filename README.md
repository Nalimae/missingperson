A Django-based web application designed to support the management of missing-person information, including records, image handling, and facial recognition capabilities.

## Overview

The Missing Person Management System aims to provide a centralized platform for managing missing-person records and supporting identification through facial recognition technology.

The application is built with Python and Django, providing a foundation for managing information, handling uploaded images, and supporting communication through email.

## Key Technologies

| Technology | Purpose |
|---|---|
| Python | Backend programming language |
| Django | Web application framework |
| SQLite | Database |
| HTML | Frontend structure |
| CSS | Frontend styling |
| JavaScript | Client-side functionality |
| Face Recognition | Facial recognition functionality |
| Pillow | Image processing |
| SciPy | Scientific computing |
| django-environ | Environment configuration |

## Project Structure

```text
missingperson-main/
│
├── MissingPerson/
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
│
├── persons/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── ...
│
├── templates/
├── static/
├── media/
├── manage.py
├── requirements.txt
├── .gitignore
└── README.md
```

## Getting Started

Follow these instructions to set up the application locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Nalimae/missingperson.git
```

Navigate into the project directory:

```bash
cd missingperson
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

On Linux or macOS:

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

Install the required Python packages:

```bash
pip install -r requirements.txt
```

**Note:** Facial recognition dependencies may require additional system libraries and build tools, particularly on Windows.

### 4. Configure Environment Variables

Create a `.env` file in the project root directory, alongside `manage.py`.

Add the following configuration:

```env
SECRET_KEY=your-django-secret-key
DEBUG=True

EMAIL_HOST=smtp.gmail.com
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-email-app-password
```

Replace the example values with your own credentials.

Keep your `.env` file private. Never commit credentials or secret keys to GitHub.

### 5. Apply Database Migrations

Run:

```bash
python manage.py makemigrations
python manage.py migrate
```

### 6. Create an Administrator Account

```bash
python manage.py createsuperuser
```

Follow the prompts to create your administrator credentials.

### 7. Start the Development Server

```bash
python manage.py runserver
```

Open your browser and navigate to:

http://127.0.0.1:8000/

## Environment Configuration

The application uses environment variables for sensitive configuration.

| Variable | Description |
|---|---|
| SECRET_KEY | Django application secret key |
| DEBUG | Enables or disables debug mode |
| EMAIL_HOST | SMTP server address |
| EMAIL_HOST_USER | Email account username |
| EMAIL_HOST_PASSWORD | Email account application password |

## Database

The application currently uses SQLite as its default database.

Database configuration is managed in:

```text
MissingPerson/settings.py
```

## Media and Static Files

- `media/` stores uploaded media files.
- `static/` contains static application resources such as CSS, JavaScript, and images.
- `templates/` contains Django HTML templates.

## Security Considerations

- Keep Django's `SECRET_KEY` private.
- Never upload `.env` files or passwords to public repositories.
- Set `DEBUG=False` in production.
- Configure `ALLOWED_HOSTS` for your production domain.
- Use HTTPS for production deployments.
- Restrict access to sensitive personal information and uploaded images.
- Apply appropriate access controls and data-protection measures.

## Contributing

Contributions are welcome.

To contribute:

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Test your changes.
5. Submit a pull request.

## License

Specify the applicable license before distributing or reusing this project.

## Repository

GitHub: https://github.com/Nalimae/missingperson

---

**Built with Python and Django.**
:::
