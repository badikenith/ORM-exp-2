# Ex02 Django ORM Web Application
## Date: 9/11/2026

## AIM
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
MODELS.py


from django.db import models
from django.contrib import admin
class Car(models.Model):
    car_id=models.IntegerField(primary_key=True)
    brand=models.CharField(max_length=20)
    car_model=models.CharField(max_length=20)
    cos_email=models.EmailField()
    dop=models.DateField()
class CarAdmin(admin.ModelAdmin):
    list_display=['car_id','brand','car_model','dop']




    
ADMIN.py


from django.contrib import admin
from.models import Car,CarAdmin
admin.site.register(Car,CarAdmin)


   
## OUTPUT
<img width="1336" height="807" alt="image" src="https://github.com/user-attachments/assets/6be1cf19-40db-4102-b4cc-8aa2fbba6aaa" />




## RESULT
Thus the program for creating vehicle service Database using ORM hss been executed successfully.
