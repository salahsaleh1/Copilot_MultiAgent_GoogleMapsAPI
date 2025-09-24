# 🤖 Copilot MultiAgent System  

Our **Copilot MultiAgent system** automates end-to-end order fulfillment with intelligence and precision.  

- The **Order Processing Agent** triggers as soon as a customer order email arrives.  
  - Extracts order details (customer, products, quantity).  
  - Creates order and order detail records.  

- The child agent **Find Warehouse Agent** is then invoked.  
  - Uses **Google Maps API** to identify the nearest warehouse with sufficient inventory.  
  - Optimizes logistics with real-time distance calculations.  

- Shipment records are automatically inserted with warehouse, date, and status.  
- The system replies to the customer with order confirmation and shipping details.  

✅ Together, these agents deliver a smooth, error-free workflow—from email to shipment—saving time, reducing manual effort, and improving customer satisfaction.  
