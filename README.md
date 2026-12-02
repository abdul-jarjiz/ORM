# Ex02 Django ORM Web Application
## Date: 02/12/2026

## AIM
To develop a Django Application to store and retrieve data from a Vehicle Service Database platform using Object Relational Mapping(ORM).

Step 1: Project Title

Django Online Food Delivery Platform

Step 2: Description

To develop a Django-based web application for managing an online food delivery platform like Zomato or Swiggy using Object Relational Mapping (ORM). It allows users to view restaurants, explore food items, place orders, and manage customer details.

Step 3: Objectives
1. To develop an online food delivery application using Django.
2. To understand Django ORM concepts.
3. To manage restaurant and food details.
4. To allow users to place food orders.
5. To manage customer information.
Step 4: Technologies Used
1. Python
2. Django
3. HTML
4. CSS
5. SQLite Database
Step 5: Main Features
1. User Registration and Login.
2. Restaurant Listing.
3. Food Menu Display.
4. Food Ordering.
5. Order Management.
6. Customer Management.
Step 6: ORM Operations
1. Create – Add restaurant and food details.
2. Read – View restaurant and food information.
3. Update – Modify food and customer details.
4. Delete – Remove unwanted records.
Step 7: Expected Output

A Django-based food delivery website where users can view restaurants, select food items, and place orders
## PROGRAM

from django.db import models

class Restaurant(models.Model):
    name = models.CharField(max_length=100)
    location = models.CharField(max_length=100)

class Food(models.Model):
    restaurant = models.ForeignKey(Restaurant, on_delete=models.CASCADE)
    name = models.CharField(max_length=100)
    price = models.IntegerField()

# Create Restaurant
restaurant = Restaurant.objects.create(
    name="Food Corner",
    location="Chennai"
)

# Add Food Item
Food.objects.create(
    restaurant=restaurant,
    name="Chicken Biriyani",
    price=150
)

# Display Food Details
for food in Food.objects.all():
    print("Restaurant:", food.restaurant.name)
    print("Location:", food.restaurant.location)
    print("Food:", food.name)
    print("Price: Rs.", food.price)



## OUTPUT
<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/a13c4f0e-3ddf-4270-a146-c82a45ebc74e" />


## RESULT
Thus the program for creating vehicle service Database using ORM hss been executed successfully.
