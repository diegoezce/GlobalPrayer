Global Prayer - Community Prayer Tracking Platform
====================================================

DESCRIPTION
-----------
GlobalPrayer is a Django-based web application designed to facilitate prayer sharing, tracking, and community engagement. The platform enables users to organize prayer requests within family groups and participate in global prayer commitments for different countries.

KEY FEATURES
------------
1. Prayer Board
   - Create and manage family prayer groups with optional private access
   - Share prayer requests with titles, descriptions, and status tracking
   - Track prayer counts and mark prayers as answered
   - Add comments and prayer updates to individual requests
   - Monitor when prayers were last offered and answered

2. Global Prayer Commitments
   - Track prayer commitments for countries worldwide
   - View prayer statistics by country using ISO-3166 country codes
   - Participate in global prayer initiatives

TECHNOLOGY STACK
----------------
- Backend: Django 5.1.1
- Database: PostgreSQL (psycopg2-binary)
- Web Server: Gunicorn
- Static Files: WhiteNoise

PROJECT STRUCTURE
-----------------
- /GlobalPrayer/       - Main Django project settings and configuration
- /prayer/             - Prayer commitment tracking application
- /prayer_board/       - Family group and prayer request management application
- manage.py            - Django command-line utility
- db.sqlite3           - Local database file
- requirements.txt     - Python dependencies

GETTING STARTED
---------------
1. Install dependencies: pip install -r requirements.txt
2. Run migrations: python manage.py migrate
3. Create a superuser: python manage.py createsuperuser
4. Start the development server: python manage.py runserver

PURPOSE
-------
GlobalPrayer creates a meaningful way for families and communities to share prayer requests, coordinate prayer efforts, and maintain accountability in their spiritual practices. It serves as a digital prayer journal and community tool for organized, tracked prayer participation.
