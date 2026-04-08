# Movie Ticket Booking System

A distributed **movie ticket booking application** with a PyQt6 GUI client and a multi-threaded socket server backend. Handles concurrent bookings safely with thread synchronization and database constraints.

## 🌟 Features

- **User Authentication**: Signup and login with password hashing (SHA-256)
- **Movie Theater Selection**: Multiple theaters (PVR, INOX) with multiple showtimes
- **Seat Selection**: Visual seat grid with real-time availability updates
- **Concurrent Booking**: Thread-safe bookings using mutex locks and SQLite constraints
- **Professional GUI**: BookMyShow-style PyQt6 interface with modern styling
- **Stress Testing**: Included stress test to verify concurrency handling
- **Database Persistence**: SQLite for user accounts and booking history

## 📋 Project Structure

```
CN project/
├── server.py          # Multi-threaded socket server (runs on server machine)
├── gui_client.py      # PyQt6 GUI client (runs on client machine)
├── stress_test.py     # Concurrent booking stress test
└── README.md          # This file
```

## 🚀 Quick Start

### Prerequisites

- **Python 3.8+**
- **PyQt6**: `pip install PyQt6`

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/movie-ticket-booking.git
cd movie-ticket-booking

# Install dependencies
pip install PyQt6
```

### Running the Application

#### 1. Start the Server (on server machine)

```bash
python server.py
```

Output:
```
[Server] Listening on 0.0.0.0:9999...
```

The server will:
- Initialize the SQLite database (`tickets.db`)
- Create `users` and `bookings` tables
- Listen for client connections on port 9999

#### 2. Start the Client (on client machine)

```bash
python gui_client.py
```

The GUI will open with:
- Login/Signup screens
- Theater and showtime selection
- Interactive seat booking interface

#### 3. Configure the Server IP (on client machine)

Edit `gui_client.py` and update:
```python
SERVER_IP = "YOUR_SERVER_IP_ADDRESS"  # e.g., "192.168.1.100"
SERVER_PORT = 9999
```

## 🧪 Testing

### Stress Test (Concurrent Booking)

Test the system's ability to handle multiple simultaneous bookings:

```bash
python stress_test.py
```

This script:
- Creates 5 concurrent clients
- Each client attempts to book the same seat (A1) simultaneously
- Expected result: **1 succeeds, others fail gracefully**

Configure the server IP in `stress_test.py`:
```python
SERVER_IP = "10.50.120.105"  # Update to your server IP
```

## 🏗️ Architecture

### Server-Side (`server.py`)

**Multi-threaded Design:**
- Each client connection runs in a separate thread
- Thread-safe database access using `threading.Lock()`
- SQLite UNIQUE constraint as secondary protection against double-booking

**Supported Actions:**
- `signup` - Register new user
- `login` - Authenticate user
- `theatres` - Get theater/showtime list
- `available` - Get available seats for a theater+timing
- `book` - Book one or more seats atomically
- `bookings` - Get user's booking history
- `cancel` - Cancel a booking

**Database Schema:**
```sql
users (username, password_hash)
bookings (id, username, theatre, time, seat, booked_at)
```

### Client-Side (`gui_client.py`)

**Features:**
- Modern gradient UI with PyQt6
- Multi-view application (Auth → Theater → Seats)
- Real-time seat availability updates
- Booking confirmation with timestamp validation
- Responsive design (1100x800 window)

**Color Scheme:**
- Available seat: Green
- Booked seat: Red
- Selected seat: Blue

### Communication Protocol

JSON-based over TCP sockets:

**Request Example:**
```json
{
  "action": "book",
  "username": "john_doe",
  "theatre": "PVR",
  "time": "07:00 PM",
  "seats": ["A1", "A2"],
  "timestamp": 1712601234.567
}
```

**Response Example:**
```json
{
  "status": "ok",
  "message": "Booking successful",
  "data": {
    "A1": "Booked successfully",
    "A2": "Booked successfully"
  }
}
```

## 📊 Theater Configuration

**PVR:**
- 10:00 AM, 02:00 PM, 07:00 PM
- Seats: A1-A3, B1-B3

**INOX:**
- 11:00 AM, 04:00 PM, 08:30 PM
- Seats: C1-C3, D1-D3

Edit `THEATRES` dict in `server.py` to customize.

## 🔒 Security Features

- **Password Hashing**: SHA-256 with no salt (can be improved with bcrypt)
- **Database Constraints**: UNIQUE constraint on (theatre, time, seat)
- **Request Validation**: Timestamp-based request staleness check (>10 seconds rejected)
- **Thread Safety**: Mutex lock for atomic seat booking operations

## 🐛 Concurrency Handling

The system prevents race conditions using:

1. **Threading Lock (`threading.Lock()`)**: Prevents concurrent access to critical booking section
2. **SQLite UNIQUE Constraint**: DB-level protection against duplicate entries
3. **Client Timestamp Validation**: Rejects stale requests (>10 seconds old)

Example: If 5 clients try to book seat A1 simultaneously:
- Lock ensures only 1 thread executes at a time
- First success inserts into DB with UNIQUE constraint
- Others get "Seat already booked" error

## 📝 Example Usage

### 1. Signup
```
Enter Username: alice
Enter Password: alice123
Click "Signup"
```

### 2. Login
```
Enter Username: alice
Enter Password: alice123
Click "Login"
```

### 3. Book Seats
```
Select Theater: PVR
Select Showtime: 07:00 PM
Click on available seats (A1, A2, etc.)
Click "Confirm Booking"
```

## 🛠️ Configuration

### Server Configuration (`server.py`)
```python
HOST = "0.0.0.0"      # Listen on all interfaces
PORT = 9999           # Server port
DB = "tickets.db"     # Database file
```

### Client Configuration (`gui_client.py`)
```python
SERVER_IP = "localhost"    # or actual server IP
PORT = 9999                # Must match server port
WINDOW_WIDTH = 1100
WINDOW_HEIGHT = 800
```

### Stress Test Configuration (`stress_test.py`)
```python
SERVER_IP = "10.50.120.105"  # Your server IP
NUM_CLIENTS = 5              # Number of concurrent clients
TARGET_SEAT = "A1"           # Seat to contest for
```

## ⚠️ Known Limitations

- No SSL/TLS encryption (add for production)
- Weak password hashing (consider bcrypt instead of SHA-256)
- No user input validation on client side
- Theater/showtime changes require server restart
- No booking cancellation UI (API exists)

## 🔄 Future Enhancements

- [ ] SSL/TLS encryption
- [ ] Better password hashing (bcrypt)
- [ ] Booking cancellation in GUI
- [ ] Payment integration
- [ ] Email notifications
- [ ] Admin panel for theater management
- [ ] REST API (instead of raw sockets)
- [ ] Unit tests

## 📄 License

This project is open source and available under the MIT License.

## 👤 Author

Created as a learning project for distributed systems and concurrent programming.

---

**Questions?** Create an issue on GitHub or contact the maintainer.