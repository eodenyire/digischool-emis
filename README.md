<<<<<<< HEAD
"# digischool-emis" 
=======
# School Management System (Python/Django)

A comprehensive school management system built with Django, converted from the original PHP CodeIgniter version.

## Features

### 🎯 Multi-Role System
- **Admin**: Complete system management
- **Teacher**: Class management, attendance, exams, marks
- **Student**: View results, take online exams, access materials
- **Parent**: Monitor child's progress and attendance
- **Librarian**: Manage books and library operations
- **Accountant**: Handle payments and financial records

### 📚 Academic Management
- Class and section management
- Subject assignment
- Student enrollment tracking
- Academic year management
- Grade system with automatic calculation

### 📝 Examination System
- Traditional exam management
- Online exam system with multiple question types
- Automatic grading and result calculation
- Mark entry and grade assignment
- Result publishing and notifications

### 📊 Attendance Tracking
- Daily student attendance
- Teacher attendance management
- Absence notifications to parents
- Attendance reports and analytics

### 💬 Communication
- Private messaging between users
- Group messaging with file attachments
- Real-time notifications
- News and announcements

### 📖 Library Management
- Book catalog management
- Book request system
- Issue and return tracking
- Overdue notifications

### 💰 Financial Management
- Income and expense tracking
- Payment records
- Monthly financial reports
- Fee management

## Technology Stack

- **Backend**: Django 4.2.7
- **Database**: SQLite (development) / PostgreSQL (production)
- **Frontend**: Bootstrap 5, jQuery
- **Authentication**: Django Auth + JWT
- **File Storage**: Local storage (configurable to AWS S3)
- **Task Queue**: Celery + Redis
- **Email**: SMTP support

## Quick Start

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd school-management-python
   ```

2. **Run the setup script**
   ```bash
   python setup.py
   ```

3. **Activate virtual environment**
   ```bash
   # Windows
   venv\Scripts\activate
   
   # Linux/Mac
   source venv/bin/activate
   ```

4. **Create superuser account**
   ```bash
   python manage.py createsuperuser
   ```

5. **Start the development server**
   ```bash
   python manage.py runserver
   ```

6. **Access the application**
   - Main application: http://127.0.0.1:8000
   - Admin panel: http://127.0.0.1:8000/admin

### Manual Installation

If you prefer manual setup:

1. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/Mac
   # or
   venv\Scripts\activate     # Windows
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure environment**
   ```bash
   cp .env.example .env
   # Edit .env file with your settings
   ```

4. **Run migrations**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

5. **Create superuser**
   ```bash
   python manage.py createsuperuser
   ```

6. **Start server**
   ```bash
   python manage.py runserver
   ```

## Configuration

### Environment Variables

Copy `.env.example` to `.env` and configure:

```env
SECRET_KEY=your-secret-key-here
DEBUG=True
DATABASE_URL=sqlite:///db.sqlite3

# Email Configuration
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-app-password

# Redis Configuration (for Celery)
REDIS_URL=redis://localhost:6379
```

### Database Configuration

For PostgreSQL (production):
```env
DATABASE_URL=postgresql://username:password@localhost:5432/school_db
```

## Usage

### Default Login Credentials

After running migrations, you can create test users:

```bash
python manage.py shell
```

```python
from accounts.models import User
from accounts.models import AdminProfile, TeacherProfile, StudentProfile

# Create admin user
admin_user = User.objects.create_user(
    username='admin',
    password='admin123',
    email='admin@school.com',
    first_name='System',
    last_name='Administrator',
    user_type='admin'
)

# Create admin profile
AdminProfile.objects.create(
    user=admin_user,
    employee_id='EMP001',
    department='Administration'
)
```

### User Roles and Permissions

1. **Admin Dashboard**: Complete system overview and management
2. **Teacher Panel**: Class management, attendance, exam creation
3. **Student Portal**: View results, take exams, access materials
4. **Parent Portal**: Monitor child's progress and communication
5. **Librarian Panel**: Book management and library operations
6. **Accountant Panel**: Financial management and reporting

## API Endpoints

The system provides REST API endpoints:

- `/api/auth/` - Authentication endpoints
- `/api/academic/` - Academic management
- `/api/attendance/` - Attendance tracking
- `/api/exams/` - Examination system
- `/api/messaging/` - Communication system
- `/api/library/` - Library management
- `/api/finance/` - Financial management
- `/api/notifications/` - Notification system

## Development

### Project Structure

```
school_management/
├── accounts/           # User management and authentication
├── academic/          # Classes, subjects, enrollment
├── attendance/        # Attendance tracking
├── exams/            # Examination system
├── messaging/        # Communication system
├── library/          # Library management
├── finance/          # Financial management
├── notifications/    # Notification system
├── templates/        # HTML templates
├── static/          # CSS, JS, images
└── media/           # User uploaded files
```

### Adding New Features

1. Create new Django app: `python manage.py startapp app_name`
2. Add to `INSTALLED_APPS` in settings.py
3. Create models, views, and templates
4. Add URL patterns
5. Run migrations: `python manage.py makemigrations && python manage.py migrate`

### Running Tests

```bash
python manage.py test
```

## Deployment

### Production Settings

1. Set `DEBUG=False` in .env
2. Configure proper database (PostgreSQL recommended)
3. Set up static file serving
4. Configure email settings
5. Set up Celery for background tasks
6. Use proper web server (Gunicorn + Nginx)

### Docker Deployment

```dockerfile
# Dockerfile example
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .
RUN python manage.py collectstatic --noinput

CMD ["gunicorn", "school_management.wsgi:application", "--bind", "0.0.0.0:8000"]
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support and questions:
- Create an issue on GitHub
- Check the documentation
- Review the code comments

## Migration from PHP Version

This Django version maintains the same core functionality as the original PHP CodeIgniter system while providing:

- Modern Python/Django architecture
- Better security practices
- Improved performance
- Enhanced scalability
- Better maintainability
- Modern UI/UX

All original features have been preserved and enhanced with additional security and performance improvements.
>>>>>>> 743258c88d63f6d5ce2e0f6f7a05cf3e6952cac2
