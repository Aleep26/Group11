# Functional requirements

## FR1 Search and Filter Flight

The system shall allow a passenger to look for available flights based on route, date, passenger count and optional filters.

- Input: Origin, destination, date, passenger count, optional filters
- Output: A list of matching flights
- Rules: Search inputs must be valid. Filters are optional. The passenger may search again if no flight matches.

## FR2 Select Flight and Seat

The system shall allow a passenger to choose a flight and reserve an unoccupied seat on the cabin map for each passenger.

- Input: Selected flight and seat numbers
- Output: Selected seats, temporarily locked
- Rules: Only a valid and unoccupied seat can be chosen. Two passengers cannot choose the same seat.

## FR3 Passenger Details and Add-ons

The system shall record validated traveller information and optional baggage or meal services.

- Input: Name, passport or IC number, date of birth, email, phone, optional add-ons
- Output: Saved passenger details and total add-on cost
- Rules: Required details must be valid. Add-ons are optional.

## FR4 Payment and Confirmation

The system shall process payment of the total fare, verify the payment status and issue a booking reference.

- Input: Payment method and payment details
- Output: A confirmed booking and a booking reference
- Rules: A booking is confirmed only after successful payment. Locked seats are released if the passenger does not retry a failed payment.

## FR5 View, Manage or Cancel Booking

The system shall allow a passenger to retrieve an existing booking to review details, update contact details or cancel within policy rules.

- Input: Booking reference, email and chosen action
- Output: Booking details, updated contact details or a cancelled booking
- Rules: Cancellation is allowed only more than 24 hours before departure.


