while True:
    print("\n=======================")
    print("  SIMPLE CALCULATOR")
    print("=======================")
    print("1. Add (+)")
    print("2. Subtract (-)")
    print("3. Multiply (*)")
    print("4. Divide (/)")
    print("5. Exit")
    print("======================")

    try:
        choice = input("Enter your choice (1-5): ")

        if choice == "5":
            print("Exiting Calculator. Goodbye!")
            break

        num1 = float(input("Enter first number: "))
        num2 = float(input("Enter second number: "))

        if choice == "1":
            result = num1 + num2
            op = "+"

        elif choice == "2":
            result = num1 - num2
            op = "-"

        elif choice == "3":
            result = num1 * num2
            op = "*"

        elif choice == "4":
            op = "/"
            if num2 == 0:
                print("Error: Cannot divide by zero!")
                continue
            result = num1 / num2 

        else:
            print("Invalid choice! Try again.")
            continue

        print(f"\nResult: {num1} {op} {num2} = {result}")

    except ValueError:
        print("Error: Please enter valid numbers!")