Flight Booking System (CLI)

A Python-based Command Line Interface (CLI) application that simulates a flight booking process. Users can browse flights, manage a shopping cart, and generate a booking receipt.

Features

View Flights: Display a list of all available flights with details (Flight No, Route, Date, Price, Seats).

Search Function:

Search by Destination (e.g., Goa, Bangalore).
Search by Date (YYYY-MM-DD).

Shopping Cart System:

Add flights to a cart by ID.
View current cart summary and total cost.
Remove specific items from the cart.

Checkout & Billing:

Collects passenger details (Name, Age, Email, Address).
Calculates total fare.
Receipt Generation: Automatically saves a flight_booking_receipt.txt file with booking details.

Requirements

Python 3.x

Note: This project uses only standard Python libraries (random, datetime), so no pip install is required.

How to Run

Clone or Download this repository.
Open your terminal or command prompt.
Navigate to the folder containing the script.
Run the application:
python Fight Booking System.py



File Structure

main.py (or similar): The source code for the booking system.

flight_booking_receipt.txt: Generated automatically after a successful checkout. Contains the booking summary.

Usage Example

Select Option 1 to see available flights.
Select Option 3 to add a flight (enter the flight ID number, e.g., 1).
Select Option 6 to checkout.
Enter your passenger details when prompted.
Check your project folder for the receipt text file.

Future Improvements

Implement database connectivity (SQL/SQLite) for persistent flight data.
Add seat availability tracking (decrement seats upon booking).
Add input validation for email and dates.
