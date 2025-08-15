# Calculate Discount Program

## 📌 Overview
This Python program calculates the final price of an item after applying a discount.  
The discount is **only applied if it is 20% or higher**; otherwise, the original price is returned.

## 🛠 Features
- Prompts the user to enter:
  - The original price of the item
  - The discount percentage
- Applies the discount only if it is **20% or higher**
- Displays the final price after applying the discount or the original price if no discount is applied
- Handles invalid inputs (non-numeric values) gracefully

## 📂 Function Details
```python
def calculate_discount(price, discount_percent):
    """
