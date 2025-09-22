# Smart Retail

This project is a Django-based web application for managing a smart retail system. It includes features for product management, order processing, and user authentication.

## Project Structure
- `MyApp/`: Main Django app containing models, views, and migrations.
- `Smart_Retail/`: Django project configuration files.
- `static/`: Static assets (CSS, JS, images).
- `templates/`: HTML templates for the frontend.
- `ProductImages/`: Product image assets.
- `forms/`: PHP forms for contact and newsletter.
- `db.sqlite3`: SQLite database file.
- `manage.py`: Django management script.

## Getting Started
1. **Clone the repository**
2. **Install dependencies**
   - Create a virtual environment: `python -m venv venv`
   - Activate it: `venv\Scripts\activate` (Windows) or `source venv/bin/activate` (Linux/Mac)
   - Install Django: `pip install django`
3. **Run migrations**
   - `python manage.py migrate`
4. **Start the development server**
   - `python manage.py runserver`
5. **Access the app**
   - Open `http://127.0.0.1:8000/` in your browser.

## Features
- Product listing and details
- Shopping cart and order management
- User registration and login
- Admin interface for managing products and orders

## License
This project is licensed under the MIT License.
