statement.md
1. Problem Statement
Many people struggle to maintain an accurate and detailed record of their daily expenditures, leading to poor financial awareness and finding themselves in difficult situatuations. This is usually due to a lack of a simple, accessible, and free tool that allows users to easily log, manage, and analyze their expenses to make informed financial decisions.

2. Scope of the Project
The project is a command-line Personal Expense Tracker application developed in Python. It is scoped to manage expense data stored locally in a single CSV file (manager.csv). The application focuses on core CRUD (Create, Read, Delete) operations for expense records and provides data analysis and visualization through summary calculations and plots (using Matplotlib). It operates as a standalone utility without external database integration.

3. Target Users
Students/Individuals needing a straightforward way to track spending against a personal budget.

Users comfortable with a command-line interface (CLI) for quick data entry and review.

Individuals seeking visual data insights (charts) into their spending habits.

4. High-Level Features
The application provides the following major capabilities:

Expense Logging: Easily record a new expense with a date, category, and amount, defaulting to the current date and "Misc" category if inputs are left blank.

Expense Management: View all recorded expenses in a tabular format and delete specific entries using an index number.

Financial Summary: Calculate and display the total amount spent and the expenditure breakdown by category.

Data Visualization: Generate graphical representations (plots) of spending broken down by category and monthly totals to show trends over time.
