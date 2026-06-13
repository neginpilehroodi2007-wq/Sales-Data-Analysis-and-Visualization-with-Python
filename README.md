# Sales-Data-Analysis-and-Visualization-with-Python
import pandas as pd

sales_data = {
    "product_name": ["Laptop", "Phone", "Laptop", "Tablet"],
    "price": [1200, 800, 1300, 600]
}

sales_report = pd.DataFrame(sales_data)

total_revenue = sales_report["price"].sum()
print(f"Total Revenue: {total_revenue}")

average_transaction = sales_report["price"].mean()
print(f"Average Transaction: {average_transaction}")

best_sale_index = sales_report["price"].idxmax()
best_sale_record = sales_report.loc[best_sale_index]

print("\nBest Sale Details:")
print(best_sale_record)
