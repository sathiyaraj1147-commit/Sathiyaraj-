# calculator.py
"""
Simple CLI Calculator
- Supports: addition, subtraction, multiplication, division
- Uses functions per operation
- Loops until user chooses to exit
"""

def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    if b == 0:
        raise ZeroDivisionError("Cannot divide by zero.")
    return a / b

def get_number(prompt):
    """Prompt the user until they provide a valid number (int or float)."""
    while True:
        s = input(prompt).strip()
        try:
            # accept integer or float
            if '.' in s:
                return float(s)
            else:
                return int(s)
        except ValueError:
            print("Invalid number. Please enter a valid integer or decimal (e.g. 3 or 4.5).")

def choose_operation():
    """Show menu and get a valid operation choice from user."""
    print("\nChoose operation:")
    print("  1. Add (+)")
    print("  2. Subtract (-)")
    print("  3. Multiply (*)")
    print("  4. Divide (/)")
    print("  5. Exit")
    while True:
        choice = input("Enter choice (1/2/3/4/5): ").strip()
        if choice in ('1','2','3','4','5'):
            return choice
        print("Invalid choice. Please enter 1, 2, 3, 4 or 5.")

def main():
    print("=== Simple CLI Calculator ===")
    while True:
        choice = choose_operation()

        if choice == '5':
            print("Goodbye! 👋")
            break

        # get operands
        a = get_number("Enter the first number: ")
        b = get_number("Enter the second number: ")

        try:
            if choice == '1':
                result = add(a, b)
                op = '+'
            elif choice == '2':
                result = subtract(a, b)
                op = '-'
            elif choice == '3':
                result = multiply(a, b)
                op = '*'
            elif choice == '4':
                result = divide(a, b)
                op = '/'
            else:
                # shouldn't reach here
                print("Unknown operation.")
                continue

            # Print in readable format. Use float formatting if needed.
            print(f"\nResult: {a} {op} {b} = {result}\n")

        except ZeroDivisionError as zde:
            print("Error:", zde)
        except Exception as e:
            print("An unexpected error occurred:", e)

if __name__ == "__main__":
    main()