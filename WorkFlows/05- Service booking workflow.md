# 05. Service Booking Workflow

This diagram illustrates how customers browse available services, request bookings, and manage appointments. It also explains how administrators review booking requests, assign schedules and technicians, and update booking statuses.

## Workflow Diagram

```mermaid
flowchart TD
    Visitor["Browse services and packages"] --> ServicesAPI["GET /api/services and /api/services/packages"]
    ServicesAPI --> ServiceController["serviceController reads active Service records"]
    ServiceController --> ServiceDB[("Service collection")]
    Visitor --> BookAction["Select service and request booking"]
    BookAction --> SignedIn{"Signed in?"}
    SignedIn -->|no| Login["Login or register"]
    Login --> BookingForm["Enter vehicle details, requested date/time and notes"]
    SignedIn -->|yes| BookingForm

    BookingForm --> SlotAPI["GET /api/bookings/slots/:serviceId/:date"]
    SlotAPI --> SlotLookup["bookingController finds scheduled slots<br/>for confirmed/in-progress bookings"]
    SlotLookup --> SlotResult["Return available predefined time slots"]
    SlotResult --> BookingForm

    BookingForm --> CreateAPI["POST /api/bookings"]
    CreateAPI --> CreateCheck{"Service exists and requested date provided?"}
    CreateCheck -->|no| BookingError["404 service not found or 400 requested date required"]
    CreateCheck -->|yes| Price["Calculate price using vehicle-specific price<br/>or service base price"]
    Price --> SaveBooking["Save pending Booking with customer, vehicle and request"]
    SaveBooking --> BookingDB[("Booking collection")]

    BookingDB --> CustomerBookings["GET /api/bookings/mybookings"]
    CustomerBookings --> CustomerAction{"Customer action"}
    CustomerAction -->|cancel, unless completed/cancelled| Cancel["PUT /api/bookings/:id/cancel"]
    Cancel --> CancelCheck{"Owner or admin, and cancellable status?"}
    CancelCheck -->|no| CancelError["403 unauthorized or 400 cannot cancel"]
    CancelCheck -->|yes| SaveCancel["Set cancelled status and reason"]
    SaveCancel --> BookingDB
    CustomerAction -->|review after completion| Review["POST /api/reviews"]
    Review --> ReviewCheck{"Completed booking and no prior service review?"}
    ReviewCheck -->|no| ReviewError["Reject ineligible/duplicate review"]
    ReviewCheck -->|yes| ReviewSave["Save review pending admin approval"]
    ReviewSave --> ReviewDB[("Review collection")]

    Admin["Admin dashboard"] --> AdminList["GET /api/bookings"]
    AdminList --> BookingDB
    AdminList --> AdminUpdate["PUT /api/bookings/:id/status"]
    AdminUpdate --> ConfirmCheck{"Admin sets status to confirmed?"}
    ConfirmCheck -->|no| StatusSave["Save status, notes, technician;<br/>completed sets completedAt"]
    ConfirmCheck -->|yes| SlotRequired{"Scheduled date/time provided?"}
    SlotRequired -->|no| ScheduleError["400 scheduled date and time required"]
    SlotRequired -->|yes| Conflict{"Another confirmed/in-progress booking<br/>uses same service, date and time?"}
    Conflict -->|yes| ConflictError["400 time slot already booked"]
    Conflict -->|no| ConfirmBooking["Save confirmed status and assigned schedule"]
    StatusSave --> BookingDB
    ConfirmBooking --> BookingDB

    BookingPaymentEndpoint["Partial: backend exposes POST /api/payments/hash<br/>and booking payment confirmation/webhook handlers"]
    NoBookingPaymentUI["Missing UI integration: current Services page does not call<br/>the booking payment endpoint"]
    BookingPaymentEndpoint -.-> NoBookingPaymentUI

    SlotMismatch["Partial: slot lookup uses admin-assigned scheduled slots;<br/>customer requests are stored separately as requestedDate/requestedTime"]
    ErrorPath["Other API/controller errors return 500 JSON;<br/>auth failures return 401/403"]

    Legend["Green: implemented | Amber: partial/inconsistent | Red: missing UI integration"]
    classDef implemented fill:#e7f6ec,stroke:#27864a,color:#153b22;
    classDef partial fill:#fff4d6,stroke:#b7791f,color:#4f3510;
    classDef missing fill:#fde8e7,stroke:#c0392b,color:#541a15;
    class Visitor,ServicesAPI,ServiceController,ServiceDB,BookAction,SignedIn,Login,BookingForm,SlotAPI,SlotLookup,SlotResult,CreateAPI,CreateCheck,BookingError,Price,SaveBooking,BookingDB,CustomerBookings,CustomerAction,Cancel,CancelCheck,CancelError,SaveCancel,Review,ReviewCheck,ReviewError,ReviewSave,ReviewDB,Admin,AdminList,AdminUpdate,ConfirmCheck,StatusSave,SlotRequired,ScheduleError,Conflict,ConflictError,ConfirmBooking,ErrorPath,Legend implemented;
    class BookingPaymentEndpoint,SlotMismatch partial;
    class NoBookingPaymentUI missing;
```
