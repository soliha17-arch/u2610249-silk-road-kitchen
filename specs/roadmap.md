# Roadmap

Phases are small: each one is a slice of the app that can be built, checked
and merged on its own.

## Phase 1 — Home screen
- [ ] Remove the example code of the Expo template (`npm run reset-project`)
- [ ] Tab bar with Home, Menu and My Bookings
- [ ] Home screen as in `docs/wireframes/`: restaurant name, photo, opening
      hours, "Book a table" and "View menu" buttons

## Phase 2 — Menu
- [ ] Mock data for menu items, following the `MenuItem` class
- [ ] Menu screen grouped by category, with photo, name and price in UZS
- [ ] Dish details screen

## Phase 3 — Book a table (screen)
- [ ] Book a table screen as in `docs/wireframes/`: date, time, number of guests
- [ ] Big buttons (at least 56 px high) for changing the number of guests
- [ ] "Check availability" button that opens the next step (no logic yet)

## Phase 4 — Tables and availability
- [ ] Mock data for tables, following the `Table` class (number, seats)
- [ ] `Booking` and `Customer` types, following the class diagram
- [ ] `isFree(date, time)` for a table and `findFreeTable(date, time, guests)`
      in a booking service, as in the sequence diagram
- [ ] If a table is free, show the time as available; if not, suggest another
      time (the "no free table" branch of the user flow)

## Phase 5 — Pre-order
- [ ] "Add to order" button on the Dish details screen
- [ ] Pre-order screen: chosen dishes, quantities with plus and minus buttons
- [ ] `OrderItem` and `PreOrder` types, with `subtotal()` and `total()` in UZS
- [ ] Rule: a pre-order must be made at least 2 hours before the booking
- [ ] `startCookingTime()`: booking time minus the longest preparation time

## Phase 6 — Confirm and save the booking
- [ ] Customer enters name and phone number
- [ ] Confirm: create the booking and the pre-order, "send" the pre-order to the
      kitchen (simulated), and return a confirmation number
- [ ] Booking confirmed screen
- [ ] Save bookings with AsyncStorage

## Phase 7 — My Bookings
- [ ] My Bookings screen: list of saved bookings with status
- [ ] Booking details: date, time, table, dishes with quantities
- [ ] Cancel a booking (status becomes `cancelled`, the table is free again)

## Phase 8 — Final check
- [ ] Walk through the full user flow: 4 guests, Friday 19:00, one plov and
      two salads
- [ ] Check text size and button size on a real phone
- [ ] Screenshot of the app for eClass

Later (not planned yet): online payment, reviews, loyalty points.
