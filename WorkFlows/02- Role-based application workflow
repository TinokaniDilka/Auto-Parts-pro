# Role-Based Application Workflow

This diagram illustrates the registration, login, account approval and role-based navigation processes for customers, administrators, suppliers and delivery personnel in Auto Parts Pro.

## Workflow Diagram

```mermaid
flowchart TD
    Start["Visitor"] --> Register["Register as customer, supplier, or delivery"]
    Start --> Login["Login with email and password"]

    Register --> RegisterAPI["POST /api/auth/register"]
    RegisterAPI --> Auth["authController<br/>normalizes email; checks duplicate; creates User"]
    Auth --> UserDB[("User collection<br/>password bcrypt-hashed")]
    Auth --> RoleChoice{"Registration role?"}
    RoleChoice -->|customer| CustomerToken["201 with customer details and JWT"]
    RoleChoice -->|supplier| SupplierPending["201 approval-pending message; no JWT"]
    RoleChoice -->|delivery| DeliveryPending["201 approval-pending message; no JWT"]

    Login --> LoginAPI["POST /api/auth/login"]
    LoginAPI --> UserLookup["Find User and verify bcrypt password"]
    UserLookup --> Valid{"User exists and password matches?"}
    Valid -->|no| LoginError["401 invalid email or password"]
    Valid -->|yes| Approved{"Supplier or delivery account approved?"}
    Approved -->|no| PendingError["403 account pending approval"]
    Approved -->|yes| JWT["Return user details and 30-day JWT"]

    CustomerToken --> AuthState["AuthContext stores response/token"]
    JWT --> AuthState
    AuthState --> Role{"Role-based route"}
    Role -->|customer| Customer["Customer storefront and protected account pages"]
    Role -->|admin| Admin["Admin dashboard"]
    Role -->|supplier| Supplier["Supplier dashboard"]
    Role -->|delivery| Delivery["Delivery dashboard"]

    AdminSeed["Admin account provisioned by seedAdmin.js<br/>or role assigned in database"] --> Login
    Admin --> AdminTasks["Products, services, orders, bookings,<br/>inventory, suppliers, delivery accounts,<br/>reviews, warranty claims"]
    Customer --> CustomerTasks["Browse products/services; cart and checkout;<br/>orders; bookings; wishlist; reviews; warranty"]
    Supplier --> SupplierTasks["My Products; stock-request Orders tab;<br/>profile"]
    Delivery --> DeliveryTasks["View assigned orders; mark shipped/delivered"]

    SupplierPending --> AdminSupplier["Admin reviews supplier accounts"]
    AdminSupplier --> SupplierApprovalAPI["PUT /api/suppliers/:id/approve"]
    SupplierApprovalAPI --> SupplierApprove["Set User.isApproved; create/activate Supplier record"]
    SupplierApprove --> UserDB
    DeliveryPending --> AdminDelivery["Admin reviews delivery accounts"]
    AdminDelivery --> DeliveryApprovalAPI["PUT /api/auth/users/:id/status"]
    DeliveryApprovalAPI --> DeliveryApprove["Set User.isApproved"]
    DeliveryApprove --> UserDB

    SupplierPending --> FrontendPendingBug["Frontend still stores pending response as user<br/>and navigates home"]
    DeliveryPending --> FrontendPendingBug
    SupplierDashboardGap["Supplier StockAlerts page is not mounted;<br/>separate supplier order/alert handlers are inconsistent"]
    CustomerCatalogGap["Seed product IDs use PRD-…;<br/>public catalog filters for PROD-… and supplier:null"]
    ReturnGap["Returns can be requested, but no dedicated<br/>admin return-resolution workflow exists"]

    Legend["Green: implemented | Amber: partial/inconsistent | Red: missing workflow or UI wiring"]
    classDef implemented fill:#e7f6ec,stroke:#27864a,color:#153b22;
    classDef partial fill:#fff4d6,stroke:#b7791f,color:#4f3510;
    classDef missing fill:#fde8e7,stroke:#c0392b,color:#541a15;
    class Start,Register,Login,RegisterAPI,Auth,UserDB,RoleChoice,CustomerToken,LoginAPI,UserLookup,Valid,Approved,JWT,AuthState,Role,Customer,Admin,Supplier,Delivery,AdminSeed,AdminTasks,CustomerTasks,SupplierTasks,DeliveryTasks,AdminSupplier,SupplierApprovalAPI,SupplierApprove,AdminDelivery,DeliveryApprovalAPI,DeliveryApprove,LoginError,PendingError implemented;
    class FrontendPendingBug,SupplierDashboardGap,CustomerCatalogGap partial;
    class ReturnGap missing;
    class Legend implemented;
```
