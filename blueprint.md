# Toll-Truck App Blueprint

## Overview

A Flutter application that connects users in need of a tow truck with available tow truck drivers.

## Features

*   **User Roles:**
    *   **Customer:** Can request a tow truck to their current location.
    *   **Driver:** Can view and accept tow truck requests.
*   **Geolocation:**
    *   Uses the device's GPS to determine the customer's location.
    *   Displays the customer's location on a map.
*   **Real-time Updates:** (Future)
    *   Drivers will receive real-time notifications of new tow requests.
    *   Customers will be able to track the driver's location in real time.

## Project Structure

```
lib/
├── main.dart
├── models/
│   └── tow_request.dart
├── screens/
│   ├── customer_screen.dart
│   ├── driver_screen.dart
│   └── home_screen.dart
├── services/
│   └── location_service.dart
└── theme.dart
```

## Current Plan

*   Flesh out the customer and driver screens with more functionality.
*   Implement the tow truck request logic.
*   Integrate with a backend service (e.g., Firebase) to manage tow requests.
