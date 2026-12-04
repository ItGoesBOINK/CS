# Lab: Creating a Backend Application with Django to Interact with the Weather API

## Objectives:
- Set up a Django development environment on a Windows computer.
- Create a simple Django project and application.
- Integrate with a weather API to fetch and display weather data.
- Test the application using Postman.
- Create a frontend to display the weather data.

## Prerequisites:
- Basic knowledge of Python and Django.
- Python 3.x installed on your system.
- Internet connection for installing packages and accessing the API.

## Step 1: Set Up the Environment

### 1.1 Install Python
Ensure you have Python 3.x installed on your system. You can download it from python.org. Follow the installer instructions and make sure to check the box that says "Add Python to PATH".

### 1.2 Install pip
Pip is the package installer for Python. It should be installed with Python, but you can verify it with:

pip --version

If pip is not installed, you can install it by following the instructions here.

1.3 Set Up a Virtual Environment

Create a virtual environment to keep dependencies isolated. Open a Command Prompt and run:
```python
python -m venv weatherenv
```

# Activate the virtual environment:

weatherenv\Scripts\activate

You should see (weatherenv) preceding the command prompt indicating the virtual environment is active.

### 1.4 Install Django and Requests
With the virtual environment activated, install Django and the requests module using pip:

pip install django requests

# Step 2: Create a Django Project

## 2.1 Start a New Project
Create a new Django project named `weather_project`:

django-admin startproject weather_project

## Navigate into the project directory:

cd weather_project

## Step 3: Create a Django Application

### 3.1 Start a New Application
Create a new Django application named weather:

python manage.py startapp weather

### 3.2 Add the Application to the Project
Add the weather app to your project. Open `weather_project/settings.py` and add `'weather'` to the `INSTALLED_APPS` list:
```python
INSTALLED_APPS = [
    ...
    'weather',
]
```
# Step 4: Set Up the Weather API

## 4.1 Choose a Weather API
For this lab, we will use the OpenWeatherMap API. Sign up at OpenWeatherMap to get an API key.

## 4.2 Create a Configuration File
Create a file named `config.py` in the weather app directory to store your API key:

```python
# weather/config.py
API_KEY = 'your_openweathermap_api_key'
```
## 4.3 Update `views.py`
Open `weather/views.py` and update it to fetch weather data using the OpenWeatherMap API:

```python
import requests
from django.http import JsonResponse
from .config import API_KEY

def get_weather(request):
    city = request.GET.get('city', 'London')
    url = f'http://api.openweathermap.org/data/2.5/weather?q={city}&appid={API_KEY}&units=metric'
    response = requests.get(url)
    weather_data = response.json()

    data = {
        'city': city,
        'temperature': weather_data['main']['temp'],
        'description': weather_data['weather'][0]['description'],
    }
    return JsonResponse(data)
```
## 4.4 Update `urls.py`
Open `weather/urls.py` and create a URL pattern for the weather view:

```python
# weather/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('weather/', views.get_weather, name='get_weather'),
]
```
Then, include this URL pattern in the main project's `urls.py`:

```python
# weather_project/urls.py
from django.contrib import admin
from django.urls import path, include  # Make sure 'include' is imported

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('weather.urls')),  # Use 'include' for including the weather app URLs
]
```
# Step 5: Test the Application with Postman

## 5.1 Run the Server
Start the Django development server:

```bash
python manage.py runserver
```
## 5.2 Use Postman to Test the API
Open Postman and create a new GET request. Enter the URL: `http://127.0.0.1:8000/weather/?city=London`. Click Send. Verify that the response contains the weather data for London.

# Step 6: Create the Frontend

## 6.1 Create a Template
Create a directory named `templates` inside the weather app directory, and then create another directory named `weather` inside it. Create a file named `weather.html` inside `weather/templates/weather/`:

```html
<!-- weather/templates/weather/weather.html -->
<!DOCTYPE html>
<html>
<head>
    <title>Weather App</title>
</head>
<body>
    <h1>Weather in {{ city }}</h1>
    <p>Temperature: {{ temperature }} °C</p>
    <p>Description: {{ description }}</p>
    <form method="GET" action="{% url 'get_weather' %}">
        <input type="text" name="city" placeholder="Enter city">
        <button type="submit">Get Weather</button>
    </form>
</body>
</html>
```
## 6.2 Update `views.py` for the Template
Modify `weather/views.py` to render the template:

```python
from django.shortcuts import render
import requests
from .config import API_KEY

def get_weather(request):
    city = request.GET.get('city', 'London')
    url = f'http://api.openweathermap.org/data/2.5/weather?q={city}&appid={API_KEY}&units=metric'
    response = requests.get(url)
    weather_data = response.json()

    context = {
        'city': city,
        'temperature': weather_data['main']['temp'],
        'description': weather_data['weather'][0]['description'],
    }
    return render(request, 'weather/weather.html', context)
```
## Step 7: Test the Frontend Application

### 7.1 Access the Application
Open your web browser and go to [http://127.0.0.1:8000/weather/](http://127.0.0.1:8000/weather/). You should see the weather information for the default city (London). Enter a different city name in the form to get weather information for that city.

## Step 8: Review and Clean Up

### 8.1 Review the Code
Ensure all parts of the application are working correctly. Review your code and make any necessary adjustments.

### 8.2 Deactivate the Virtual Environment
Once you are done with the development, deactivate the virtual environment:
```bash
deactivate
```
## Conclusion
You have successfully created a simple Django backend application that interacts with the OpenWeatherMap API to fetch and display weather data. This lab covered setting up the development environment, creating a Django project and application, integrating with an external API, testing the application with Postman, and creating a frontend to display the weather data.











