# Welcome to the darrkzero-scissor wiki!

### IMPORTS
The section below imports the required modules and packages for the code to run properly. It includes Flask-related modules, database models (Url and User), and other utility modules.

```from flask import render_template, send_file, url_for, flash, redirect, request, abort.
from flask_login import login_user, current_user, logout_user, login_required.
from werkzeug.security import generate_password_hash, check_password_hash.
from random import randint.
import qrcode.
import io
import shortuuid
import string
import random
from urllib.parse import urlparse
import re
from .models import Url, User
from . import app, db, mail, cache
```

## FUNCTIONS

* ###  IS_VALID_URL
The function "is_valid_url" checks if a given URL is valid. It uses a regular expression to match the URL pattern.

```def is_valid_url(url):
    regex = re.compile(
        r'^(?:http|ftp)s?://'  # scheme
        r'(?:(?:[A-Z0-9](?:[A-Z0-9-]{0,61}[A-Z0-9])?\.)+(?:[A-Z]{2,6}\.?|[A-Z0-9-]{2,}\.?)|'  # domain...
        r'localhost|'  # localhost...
        r'\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3})'  # ...or IP
        r'(?::\d+)?'  # optional port
        r'(?:/?|[/?]\S+)$', re.IGNORECASE)
    return bool(regex.match(url))
```

* ###  SHORTEN_URL
The function "shorten_url" generates a random short URL key consisting of alphanumeric characters. It can be used to create short URLs for long URLs.

```def shorten_url(long_url):
    # Generate a random short URL key
    letters = string.ascii_letters + string.digits
    short_key = ''.join(random.choice(letters) for _ in range(6))
    # Store the short URL in a database
    # Here, we'll return it
    return short_key
```

* ### GENERATE_QR_CODE
The function "generate_qr_code" generates a QR code image for a given URL. It uses the qrcode library to create the QR code image.

```def generate_qr_code(url):
    qr = qrcode.QRCode(
        version=1,
        error_correction=qrcode.constants.ERROR_CORRECT_L,
        box_size=10,
        border=4,
    )
    qr.add_data(url)
    qr.make(fit=True)
    qr_code_image = qr.make_image(fill_color="black", back_color="white")
    return qr_code_image
```

## ROUTES

* ### LOGIN
The route "/login" handles the login functionality. It supports both GET and POST methods. If the user is already authenticated, it redirects to the home page. If the form is submitted with POST method, it retrieves the email and password from the form, checks if the user exists, and verifies the password. If the login is successful, the user is logged in and redirected to the home page. Otherwise, appropriate flash messages are displayed.

```@app.route('/login', methods=['GET', 'POST'])
   def login():
    # Check if the user is already authenticated
    if current_user.is_authenticated:
        return redirect(url_for('home'))
    # Handle login form submission
    if request.method == 'POST':
        email = request.form['email']
        password = request.form['password']
        # Find the user by email
        user = User.query.filter_by(email=email.lower()).first()
        if user:
            # Check if the password is correct
            if check_password_hash(user.password_hash, password):
                # Log in the user and redirect to the home page
                login_user(user)
                return redirect(url_for('home'))
            else:
                flash('Password incorrect. Please try again.')
        else:
            flash('Email is not registered yet.')
    # Render the login template
    return render_template('login.html')
```

* ### LOGOUT
The route "/logout" handles the logout functionality. It logs out the currently authenticated user and redirects to the home page.

```
@app.route('/logout')
@login_required
def logout():
    # Log out the user and redirect to the home page
    logout_user()
    flash("You have been logged out.")
    return redirect(url_for('home'))
```

* ### SIGNUP
The route "/signup" handles the user registration functionality. It supports both GET and POST methods. If the user is already authenticated, it redirects to the home page. If the form is submitted with POST method, it retrieves the form data, checks for validation (e.g., existing email, password length, password match), and creates a new user in the database. If the registration is successful, the user is redirected to the login page. Otherwise, appropriate flash messages are displayed.

```
@app.route('/signup', methods=['GET', 'POST'])
def signup():
    # Check if the user is already authenticated
    if current_user.is_authenticated:
        return redirect(url_for('home'))
    
    # Handle signup form submission
    if request.method == 'POST':
        email = request.form['email']
        username = request.form['username']
        password = request.form['password']
        confirm_password = request.form['confirmpassword']
        
        # Find the user by email
        user = User.query.filter_by(email=email.lower()).first()
        
        if user:
            flash('Email already exists.')
        elif len(username) < 2:
            flash('Username must be greater than 1 character.')
        elif len(password) < 6:
            flash('Password must be at least 6 characters.')
        elif password != confirm_password:
            flash('Passwords don\'t match.')
        else:
            # Create a new user and store in the database
            new_user = User(email=email.lower(), username=username, password_hash=generate_password_hash(password))
            with app.app_context():
                db.session.add(new_user)
                db.session.commit()
            flash('Account created successfully.')
            return redirect(url_for('login'))
    
    # Render the signup template
    return render_template('signup.html')
```

* ### INDEX
The route '/' (root route) handles the home page functionality. It supports both GET and POST methods. If the form is submitted with POST method, it retrieves the long URL, title, and custom URL (if provided), validates the long URL, and creates a new URL object in the database. The user is then redirected to the dashboard page for the created URL. If the URL is invalid, an appropriate flash message is displayed. If the method is GET, it retrieves the latest 10 URLs from the database and renders the home template.

```
@app.route('/', methods=['GET', 'POST'])
def home():
    # Handle the URL shortening form submission
    if request.method == 'POST':
        long_url = request.form['long_url']
        title = request.form['title']
        custom_url = request.form['custom_url'] or None
        
        if is_valid_url(long_url):
            if custom_url:
                # Check if the custom URL already exists
                existing_url = Url.query.filter_by(short_url=custom_url).first()
                if existing_url:
                    flash('That custom URL already exists. Please try another one!')
                    return redirect(url_for('home'))
                
                o = urlparse(request.base_url)
                short_url = f"{o.netloc}/{custom_url}"
                url_code = custom_url
                custom_url = custom_url
            elif long_url[:4] != 'http':
                long_url = 'http://' + long_url
            else:
                o = urlparse(request.base_url)
                url_code = shortuuid.uuid()[:6]
                short_url = f"{o.hostname}/{url_code}"
            
            # Create a new URL object and save it in the database
            url = Url(long_url=long_url, short_url=short_url, custom_url=custom_url, url_code=url_code, title=title, user_id=current_user.id)
            url.save()
            
            return redirect(url_for('dashboard', url_id=url.id))
        else:
            flash('Invalid URL')
            return redirect(url_for('home'))
    
    # Retrieve the latest 10 URLs from the database
    urls = Url.query.order_by(Url.created_at.desc()).limit(10).all()
    
    # Render the home template
    return render_template('index.html', urls=urls)
```

* ### CLICKS
The route '/<url_code>' handles the redirection of short URLs to their original long URLs. It retrieves the URL object based on the provided URL code. If the URL is found, it increments the click count and redirects to the original long URL. If the URL is not found, it displays a message.

```
@app.route('/<url_code>')
@cache.cached(timeout=50)
def redirect_url(url_code):
    # Find the URL by its URL code
    url = Url.query.filter_by(url_code=url_code).first()
    
    if url:
        # Increment the click count
        url.clicks += 1
        db.session.commit()
        
        # Redirect to the original long URL
        return redirect(url.long_url)
    
    return 'URL not found.'
```

* ### DASHBOARD
The route '/dashboard/<int:url_id>/' handles the dashboard page functionality for a specific URL. It requires authentication. It retrieves the URL object based on the provided URL ID and generates a QR code image for the URL's long URL. It saves the QR code image to a temporary file and renders the dashboard template with the URL, host URL, and temporary file path.

```
@app.route("/dashboard/<int:url_id>/")
@login_required
@cache.cached(timeout=50)
def dashboard(url_id):
    # Find the URL by its ID
    url = Url.query.filter_by(id=url_id).first()
    host = request.host_url

    # Generate the QR code image
    qr_code_image = generate_qr_code(url.long_url)

    # Save the image to a temporary file
    temp_file_path = 'C:\\Users\\hp\\Documents\\flask-project\\darrkzero-scissor-api\\darrkzero\\static\\temp_qrcode.png'
    qr_code_image.save(temp_file_path)

    # Render the dashboard template
    return render_template('dashboard.html', url=url, host=host, temp_file_path=temp_file_path)
```

* ### HISTORY
The route '/history' handles the link history page functionality. It requires authentication. It retrieves all URLs created by the current user and renders the link history template with the URLs and host URL.
```
@app.route('/history')
@login_required
@cache.cached(timeout=50)
def link_history():
    # Retrieve all URLs created by the current user
    urls = Url.query.filter_by(user_id=current_user.id).order_by(Url.created_at.desc()).all()
    host = request.host_url
    
    # Render the link history template
    return render_template('history.html', urls=urls, host=host)
```

* ### DELETE
The route '/delete/<int:url_id>' handles the deletion of a URL. It requires authentication. It retrieves the URL object based on the provided URL ID, deletes it from the database, and displays a flash message. The user is then redirected to the link history page.

```
@app.route('/delete/<int:url_id>', methods=['POST'])
@login_required
def delete_url(url_id):
    # Find the URL by its ID
    url = Url.query.filter_by(id=url_id).first()
    
    if url:
        # Delete the URL from the database
        db.session.delete(url)
        db.session.commit()
        flash('URL deleted successfully.')
    
    return redirect(url_for('link_history'))
```

This is the overall structure of the provided Flask code, along with the main routes and functions. It includes user authentication (login, logout, signup), URL shortening, QR code generation, dashboard, link history, and URL deletion.











