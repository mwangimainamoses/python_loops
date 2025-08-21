# Discount Calculator (Python)

📌 Overview
This project demonstrates the use of Python functions, conditionals, and user input handling.  
It defines a function `calculate_discount(price, discount_percent)` that calculates the final price of an item after applying a discount if the discount is **20% or higher**. Otherwise, it returns the original price.

The program then:
1. Prompts the user to enter the original price of an item.
2. Prompts the user to enter the discount percentage.
3. Applies the discount logic.
4. Prints the final price.

---

📝 Code Explanation

Function
python
def calculate_discount(price, discount_percent):
    if discount_percent >= 20:
        return price - (price * discount_percent / 100)
    else:
        return price
