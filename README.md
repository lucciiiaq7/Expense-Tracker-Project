# Expense-Tracker-Project
# Global expenses list should be imported or shared
expenses = []

# ===============================
# FILTER BY CATEGORY
# ===============================
def filter_expenses():
    if not expenses:
        print("No expenses recorded.")
        return

    category = input("Enter category to filter: ").strip()
    filtered = [e for e in expenses if e["category"].lower() == category.lower()]

    if not filtered:
        print("No matching expenses found.")
        return

    for expense in filtered:
        print(f"{expense['category']} - ${expense['amount']:.2f} - {expense['date'].strftime('%Y-%m-%d')}")

# ===============================
# DELETE EXPENSE
# ===============================
def delete_expense():
    if not expenses:
        print("No expenses recorded.")
        return

    # Show all expenses
    for i, expense in enumerate(expenses, 1):
        print(f"{i}. {expense['category']} - ${expense['amount']:.2f} - {expense['date'].strftime('%Y-%m-%d')}")

    try:
        index = int(input("Enter expense number to delete: ")) - 1
        if 0 <= index < len(expenses):
            removed = expenses.pop(index)
            print(f"🗑 Removed: {removed['category']} - ${removed['amount']:.2f}")
        else:
            print("Invalid number.")
    except ValueError:
        print("Please enter a valid number.")

# Test menu for this branch
if __name__ == "__main__":
    while True:
        print("\n1. Filter Expenses\n2. Delete Expense\n3. Exit")
        choice = input("Choose: ")
        if choice == "1":
            filter_expenses()
        elif choice == "2":
            delete_expense()
        elif choice == "3":
            break
        else:
            print("Invalid choice.")
