# Expense-Tracker-Project
import datetime

# Global list to store expenses
expenses = []

# ===============================
# ADD EXPENSE
# ===============================
def add_expense():
    """Adds a new expense to the list."""
    try:
        category = input("Enter category: ").strip()
        if category == "":
            print("Category cannot be empty.")
            return

        amount = float(input("Enter amount: "))
        if amount < 0:
            print("Amount cannot be negative.")
            return

        date_input = input("Enter date (YYYY-MM-DD): ").strip()
        date = datetime.datetime.strptime(date_input, "%Y-%m-%d")

        expense = {
            "category": category,
            "amount": amount,
            "date": date
        }

        expenses.append(expense)
        print("✅ Expense added successfully!")

    except ValueError:
        print("❌ Invalid input. Make sure amount is a number and date is YYYY-MM-DD.")


# Optional: view expenses to test your add_expense function
def view_expenses():
    if not expenses:
        print("No expenses recorded.")
        return
    for i, expense in enumerate(expenses, 1):
        print(f"{i}. {expense['category']} - ${expense['amount']:.2f} - {expense['date'].strftime('%Y-%m-%d')}")

# Test menu for this branch
if __name__ == "__main__":
    while True:
        print("\n1. Add Expense\n2. View Expenses\n3. Exit")
        choice = input("Choose: ")
        if choice == "1":
            add_expense()
        elif choice == "2":
            view_expenses()
        elif choice == "3":
            break
        else:
            print("Invalid choice.")
