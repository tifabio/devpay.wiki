```mermaid
C4Context

Person(customer, "Customer")
Person(shopkeeper, "Shopkeeper")
System(devpay, "DevPay")

BiRel(customer, devpay, "Can receive/transfer")
Rel(devpay, shopkeeper, "Can receive")

UpdateLayoutConfig($c4ShapeInRow="2")
```
Reference: https://mermaid.js.org/syntax/c4c.html
