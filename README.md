# Ex02 Django ORM Web Application
# Date:23/11/2026
# AIM
To develop a Django application to store and retrieve data from a Swiggy/Zomato database using Object Relational Mapping(ORM).

# DESIGN STEPS
## STEP 1:
Clone the problem from GitHub

## STEP 2:
Create a new app in Django project

## STEP 3:
Enter the code for admin.py and models.py

## STEP 4:
Execute Django admin and create details for 10 Orders

# PROGRAM

```
 from django.contrib import admin
from .models import Car,CarAdmin

admin.site.register(Car, CarAdmin)




from django.db import models
from django.contrib import admin
class  Car(models.Model):
    name = models~.CharField(max_length=100)
    model = models.CharField(max_length=100)
    year = models.IntegerField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
class CarAdmin(admin.ModelAdmin):
    list_display = ('na~~~models.py~~~me', 'model', 'year', 'price')
```
# OUTPUT
<img width="776" height="337" alt="image" src="https://github.com/user-attachments/assets/583cfe43-28a8-482c-aa27-1b986b20e85e" />


# RESULT
Thus the program for creating a database using ORM hass been executed successfully
