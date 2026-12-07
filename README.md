# Ex02 Django ORM Web Application
## Date: 28/11/2026

## AIM

To develop a Django application to store and retrieve food delivery restaurant data from a food delivery website/database such as Swiggy or Zomato using Object Relational Mapping (ORM).
=======
To develop a Django Application to store and retrieve data from a Vehicle Service Database platform using Object Relational Mapping(ORM).

## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Detect changes and create migration files that describe how to modify the database schema

### STEP 5:
Execute the migration files and update the database schema to match your Django models

### STEP 6:
Create a superuser with full access rights to all models and data through the admin interface.

### STEP 7:
Apply the migration files of the created app to the database

### STEP 8:
Execute Django admin using localhost and create details for 10 entries

## PROGRAM
'''
admin.py

from django.contrib import admin
from .models import Restaurant, RestaurantAdmin

admin.site.register(Restaurant, RestaurantAdmin)

models.py

from django.db import models
from django.contrib import admin

class Restaurant(models.Model):
    rid = models.IntegerField()
    rname = models.CharField(max_length=100)
    location = models.CharField(max_length=100)
    cuisine = models.CharField(max_length=100)
    rating = models.FloatField()

class RestaurantAdmin(admin.ModelAdmin):
    list_display = ('rid', 'rname', 'location', 'cuisine', 'rating')
    
'''



## OUTPUT


![alt text](<siva R.jpeg>)


## RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully
=======


## RESULT
Thus the program for creating vehicle service Database using ORM hss been executed successfully.

