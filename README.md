# Transport-management-systems-
class TransportService:
    def __init__(self, name, price):
        self.name = name
        self.price = price

  def calculate_cost(self):
        return self.price
class TaxiService(TransportService):
    def calculate_cost(self):
        discount = 0.10
        return self.price - (self.price* discount)
class MotorbikeService(TransportService):
    def calculate_cost(self):
        return self.price


class PackageDeliveryService(TransportService):
    def calculate_cost(self):
        discount = 0.20
        return self.price - (self.price * discount)
class Payment:
    def pay(self, amount, details=None):
        pass
class MpesaPayment(Payment):
    def pay(self, amount, details=None):
        print(f"Payment of KES {amount} successful via M-Pesa. Phone number: {details}")
class CardPayment(Payment):
    def pay(self, amount, details=None):
        print(f"Payment of KES {amount} successful via Card. Card number: {details}")

transport_fares = []

def add_customer():
    customer_id = input("Enter Customer ID: ")
    name = input("Enter Customer Name: ")

print("\nSelect Transport Service:")
    print("1. Taxi (KES 2000 - 10% discount)")
    print("2. Motorbike (KES 500)")
    print("3. Package Delivery (KES 3000 - 20% discount)")

choice = input("Enter choice: ")

if choice == "1":
        service = TaxiService("Taxi", 2000)
        discount_percentage = 10
    elif choice == "2":
        service = MotorbikeService("Motorbike", 500)
        discount_percentage = 0
    elif choice == "3":
        service = PackageDeliveryService("Package Delivery", 3000)
        discount_percentage = 20
    else:
        print("Invalid service choice.")
        return

service_price = service.price
    total_cost = service.calculate_cost()

print("\nSelect Payment Method:")
    print("1. Mpesa")
    print("2. Card")
    pay_choice = input("Enter choice: ")

  if pay_choice == "1":
        payment = MpesaPayment()
        payment_method = "Mpesa"
        details = input("Enter Mpesa phone number: ")
    elif pay_choice == "2":
        payment = CardPayment()
        payment_method = "Card"
        details = input("Enter Card number: ")
    else:
        print("Invalid payment option.")
        return

  payment.pay(total_cost, details)
 transport_fare = {
        "customer_id": customer_id,
        "name": name,
        "service": service.name,
        "service_price": service_price,
        "discount": f"{discount_percentage}%",
        "total_fare": total_cost,
        "payment_method": payment_method
    }

transport_fares.append(transport_fare)
    print("Total fare recorded successfully.\n")

def view_transport_fares():
    if not transport_fares:
        print("No transport fares available.")
        return

for fare in transport_fares:
        print(fare)
def search_transport_fare():
    cid = input("Enter Customer ID to search: ")
    for fare in transport_fares:
        if fare["customer_id"] == cid:
            print(fare)
            return
    print("Transport fare not found.")
def update_transport_fare():
    cid = input("Enter Customer ID to update: ")
    for fare in transport_fares:
        if fare["customer_id"] == cid:
            new_name = input("Enter new customer name: ")
            fare["name"] = new_name
            print("Transport fare updated successfully.")
            return
    print("Transport fare not found.")


# ---------- Main Menu ----------
def main_menu():
    while True:
print("\n===== TRANSPORTMANAGEMENT SYSTEM =====")
       print("1. Add New Transport Fare")
        print("2. View All Transport Fares")
        print("3. Search Transport Fare by ID")
        print("4. Update Transport Fare")
        print("5. Exit")

  choice = input("Enter choice: ")

  if choice == "1":
            add_customer()
        elif choice == "2":
            view_transport_fares()
        elif choice == "3":
            search_transport_fare()
        elif choice == "4":
            update_transport_fare()
        elif choice == "5":
            print("Exiting the system.")
            break
        else:
            print("Invalid choice. Try again.")


main_menu()
