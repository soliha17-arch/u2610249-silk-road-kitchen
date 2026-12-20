# Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Language | TypeScript | Types catch mistakes early, and the agent writes better code with them |
| Framework | React Native with **Expo** | One codebase for Android and iPhone (Aziza's requirement) |
| Navigation | Expo Router (file-based, tabs) | Comes with the default Expo template |
| Data | Mock data in TypeScript files, no server yet | Menu items and tables are fixed lists in `data/`; the restaurant has about 10 tables and 12 dishes, they rarely change |
| Saving bookings | AsyncStorage (`@react-native-async-storage/async-storage`) | Bookings stay on the phone after the app is closed; no server needed |
| Styling | React Native `StyleSheet` | Brand colours and big text for Aziza's parents (see below) |

## Style rules
- Brand colours: terracotta `#B5472B` (buttons), warm white `#FFF8F0`
  (background), dark brown `#2B2118` (text), gold `#D9A441` (accents).
- Buttons are at least 56 pixels high, with 18 pt text.
- Body text is at least 18 pt. Prices are always written in UZS, with spaces
  between thousands (for example `85 000 UZS`).

## Data model
The data model follows the class diagram in `docs/uml/`.
- `Customer`: name, phone
- `Table`: number, seats; method `isFree(date, time)`
- `Booking`: date, time, guests, confirmationNumber, status (`requested`, `confirmed`,
  `cancelled`); methods `confirm()` and `cancel()`
- `PreOrder`: list of order items; methods `total()` and `startCookingTime()`
- `OrderItem`: menu item, quantity; method `subtotal()`
- `MenuItem`: name, category, price in UZS, preparation time in minutes
  (also a description and a photo for the screens)

Relations: a customer makes many bookings; a booking reserves one table; a
booking has at most one pre-order (the pre-order cannot exist without it);
a pre-order has one or more order items; each order item refers to one menu
item.

## Running the app
- `npx expo start`, then scan the QR code with the Expo Go app,
  or press `w` to open the app in a web browser.

## What we are not using
- No backend server or database in the first version
- No online payment
- No state-management library (React state and AsyncStorage are enough)
- No new library without asking the student first
