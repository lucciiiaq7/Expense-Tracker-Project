# Expense-Tracker-Project
# Global expenses list should be imported or shared
expenses = []

# ===============================
# CALCULATE TOTAL
# ===============================
def calculate_total():
    """Calculates total expenses."""
    if not expenses:
        print("No expenses recorded.")
        return

    total = sum(e["amount"] for e in expenses)
    print(f"\n💰 Total Expenses: ${total:.2f}")

# Optional: view expenses to see what's being summed
def view_expenses():
    if not expenses:
        print("No expenses recorded.")
        return
    for i, expense in enumerate(expenses, 1):
        print(f"{i}. {expense['category']} - ${expense['amount']:.2f} - {expense['date'].strftime('%Y-%m-%d')}")

# Test menu for this branch
if __name__ == "__main__":
    while True:
        print("\n1. View Expenses\n2. Calculate Total\n3. Exit")
        choice = input("Choose: ")
        if choice == "1":
            view_expenses()
        elif choice == "2":
            calculate_total()
        elif choice == "3":
            break
        else:
            print("Invalid choice.")
