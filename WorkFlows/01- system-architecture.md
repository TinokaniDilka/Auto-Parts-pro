# Overall System Architecture

This diagram illustrates the communication between the frontend, backend, database, authentication middleware and external payment service.

```mermaid
flowchart TD
    Browser["Browser"]
    React["React/Vite UI<br/>Storefront, customer pages, admin and role dashboards"]
    LocalState["Browser localStorage<br/>JWT, user data, cart"]
    Axios["Axios client<br/>/api base URL; Bearer token; multipart uploads"]
    Express["Express server<br/>CORS, JSON and form parsing"]
    Routes["API routes<br/>/auth, /products, /orders, /payments, /bookings,<br/>/services, /inventory, /suppliers, /reviews, /warranty, /wishlist"]
    Guards["Auth middleware<br/>JWT protect; admin and supplier role checks"]
    Controllers["Controllers<br/>business rules, validation, reads/writes"]
    Mongoose["Mongoose models<br/>User, Product, Order, Booking, Inventory,<br/>Supplier, StockRequest, Review, Warranty, Service"]
    Mongo[("MongoDB")]
    Uploads["Static /uploads<br/>product and warranty images"]
    PayHere["PayHere<br/>card payment popup and server notification"]
    Failure["Error responses<br/>401/403 auth; 400 validation; 404 missing records;<br/>500 controller or Express error handler"]
    DbStartup["DB startup<br/>connects using MONGODB_URI; retries up to 3 times"]

    Browser --> React
    React <--> LocalState
    React --> Axios
    Axios --> Express
    Express --> Routes
    Routes --> Guards
    Guards --> Controllers
    Controllers --> Mongoose
    Mongoose --> Mongo
    Controllers -->|successful JSON or file response| Axios
    Guards -->|401 or 403| Failure
    Controllers -->|400, 404, or 500| Failure
    Express -->|uncaught error| Failure
    Failure --> Axios
    Express --> Uploads
    React -->|image URL| Uploads
    Controllers -->|order payment hash and webhook updates| PayHere
    PayHere -->|notify endpoint| Routes
    DbStartup --> Mongo

    LegendImplemented["Implemented path"]
    LegendPartial["Partial / inconsistent"]
    LegendMissing["Missing UI integration"]
    classDef implemented fill:#e7f6ec,stroke:#27864a,color:#153b22;
    classDef partial fill:#fff4d6,stroke:#b7791f,color:#4f3510;
    classDef missing fill:#fde8e7,stroke:#c0392b,color:#541a15;
    class React,Axios,Express,Routes,Guards,Controllers,Mongoose,Mongo,Uploads,PayHere,DbStartup,Failure implemented;
    class LegendImplemented implemented;
    class LegendPartial partial;
    class LegendMissing missing;
```
