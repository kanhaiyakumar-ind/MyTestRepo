# Product Requirements Document: Car Rental and Management Platform

## 1. Overview

Build a web application that allows customers to discover available rental cars, create bookings, manage reservations, and complete payments. It also provides administrators and fleet managers with tools to manage vehicles, locations, pricing, availability, and bookings.

## 2. Goals

- Make it possible to search for cars and complete a rental booking online.
- Prevent double bookings through clear vehicle availability rules.
- Give customers a single place to view and manage reservations.
- Give operations staff a reliable way to manage the fleet and rental lifecycle.
- Establish a responsive, accessible foundation for future mobile and payment integrations.

## 3. Users

| Persona | Primary needs |
| --- | --- |
| Customer | Find an available vehicle, compare options, book, pay, and manage a reservation |
| Fleet manager | Add vehicles, maintain vehicle status, inspect utilization, and update availability |
| Operations agent | Review pickups and returns, resolve issues, and update booking status |
| Administrator | Manage users, locations, pricing, and operational settings |

## 4. MVP Scope

### Customer features

- Create an account and sign in.
- Search vehicles by pickup location, pickup date/time, and return date/time.
- Filter results by vehicle type, seating capacity, transmission, and price.
- View vehicle details, rental terms, price breakdown, and availability.
- Create, hold, confirm, cancel, and view reservations.
- View booking history and upcoming trips.
- Receive in-app or email confirmation after a successful booking.

### Operations features

- Manage locations and operating hours.
- Add, edit, archive, and classify vehicles.
- Assign vehicles to locations and maintenance states.
- Configure daily base prices and optional extras.
- Search and manage reservations.
- Record pickup and return, including vehicle condition and mileage.
- Monitor overdue or conflicting rentals.

### Admin features

- Manage customer, fleet-manager, operations-agent, and administrator accounts.
- Configure rental durations, cancellation rules, taxes, fees, and deposit policies.
- View fleet, reservation, and revenue summaries.

## 5. Core User Flows

1. A customer enters location and rental dates.
2. The system shows only vehicles available for the full period.
3. The customer selects a vehicle and reviews the price breakdown.
4. The customer enters driver and payment details.
5. The system validates availability again, creates the booking, and returns a confirmation.
6. Operations staff marks the vehicle collected and later returned.

## 6. Functional Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-01 | Users can register, sign in, sign out, reset passwords, and maintain a profile | P0 |
| FR-02 | Staff can create and update locations | P0 |
| FR-03 | Staff can add, edit, archive, and change vehicle status | P0 |
| FR-04 | Customers can search for available vehicles across a date range | P0 |
| FR-05 | Search results show price, type, capacity, transmission, and key features | P0 |
| FR-06 | The system calculates rental price, taxes, fees, extras, deposit, and total | P0 |
| FR-07 | The system prevents two confirmed or held bookings from overlapping for one vehicle | P0 |
| FR-08 | Customers can confirm or cancel a booking according to configured rules | P0 |
| FR-09 | Staff can record pickup and return details | P0 |
| FR-10 | Admin users can manage users and role-based permissions | P0 |
| FR-11 | The system provides email or in-app booking confirmations | P1 |
| FR-12 | Admin users can view booking, fleet, and revenue summaries | P1 |
| FR-13 | Staff can flag vehicles for maintenance and block availability | P1 |

## 7. Data Model

Initial entities:

- **User:** identity, role, profile, contact details, status
- **Location:** name, address, operating hours, status
- **Vehicle:** category, make, model, year, registration, mileage, location, status
- **VehiclePrice:** vehicle or category, daily price, start/end date
- **Booking:** customer, vehicle, pickup/return location and time, status, totals
- **BookingExtra:** optional item and quantity
- **Payment:** booking, provider reference, amount, currency, status
- **VehicleCheck:** pickup or return, mileage, condition, damage notes

## 8. Booking States

`pending` -> `confirmed` -> `active` -> `completed`

- `pending`: booking created while payment or final availability validation is in progress.
- `confirmed`: reservation and payment are complete.
- `active`: vehicle has been collected.
- `completed`: vehicle has been returned and checked.
- `cancelled`: reservation ended before pickup.

No booking may move to `confirmed` or `active` unless availability validation succeeds.

## 9. Non-Functional Requirements

- **Availability:** booking and vehicle operations must tolerate temporary provider or network failures without silently confirming invalid reservations.
- **Security:** passwords, personal data, and payment information must be protected; sensitive payment data must not be stored directly.
- **Authorization:** customer, operations, fleet-manager, and administrator permissions must be enforced at the API and UI levels.
- **Responsive design:** the customer and staff interfaces must work on desktop and mobile screens.
- **Accessibility:** follow WCAG 2.1 AA practices for keyboard use, labels, focus, and contrast.
- **Performance:** a search page should return results within 2 seconds for the MVP dataset.
- **Auditability:** retain status changes, cancellations, payment states, and pickup/return records.

## 10. Validation and Acceptance Criteria

- A customer can register, search, book, and cancel a vehicle.
- A vehicle cannot be booked by overlapping confirmed or held reservations.
- Changing a vehicle to maintenance state removes it from public availability.
- Completing pickup changes the booking to `active`; completing return changes it to `completed`.
- Users can only access operations or administration features if their role permits it.
- Prices and totals include the selected rental period, extras, taxes, fees, and deposit.
- The application is responsive and can be navigated by keyboard.

## 11. Out of Scope for MVP

- Real-time GPS tracking
- Driver identity verification
- Multi-language and multi-currency support
- Native iOS and Android applications
- Dynamic insurance underwriting
- Third-party fleet telematics
- Autonomous fraud detection

## 12. Suggested Technical Architecture

- Web frontend: React and TypeScript
- API: REST or GraphQL with typed request/response models
- Database: relational database
- Authentication: hosted identity provider or secure server-managed sessions
- Payments: external payment provider with hosted checkout or tokenization
- Email: transactional email provider
- Deployment: separate frontend, API, and database environments

The final stack may be adjusted during implementation discovery, but the domain and acceptance rules above should remain stable.
