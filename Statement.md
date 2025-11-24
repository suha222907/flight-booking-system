Project Statement: Flight Booking System (CLI)

1. Problem Statement

The central challenge of this project is to simulate a complex, multi-step commercial transaction process—flight booking—within a simple, non-persistent Command Line Interface (CLI) environment. This requires solving several key logistical and technical problems, including: efficiently generating, storing, and searching dynamic flight data; implementing a temporary state management system (the shopping cart); ensuring accurate fare calculation; and generating a verifiable, external output (the receipt) upon successful transaction completion.

2. Scope of the Project

The scope of the project is strictly confined to a demonstration of a booking system using standard Python libraries for a command-line interface.

In Scope:

Generating non-persistent, dynamic flight data (Flight No, Route, Date, Price, Seats).

Implementing search functionality by Destination and Date.

Managing the Shopping Cart (add, view, remove items) and calculating total cost.

Collecting and validating basic passenger information during checkout.

Generating and saving a final flight_booking_receipt.txt file.

Out of Scope:

Persistence (Data is lost when the program closes).

Real-time seat availability tracking (seats are not decremented).

External database integration (e.g., SQLite, SQL).

Advanced input validation (e.g., comprehensive email format checking).

3. Target Users

The primary target audience for this project is academic and educational:

Students of Programming: Individuals seeking practical experience in object-oriented concepts, function structuring, list/dictionary manipulation, and user input loops in Python.

Code Reviewers/Evaluators: Assessors interested in verifying the application of standard library features and demonstrating clear input/output design.

4. High-Level Features

Flight Search Module: Allows filtering available flights quickly by destination or date.

Transaction Management: Facilitates item storage and retrieval via the Shopping Cart system.

Checkout & Billing: Processes passenger details and finalizes the total fare calculation.

Secure Output: Guarantees the generation of a verifiable, permanent transaction receipt file.