# Python_Capstone_Project
from datetime import date, timedelta

import matplotlib.pyplot as plt


# ----------------------------------------------------------------------
# 1. CUSTOM EXCEPTIONS
# ----------------------------------------------------------------------
class OutOfStockError(Exception):
    """Raised when a sale asks for more units than are in stock."""

    def __init__(self, name, requested, available):
        self.name = name
        self.requested = requested
        self.available = available
        super().__init__(
            f"Out of stock: '{name}' - requested {requested}, "
            f"only {available} available."
        )


class ExpiredProductError(Exception):
    """Raised when someone tries to sell an expired perishable product."""


# ----------------------------------------------------------------------
# 2. PRODUCT CLASSES
# ----------------------------------------------------------------------
class Product:
    """A normal (non-perishable) product."""

    def __init__(self, product_id, name, price, quantity,
                 reorder_level=10, reorder_qty=30, units_sold=0):
        self.product_id = product_id
        self.name = name
        self.price = price
        self.quantity = quantity            # units currently in stock
        self.reorder_level = reorder_level  # alert when stock <= this
        self.reorder_qty = reorder_qty      # how many to order again
        self.units_sold = units_sold        # total units sold so far

    def stock_value(self):
        """Money tied up in this product's stock."""
        return self.price * self.quantity

    def is_low_stock(self):
        return self.quantity <= self.reorder_level

    def sell(self, qty):
        """Sell qty units. Raises OutOfStockError if not enough stock."""
        if qty <= 0:
            raise ValueError("Quantity must be greater than 0.")
        if qty > self.quantity:
            raise OutOfStockError(self.name, qty, self.quantity)
        self.quantity -= qty
        self.units_sold += qty

    def restock(self, qty):
        if qty <= 0:
            raise ValueError("Restock quantity must be greater than 0.")
        self.quantity += qty

    def kind(self):
        return "Normal"

    def __str__(self):
        return (f"{self.product_id:<5}{self.name:<18}{self.kind():<11}"
                f"Rs.{self.price:<8.2f}{self.quantity:<7}{self.units_sold:<6}")


class PerishableProduct(Product):
    """A product with an expiry date (milk, bread, etc.)."""

    def __init__(self, product_id, name, price, quantity, expiry_date,
                 reorder_level=10, reorder_qty=30, units_sold=0):
        super().__init__(product_id, name, price, quantity,
                         reorder_level, reorder_qty, units_sold)
        self.expiry_date = expiry_date

    def is_expired(self):
        return date.today() > self.expiry_date

    def days_to_expiry(self):
        return (self.expiry_date - date.today()).days

    def sell(self, qty):
        """Overridden: refuse to sell expired goods, then use normal sell."""
        if self.is_expired():
            raise ExpiredProductError(
                f"'{self.name}' expired on {self.expiry_date}. Cannot sell."
            )
        super().sell(qty)

    def kind(self):
        return "Perishable"


# ----------------------------------------------------------------------
# 3. INVENTORY (manages all products)
# ----------------------------------------------------------------------
class Inventory:
    def __init__(self):
        self.products = {}  # product_id -> Product object

    # ---- basic operations ----
    def add_product(self, product):
        if product.product_id in self.products:
            raise ValueError(f"Product ID {product.product_id} already exists.")
        self.products[product.product_id] = product

    def get(self, product_id):
        if product_id not in self.products:
            raise KeyError(f"No product with ID {product_id}.")
        return self.products[product_id]

    def sell(self, product_id, qty):
        self.get(product_id).sell(qty)

    def restock(self, product_id, qty):
        self.get(product_id).restock(qty)

    def show_all(self):
        print(f"\n{'ID':<5}{'Name':<18}{'Type':<11}{'Price':<11}"
              f"{'Stock':<7}{'Sold':<6}")
        print("-" * 58)
        for p in self.products.values():
            print(p)

    # ---- alerts ----
    def low_stock_alerts(self):
        return [p for p in self.products.values() if p.is_low_stock()]

    def reorder_alerts(self):
        """Low-stock items with how many to order and the estimated cost."""
        alerts = []
        for p in self.low_stock_alerts():
            alerts.append((p, p.reorder_qty, p.reorder_qty * p.price))
        return alerts

    def expiry_alerts(self, within_days=7):
        """Expired items and items expiring soon."""
        expired, soon = [], []
        for p in self.products.values():
            if isinstance(p, PerishableProduct):
                if p.is_expired():
                    expired.append(p)
                elif p.days_to_expiry() <= within_days:
                    soon.append(p)
        return expired, soon

    def print_alerts(self):
        print("\n===== ALERTS =====")
        low = self.low_stock_alerts()
        print("\nLow-stock items:")
        if not low:
            print("  None. All stock levels are healthy.")
        for p in low:
            print(f"  ! {p.name}: {p.quantity} left (reorder level {p.reorder_level})")

        print("\nReorder suggestions:")
        reorders = self.reorder_alerts()
        if not reorders:
            print("  Nothing to reorder.")
        for p, qty, cost in reorders:
            print(f"  -> Order {qty} x {p.name}  (approx. Rs.{cost:.2f})")

        expired, soon = self.expiry_alerts()
        print("\nExpired items:")
        if not expired:
            print("  None.")
        for p in expired:
            print(f"  X {p.name} expired on {p.expiry_date}")

        print("\nExpiring within 7 days:")
        if not soon:
            print("  None.")
        for p in soon:
            print(f"  ~ {p.name} expires in {p.days_to_expiry()} day(s)")

    # ---- analytics ----
    def classify_movement(self):
        """Fast-moving = units_sold >= average units sold. Else slow-moving."""
        if not self.products:
            return [], [], 0
        total = sum(p.units_sold for p in self.products.values())
        average = total / len(self.products)
        fast = [p for p in self.products.values() if p.units_sold >= average]
        slow = [p for p in self.products.values() if p.units_sold < average]
        return fast, slow, average

    def print_movement_report(self):
        fast, slow, average = self.classify_movement()
        print(f"\n===== FAST vs SLOW MOVING (average sold = {average:.1f}) =====")
        print("\nFast-moving:")
        for p in sorted(fast, key=lambda x: x.units_sold, reverse=True):
            print(f"  + {p.name:<18} sold {p.units_sold}")
        print("\nSlow-moving:")
        for p in sorted(slow, key=lambda x: x.units_sold):
            print(f"  - {p.name:<18} sold {p.units_sold}")

    def stock_value_summary(self):
        print("\n===== STOCK VALUE SUMMARY =====")
        total = 0
        normal_total = 0
        perishable_total = 0
        for p in self.products.values():
            value = p.stock_value()
            total += value
            if isinstance(p, PerishableProduct):
                perishable_total += value
            else:
                normal_total += value
            print(f"  {p.name:<18} {p.quantity:>4} x Rs.{p.price:<8.2f} = Rs.{value:>10.2f}")
        print("  " + "-" * 50)
        print(f"  Normal products total     : Rs.{normal_total:.2f}")
        print(f"  Perishable products total : Rs.{perishable_total:.2f}")
        print(f"  TOTAL STOCK VALUE         : Rs.{total:.2f}")
        if self.products:
            top = max(self.products.values(), key=lambda x: x.stock_value())
            print(f"  Highest-value item        : {top.name} (Rs.{top.stock_value():.2f})")

    def plot_price_vs_sold(self, filename="price_vs_units_sold.png"):
        """Scatter plot: price (x) vs units sold (y)."""
        if not self.products:
            print("No products to plot.")
            return
        normal = [p for p in self.products.values()
                  if not isinstance(p, PerishableProduct)]
        perish = [p for p in self.products.values()
                  if isinstance(p, PerishableProduct)]

        plt.figure(figsize=(9, 6))
        plt.scatter([p.price for p in normal], [p.units_sold for p in normal],
                    color="tab:blue", s=80, label="Normal")
        plt.scatter([p.price for p in perish], [p.units_sold for p in perish],
                    color="tab:orange", s=80, marker="^", label="Perishable")

        for p in self.products.values():
            plt.annotate(p.name, (p.price, p.units_sold),
                         textcoords="offset points", xytext=(6, 6), fontsize=8)

        _, _, average = self.classify_movement()
        plt.axhline(average, color="gray", linestyle="--",
                    label=f"Average sold ({average:.0f})")
        plt.title("Price vs Units Sold")
        plt.xlabel("Price (Rs.)")
        plt.ylabel("Units sold")
        plt.legend()
        plt.grid(alpha=0.3)
        plt.tight_layout()
        plt.savefig(filename, dpi=150)
        print(f"Chart saved as '{filename}'.")
        try:
            plt.show()
        except Exception:
            pass  # no display available; the saved file is enough
        plt.close()


# ----------------------------------------------------------------------
# 4. SAMPLE DATA
# ----------------------------------------------------------------------
def load_sample_data(inv):
    today = date.today()
    items = [
        Product(101, "Rice 5kg", 320, 40, 10, 30, units_sold=85),
        Product(102, "Sugar 1kg", 48, 8, 15, 50, units_sold=120),
        Product(103, "Notebook", 60, 70, 10, 40, units_sold=45),
        Product(104, "Pen Pack", 35, 5, 10, 60, units_sold=150),
        Product(105, "Face Wash", 210, 25, 8, 20, units_sold=14),
        Product(106, "Headphones", 899, 12, 5, 10, units_sold=6),
        PerishableProduct(201, "Milk 1L", 56, 6, today + timedelta(days=3),
                          15, 60, units_sold=200),
        PerishableProduct(202, "Bread", 40, 30, today + timedelta(days=2),
                          10, 40, units_sold=130),
        PerishableProduct(203, "Curd 500g", 45, 20, today - timedelta(days=1),
                          8, 25, units_sold=35),
        PerishableProduct(204, "Cheese Slices", 140, 15, today + timedelta(days=40),
                          5, 20, units_sold=18),
    ]
    for item in items:
        inv.add_product(item)


# ----------------------------------------------------------------------
# 5. INPUT HELPERS + MENU
# ----------------------------------------------------------------------
def ask_int(prompt):
    while True:
        try:
            return int(input(prompt))
        except ValueError:
            print("Please enter a whole number.")


def ask_float(prompt):
    while True:
        try:
            return float(input(prompt))
        except ValueError:
            print("Please enter a valid number.")


def add_product_menu(inv):
    try:
        pid = ask_int("Product ID: ")
        name = input("Name: ").strip()
        price = ask_float("Price: ")
        qty = ask_int("Quantity: ")
        reorder_level = ask_int("Reorder level: ")
        reorder_qty = ask_int("Reorder quantity: ")
        is_perishable = input("Perishable? (y/n): ").strip().lower() == "y"

        if is_perishable:
            days = ask_int("Days until expiry (negative if already expired): ")
            product = PerishableProduct(pid, name, price, qty,
                                        date.today() + timedelta(days=days),
                                        reorder_level, reorder_qty)
        else:
            product = Product(pid, name, price, qty, reorder_level, reorder_qty)
        inv.add_product(product)
        print(f"Added '{name}'.")
    except ValueError as e:
        print("Error:", e)


def sell_menu(inv):
    pid = ask_int("Product ID to sell: ")
    qty = ask_int("Quantity: ")
    try:
        inv.sell(pid, qty)
        print("Sale recorded.")
        product = inv.get(pid)
        if product.is_low_stock():
            print(f"  Alert: '{product.name}' is low on stock ({product.quantity} left).")
    except OutOfStockError as e:
        print("Sale failed ->", e)
    except ExpiredProductError as e:
        print("Sale blocked ->", e)
    except (KeyError, ValueError) as e:
        print("Error:", e)


def restock_menu(inv):
    pid = ask_int("Product ID to restock: ")
    qty = ask_int("Quantity to add: ")
    try:
        inv.restock(pid, qty)
        print("Stock updated.")
    except (KeyError, ValueError) as e:
        print("Error:", e)


def main():
    inv = Inventory()
    load_sample_data(inv)

    menu = """
========= SHOP INVENTORY & STOCK MANAGER =========
 1. View all products
 2. Add a product
 3. Sell a product
 4. Restock a product
 5. View alerts (low stock / reorder / expiry)
 6. Fast vs slow moving report
 7. Stock value summary
 8. Price vs units sold (scatter plot)
 0. Exit
"""
    while True:
        print(menu)
        choice = input("Enter choice: ").strip()
        if choice == "1":
            inv.show_all()
        elif choice == "2":
            add_product_menu(inv)
        elif choice == "3":
            sell_menu(inv)
        elif choice == "4":
            restock_menu(inv)
        elif choice == "5":
            inv.print_alerts()
        elif choice == "6":
            inv.print_movement_report()
        elif choice == "7":
            inv.stock_value_summary()
        elif choice == "8":
            inv.plot_price_vs_sold()
        elif choice == "0":
            print("Goodbye!")
            break
        else:
            print("Invalid choice. Try again.")


if __name__ == "__main__":
    main()

  
           
