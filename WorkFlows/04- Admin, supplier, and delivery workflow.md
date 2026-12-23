# 04. Admin, Supplier & Delivery Workflow

This diagram illustrates how administrators manage products, services, inventory, suppliers, orders, bookings, reviews, and warranty claims. It also shows how suppliers manage stock requests and how delivery workers handle assigned orders.

## Workflow Diagram

```mermaid
flowchart TD
    Admin["Admin dashboard"] --> AdminAuth{"Admin JWT and role valid?"}
    AdminAuth -->|no| AuthError["401/403 response"]
    AdminAuth -->|yes| AdminModules["Admin dashboard metrics and management"]

    AdminModules --> Products["Products: list/create/update, image upload,<br/>availability toggle, soft remove/restore"]
    Products --> ProductAPI["/api/products admin routes"]
    ProductAPI --> ProductDB[("Product collection")]

    AdminModules --> Services["Services: create/update/deactivate"]
    Services --> ServiceAPI["/api/services admin routes"]
    ServiceAPI --> ServiceDB[("Service collection")]

    AdminModules --> Inventory["Inventory: stock adjustment, alerts,<br/>report, logs"]
    Inventory --> InventoryAPI["/api/inventory routes"]
    InventoryAPI --> InventoryDB[("Inventory and InventoryLog collections")]
    InventoryAPI --> ProductDB

    AdminModules --> SupplierAdmin["Supplier records CRUD and account approval"]
    SupplierAdmin --> SupplierAPI["/api/suppliers routes"]
    SupplierAPI --> SupplierDB[("Supplier and User collections")]
    SupplierAdmin --> DeliveryAdmin["Review, approve, or suspend delivery accounts"]
    DeliveryAdmin --> UserAPI["/api/auth/users and /users/:id/status"]
    UserAPI --> SupplierDB

    AdminModules --> OrderAdmin["Orders: list, confirm, process, cancel"]
    OrderAdmin --> Confirm{"Admin confirms order?"}
    Confirm -->|yes| DeliveryStaff{"Approved active delivery staff available?"}
    DeliveryStaff -->|yes| AutoAssign["Assign worker with least active orders;<br/>oldest assignment breaks ties"]
    DeliveryStaff -->|no| Unassigned["Order has no automatic assignee"]
    AutoAssign --> OrderDB[("Order and User collections")]
    Unassigned --> OrderDB

    OrderAdmin --> AdminStatus{"Admin selects shipped or delivered?"}
    AdminStatus -->|yes| Status403["API returns 403; delivery personnel must update"]
    AdminStatus -->|no| AdminOrderUpdate["Save allowed status changes"]
    AdminOrderUpdate --> OrderDB

    AdminModules --> BookingAdmin["Bookings: review, assign scheduled date/time,<br/>technician and status"]
    BookingAdmin --> BookingAPI["/api/bookings admin routes"]
    BookingAPI --> BookingDB[("Booking collection")]

    AdminModules --> StockRequestAdmin["Create and manage stock requests"]
    StockRequestAdmin --> RequestAPI["/api/inventory/stock-requests"]
    RequestAPI --> RequestDB[("StockRequest collection")]
    RequestAPI --> SupplierStock["Supplier dispatch can decrement supplier Product stock"]
    SupplierStock --> ProductDB
    RequestAPI --> Receive["Receive ordered/shipped stock"]
    Receive --> InventoryAdd["Add received quantity to Inventory and Product;<br/>write inventory log"]
    InventoryAdd --> InventoryDB
    InventoryAdd --> ProductDB

    AdminModules --> ReviewsAdmin["Review moderation: approve/reject/respond/delete"]
    ReviewsAdmin --> ReviewAPI["/api/reviews admin routes"]
    ReviewAPI --> ReviewDB[("Review collection")]
    ReviewAPI --> RatingUpdate["Recalculate approved Product/Service ratings"]
    RatingUpdate --> ProductDB
    RatingUpdate --> ServiceDB

    AdminModules --> WarrantyAdmin["Warranty claims: update status/resolution/notes;<br/>record replacement history"]
    WarrantyAdmin --> WarrantyAPI["/api/warranty admin routes"]
    WarrantyAPI --> WarrantyDB[("Warranty collection")]

    SupplierRegister["Supplier registers; account awaits approval"] --> SupplierAdmin
    SupplierLogin["Approved supplier logs in"] --> SupplierDash["Supplier dashboard"]
    SupplierDash --> MyProducts["My Products: list/add/edit/delete"]
    MyProducts --> SupplierProductAPI["/api/suppliers/my/products"]
    SupplierProductAPI --> ProductDB
    SupplierDash --> SupplierRequests["Orders tab: review stock requests;<br/>approve/cancel or mark ordered"]
    SupplierRequests --> SupplierRequestAPI["/api/suppliers/my/stock-requests"]
    SupplierRequestAPI --> RequestDB
    SupplierDash --> SupplierProfile["Read/update supplier User profile"]
    SupplierProfile --> SupplierDB

    DeliveryRegister["Delivery user registers; account awaits approval"] --> DeliveryAdmin
    DeliveryLogin["Approved delivery worker logs in"] --> DeliveryDash["Delivery dashboard"]
    DeliveryDash --> Assigned["GET /api/orders/delivery/myorders"]
    Assigned --> OrderDB
    DeliveryDash --> UpdateDelivery["PUT /api/orders/:id/delivery-status"]
    UpdateDelivery --> AssignedCheck{"Order assigned to this user and status is shipped/delivered?"}
    AssignedCheck -->|no| DeliveryError["403 not assigned or 400 invalid status"]
    AssignedCheck -->|yes| DeliveryUpdate["Save status; when shipped, decrement current and reserved stock;<br/>sync Product stock"]
    DeliveryUpdate --> DeliveredCheck{"Delivered?"}
    DeliveredCheck -->|yes| PaymentComplete["Set deliveredAt and paymentStatus completed"]
    DeliveredCheck -->|no| Shipped["Keep shipped status"]
    PaymentComplete --> OrderDB
    Shipped --> OrderDB
    DeliveryUpdate --> InventoryDB
    DeliveryUpdate --> ProductDB

    SupplierGap["Partial: StockAlerts page is not in the dashboard;<br/>supplier order handler uses orderItems, unlike Order.items"]
    CatalogGap["Partial: supplier products are excluded from public listing;<br/>seed IDs use PRD-… while public listing requires PROD-…"]
    AdminUIConflict["Partial: admin UI offers shipped/delivered buttons,<br/>but the API rejects those changes"]
    ReturnGap["Missing: no dedicated admin return-resolution workflow"]

    Legend["Green: implemented | Amber: partial/inconsistent | Red: missing workflow"]
    classDef implemented fill:#e7f6ec,stroke:#27864a,color:#153b22;
    classDef partial fill:#fff4d6,stroke:#b7791f,color:#4f3510;
    classDef missing fill:#fde8e7,stroke:#c0392b,color:#541a15;
    class Admin,AdminAuth,AdminModules,Products,ProductAPI,ProductDB,Services,ServiceAPI,ServiceDB,Inventory,InventoryAPI,InventoryDB,SupplierAdmin,SupplierAPI,SupplierDB,DeliveryAdmin,UserAPI,OrderAdmin,Confirm,DeliveryStaff,AutoAssign,Unassigned,OrderDB,AdminStatus,Status403,AdminOrderUpdate,BookingAdmin,BookingAPI,BookingDB,StockRequestAdmin,RequestAPI,RequestDB,SupplierStock,Receive,InventoryAdd,ReviewsAdmin,ReviewAPI,ReviewDB,RatingUpdate,WarrantyAdmin,WarrantyAPI,WarrantyDB,SupplierRegister,SupplierLogin,SupplierDash,MyProducts,SupplierProductAPI,SupplierRequests,SupplierRequestAPI,SupplierProfile,DeliveryRegister,DeliveryLogin,DeliveryDash,Assigned,UpdateDelivery,AssignedCheck,DeliveryError,DeliveryUpdate,DeliveredCheck,PaymentComplete,Shipped,AuthError,Legend implemented;
    class SupplierGap,CatalogGap,AdminUIConflict partial;
    class ReturnGap missing;
```
