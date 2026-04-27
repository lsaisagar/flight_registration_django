# Flight Ticket Booking and Management System

A polished Django starter project for searching flights, booking tickets, and tracking bookings in a small management dashboard.

## Features

- Flight search by origin, destination, date, and passenger count
- Flight detail page with fare preview by cabin class
- Booking form with seat validation and automatic booking reference generation
- Booking success page with summary details
- Dashboard for bookings, revenue, passenger count, and popular routes
- Admin-ready models for airports, flights, and bookings
- Demo data seeding command for quick setup

## Project Structure

- `flight_booking/` Django project settings and root URLs
- `booking/` Booking app with models, views, forms, admin, and demo seed command
- `templates/booking/` UI templates
- `static/css/styles.css` Custom styling

## Setup Process

1. Create a virtual environment:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

2. Install requirements:

   ```powershell
   pip install -r requirements.txt
   ```

3. Run migrations:

   ```powershell
   python manage.py migrate
   ```

4. Seed sample flights:

   ```powershell
   python manage.py seed_flights
   ```

5. Create an admin user:

   ```powershell
   python manage.py createsuperuser
   ```

6. Run the server:

   ```powershell
   python manage.py runserver
   ```

7. Open:

- Home: `http://127.0.0.1:8000/`
- Dashboard: `http://127.0.0.1:8000/dashboard/`
- Admin: `http://127.0.0.1:8000/admin/`

## Suggested Workflow

1. Search for flights from the homepage.
2. Review available options and open a flight detail page.
3. Complete the booking form to confirm seats.
4. Use the dashboard or Django admin to monitor bookings and revenue.

## Next Improvements

- Add user authentication and customer booking history
- Add payment gateway integration
- Add flight cancellation and refund flows
- Expose a REST API for mobile or third-party integrations
