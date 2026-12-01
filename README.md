# Closet to Career

![Closet to Career](banner.png)

Closet to Career connects adults seeking formal attire for professional occasions with individuals who want to earn passive income by lending clothing they already own. Our mission is to make professional clothing more accessible. 

On the platform, users can view individual items, reserve them, and check out their reservations. The functionality for lenders to offer their own clothing for others to borrow is currently under development.

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [Features](#features)
3. [Architecture](#architecture)
4. [FAQ](#faq)

---

## Getting Started

Closet to Career consists of a Django backend and React frontend, both of which need to be running locally. 

### Backend Setup

After cloning or downloading the project repository, open a terminal in the project's root directory. Navigate to the `backend` directory.

```bash
cd backend
```

Create a Python virtual environment in the `backend` directory. A precursor to this step is having Python installed on your machine. 

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Then, initialize the database tables the application needs.

```bash
python manage.py migrate
```

Optionally, load the demo data to quickly test platform features like browsing, reservations, and checkout without having to manually create items.

```bash
python manage.py seed_demo
```

Start the backend server.

```bash
python manage.py runserver
```

The backend API will run at the base URL:

```text
http://127.0.0.1:8000/api
```

### Setting up Reservation Expiration Worker

Closet to Career uses a background worker to release reservations after their eight-minute reservation period expires.

In a second backend terminal, run:

```bash
cd backend
source .venv/bin/activate
python manage.py run_expirer --seconds 15
```

### Frontend Setup

In a third terminal, run:

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

The frontend will run at:

```text
http://localhost:5173
```

---

## Features

### Borrowing items using Closet to Career

Most users on the platform will be borrowers. The typical borrowing workflow begins with the user creating an account or logging in if they already have one. Users can then browse and filter clothing currently listed on Closet to Career to find an item that fits their needs. Selecting an item opens its `details` page. Here, users can see additional information about the item before deciding to reserve it.

![Closet to Career Demo](view_item.gif)

Users must reserve an item before checking it out. Each reservation is held for eight minutes before being made available to other users again; a live countdown shows how much time is left. Once a user decides to borrow an item, it will not be available to other users until it is returned.

![Closet to Career Demo](borrow.gif)

The complete workflow to borrow one item can be visualized with the following diagram: 

![Borrowing Flow Diagram](borrow_flow.png)

### Waitlist

If another user is already holding an item, another interested user can join its waitlist. In the case the original reservation expires, the next eligible user receives the reservation. 

### List Clothing

Users can also post items they are open to lending through the `Post Item` page. This feature is currently under development.

---

## Architecture

The React frontend provides the user interface for browsing, reserving, checking out, and listing clothing. It communicates with REST API requests through the Django backend, which handles authentication, user profiles, items, reservations, and checkout. It also reads and writes the application’s persistent data through the database.

A separate reservation expiration worker periodically checks for reservations that have exceeded the eight-minute hold period. Expired reservations are released so that the item can become available to another user.

![Architecture Diagram](architecture.png)

---

## FAQ

### Why does a reservation only last eight minutes?

The reservation period prevents an item from being held indefinitely. It gives the user time to finish checkout while still allowing the item to become available again if the user forgets / no longer wants it.

### Can I use Closet to Career without PostgreSQL?

Yes. The application can use SQLite for a simple local development environment. PostgreSQL is also supported.

### Can the same account both borrow and list clothing?

Yes. Accounts are not separated into borrower and lender account types.

### Does Closet to Career support Google sign-in?

Yes. Google sign-in is supported when the appropriate Google OAuth client IDs are configured in the backend and frontend environment files.