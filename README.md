

**Case Study Submission**

**Candidate:** Mahesh Rakte  
**Role:** Backend / Software Engineering Intern  
**Tech Stack:** Python, Flask

---

## Overview

This repository contains my solution to the **StockFlow Inventory Management System** case study.  
The goal was not only to implement features  but to demonstrate production thinking  data integrity, and the ability to work with incomplete requirements.

---

## Part 1: Code Review & Debugging

### Issues Identified

#### Technical Issues

- ❌ No input validation for request payload
- ❌ No transaction handling (partial database writes possible)
- ❌ SKU uniqueness not enforced
- ❌ Price stored as float instead of decimal
- ❌ Inventory tightly coupled to product creation
- ❌ No error handling or meaningful HTTP status codes

#### Business Logic Issues

- ❌ Product incorrectly associated with a single warehouse
- ❌ Inventory creation assumed mandatory
- ❌ Negative or missing quantities not handled
- ❌ Warehouse existence not validated

#### Impact in Production

- 🚨 Inconsistent inventory data
- 🚨 Duplicate SKUs causing reporting failures
- 🚨 Orphaned products without stock
- 🚨 Incorrect pricing due to float precision
- 🚨 False success responses despite failures

---

### Corrected Implementation

**Key improvements:**

- ✅ Atomic database transaction
- ✅ Decimal-safe pricing
- ✅ Optional inventory creation
- ✅ Proper error handling
- ✅ REST-compliant status codes

```python
from decimal import Decimal
from sqlalchemy.exc import IntegrityError

@app.route('/api/products', methods=['POST'])
def create_product():
    data = request.json or {}

    required_fields = ['name', 'sku', 'price']
    for field in required_fields:
        if field not in data:
            return {"error": f"{field} is required"}, 400

    try:
        price = Decimal(str(data['price']))
    except:
        return {"error": "Invalid price format"}, 400

    try:
        with db.session.begin():
            product = Product(
                name=data['name'],
                sku=data['sku'],
                price=price
            )
            db.session.add(product)
            db.session.flush()

            if data.get('warehouse_id') and data.get('initial_quantity', 0) > 0:
                inventory = Inventory(
                    product_id=product.id,
                    warehouse_id=data['warehouse_id'],
                    quantity=data['initial_quantity']
                )
                db.session.add(inventory)

        return {"message": "Product created", "product_id": product.id}, 201

    except IntegrityError:
        return {"error": "SKU already exists"}, 409
    except Exception:
        return {"error": "Unexpected error"}, 500
```

---

## Part 2: Database Design

### Schema Overview

```
companies (
  id PK,
  name,
  created_at
)

warehouses (
  id PK,
  company_id FK,
  name,
  location
)

products (
  id PK,
  company_id FK,
  name,
  sku UNIQUE,
  price DECIMAL(10,2),
  product_type,
  created_at
)

inventory (
  id PK,
  product_id FK,
  warehouse_id FK,
  quantity,
  updated_at
)

inventory_movements (
  id PK,
  product_id FK,
  warehouse_id FK,
  change_qty,
  reason,
  created_at
)

suppliers (
  id PK,
  name,
  contact_email
)

product_suppliers (
  product_id FK,
  supplier_id FK
)

product_bundles (
  bundle_id FK,
  component_product_id FK,
  quantity
)

sales (
  id PK,
  product_id FK,
  warehouse_id FK,
  quantity,
  created_at
)
```

### Design Decisions

- ✅ Inventory separated from Product to support multiple warehouses
- ✅ Inventory movements table for auditability and traceability
- ✅ SKU uniqueness constraint for platform-wide integrity
- ✅ Bundle self-referencing table for flexible composition
- ✅ Strategic indexing on SKU and (product_id, warehouse_id)

---

## Part 3: Low-Stock Alerts API

### Endpoint

```
GET /api/companies/{company_id}/alerts/low-stock
```

### Assumptions

- Recent sales = last **30 days**
- Threshold varies by **product type**
- Days until stockout = **current_stock / average daily sales**
- **First supplier** is used for reordering

### Implementation

```python
@app.route('/api/companies/<int:company_id>/alerts/low-stock')
def low_stock_alerts(company_id):
    alerts = []

    inventories = db.session.query(Inventory)\
        .join(Product)\
        .join(Warehouse)\
        .filter(Warehouse.company_id == company_id)\
        .all()

    for inv in inventories:
        avg_sales = get_avg_daily_sales(inv.product_id, inv.warehouse_id)

        if avg_sales == 0:
            continue

        threshold = get_threshold(inv.product.product_type)

        if inv.quantity < threshold:
            days_left = int(inv.quantity / avg_sales)
            supplier = inv.product.suppliers[0] if inv.product.suppliers else None

            alerts.append({
                "product_id": inv.product.id,
                "product_name": inv.product.name,
                "sku": inv.product.sku,
                "warehouse_id": inv.warehouse.id,
                "warehouse_name": inv.warehouse.name,
                "current_stock": inv.quantity,
                "threshold": threshold,
                "days_until_stockout": days_left,
                "supplier": {
                    "id": supplier.id,
                    "name": supplier.name,
                    "contact_email": supplier.contact_email
                } if supplier else None
            })

    return {
        "alerts": alerts,
        "total_alerts": len(alerts)
    }
```

### Edge Cases Considered

- ✅ Products with no recent sales
- ✅ Division by zero
- ✅ Products without suppliers
- ✅ Multi-warehouse stock handling
- ✅ Empty alert responses

---

