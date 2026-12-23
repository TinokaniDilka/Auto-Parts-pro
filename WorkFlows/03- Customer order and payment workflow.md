# Customer Order & Payment Workflow

This diagram illustrates the customer shopping journey, including product browsing, cart management, checkout, inventory validation, order creation, PayHere payment processing, order management and delivery.

## Workflow Diagram

```mermaid
flowchart TD
    Browse["Browse product catalog and product details"] --> Cart["Add/update/remove cart items"]
    Cart --> CartStorage["CartContext persists cart in localStorage"]
    CartStorage --> SignedIn{"Signed in?"}
    SignedIn -->|no| Login["Login or register as customer"]
    Login --> Checkout["Checkout: shipping details, discount, payment method"]
    SignedIn -->|yes| Checkout

    Checkout --> CreateOrder["POST /api/orders"]
    CreateOrder --> OrderController["orderController creates preliminary Order;<br/>loads Products and Inventory"]
    OrderController --> StockCheck{"Products exist and available inventory is sufficient?"}
    StockCheck -->|no| AutoCancel["Save cancelled Order; return 400 with error"]
    StockCheck -->|yes| Calculate["Calculate product prices, discount,<br/>shipping and total"]
    Calculate --> Reserve["Save pending Order;<br/>increase Inventory.reservedStock"]
    Reserve --> OrderDB[("Order, Product, Inventory collections")]
    Reserve --> Method{"Payment method?"}

    Method -->|cash on delivery or bank transfer| Unpaid["Return order; payment popup skipped"]
    Method -->|card| HashAPI["POST /api/payments/order-hash"]
    HashAPI --> HashController["Verify order ownership and unpaid status;<br/>save PayHere ID and generate hash"]
    HashController --> OrderDB
    HashController --> PayHere["Open PayHere popup"]
    PayHere -->|completed| PopupConfirm["POST /api/payments/confirm"]
    PopupConfirm --> PopupUpdate["Mark payment complete;<br/>confirm order if still pending"]
    PopupUpdate --> OrderDB
    PayHere -->|dismissed| LaterPayment["Order remains saved for later payment;<br/>cart is cleared"]
    PayHere -->|SDK error| PayError["Show payment error"]
    PayHere -->|server notification| Webhook["POST /api/payments/notify"]
    Webhook --> Signature{"PayHere signature valid?"}
    Signature -->|no| InvalidSig["400 invalid signature"]
    Signature -->|yes| WebhookStatus{"Payment status code?"}
    WebhookStatus -->|success| Paid["Mark payment completed;<br/>confirm pending order"]
    WebhookStatus -->|failed/cancelled| Failed["Mark payment failed"]
    Paid --> OrderDB
    Failed --> OrderDB

    Unpaid --> CustomerOrders["GET /api/orders/myorders"]
    PopupUpdate --> CustomerOrders
    LaterPayment --> CustomerOrders
    CustomerOrders --> Detail["GET /api/orders/:id"]
    Detail --> Actions{"Customer order action"}
    Actions -->|retry card payment| HashAPI
    Actions -->|cancel, if order not delivered/cancelled| CancelAPI["PUT /api/orders/:id/cancel"]
    CancelAPI --> Release["Cancel order; release reserved inventory<br/>for eligible prior statuses"]
    Release --> OrderDB
    Actions -->|request return for delivered order| ReturnAPI["PUT /api/orders/:id/return"]
    ReturnAPI --> ReturnStatus["Save returnStatus=requested and reason"]
    ReturnStatus --> OrderDB
    Actions -->|download invoice| Invoice["GET /api/orders/:id/invoice<br/>PDF response"]

    DeliveryOutcome["Delivery worker marks order delivered"] --> Delivered["Set deliveredAt and paymentStatus completed"]
    Delivered --> OrderDB

    EmptyCart["Cart cleared after successful card callback<br/>or non-card order creation"]
    PopupUpdate --> EmptyCart
    Unpaid --> EmptyCart
    LaterPayment --> EmptyCart

    ErrorResponse["Errors: 400 invalid items/stock; 401 missing or invalid JWT;<br/>403 unauthorized; 404 missing order; 500 controller/server error"]
    AutoCancel --> ErrorResponse
    HashController -->|owner, order, or configuration error| ErrorResponse
    PopupConfirm -->|authorization or lookup error| ErrorResponse
    Webhook -->|unknown payment ID or server error| ErrorResponse
    CancelAPI -->|invalid state or unauthorized| ErrorResponse
    ReturnAPI -->|not delivered or unauthorized| ErrorResponse

    Legend["Green: implemented | Amber: partial/inconsistent | Red: missing workflow"]
    classDef implemented fill:#e7f6ec,stroke:#27864a,color:#153b22;
    classDef partial fill:#fff4d6,stroke:#b7791f,color:#4f3510;
    classDef missing fill:#fde8e7,stroke:#c0392b,color:#541a15;
    class Browse,Cart,CartStorage,SignedIn,Login,Checkout,CreateOrder,OrderController,StockCheck,Calculate,Reserve,OrderDB,Method,Unpaid,HashAPI,HashController,PayHere,PopupConfirm,PopupUpdate,LaterPayment,PayError,Webhook,Signature,InvalidSig,WebhookStatus,Paid,Failed,CustomerOrders,Detail,Actions,CancelAPI,Release,ReturnAPI,ReturnStatus,Invoice,DeliveryOutcome,Delivered,EmptyCart,ErrorResponse,Legend implemented;
    class ReturnAPI,ReturnStatus partial;
```
