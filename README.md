
from flask import Flask, request, render_template_string
import sqlite3
import os
import random
import string
from datetime import datetime

app = Flask(__name__)
app.secret_key = os.environ.get("SECRET_KEY", "rail-demo-secret")

DATABASE = "railway.db"

TRAINS = [
    {
        "number": "12137",
        "name": "Punjab Mail",
        "source": "Nashik Road",
        "destination": "Bhopal",
        "departure": "10:20",
        "arrival": "20:30",
        "class": "Sleeper",
        "fare": 450
    },
    {
        "number": "12109",
        "name": "Panchavati Express",
        "source": "Nashik Road",
        "destination": "Mumbai CSMT",
        "departure": "06:05",
        "arrival": "10:00",
        "class": "Chair Car",
        "fare": 250
    },
    {
        "number": "11071",
        "name": "Kamayani Express",
        "source": "Nashik Road",
        "destination": "Varanasi",
        "departure": "16:20",
        "arrival": "12:30",
        "class": "Sleeper",
        "fare": 550
    }
]

def get_db():
    connection = sqlite3.connect(DATABASE)
    connection.row_factory = sqlite3.Row
    return connection


def initialize_database():
    with get_db() as db:
        db.execute("""
            CREATE TABLE IF NOT EXISTS bookings (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                reference TEXT UNIQUE,
                passenger TEXT,
                phone TEXT,
                train TEXT,
                source TEXT,
                destination TEXT,
                journey_date TEXT,
                created_at TEXT
            )
        """)


initialize_database()


STYLE = """
<style>
* { box-sizing: border-box; }
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f2f5fa;
    color: #172033;
}
header {
    background: #092b58;
    color: white;
    padding: 22px 8%;
    font-size: 25px;
    font-weight: bold;
}
.hero {
    background: linear-gradient(120deg,#07366e,#0879bb);
    color: white;
    padding: 55px 20px;
    text-align: center;
}
.hero h1 { font-size: 36px; }
.container {
    max-width: 850px;
    margin: 30px auto;
    padding: 20px;
}
.card {
    background: white;
    padding: 25px;
    margin-bottom: 20px;
    border-radius: 12px;
    box-shadow: 0 3px 14px #00000012;
}
input, select {
    width: 100%;
    padding: 13px;
    margin: 8px 0 16px;
    border: 1px solid #ccd3df;
    border-radius: 7px;
}
button, .btn {
    display: inline-block;
    background: #0879bb;
    color: white;
    border: none;
    padding: 13px 22px;
    border-radius: 7px;
    text-decoration: none;
    cursor: pointer;
}
button:hover, .btn:hover { background: #05558b; }
.train {
    border-left: 5px solid #0879bb;
}
small { color: #667085; }
footer {
    text-align: center;
    padding: 25px;
    color: #667085;
}
.notice {
    background: #fff2d6;
    padding: 14px;
    border-radius: 8px;
    color: #714b00;
}
</style>
"""

HOME = """
<!DOCTYPE html>
<html>
<head>
<title>Indian Rail Confirm</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
""" + STYLE + """
</head>
<body>
<header>🚆 Indian Rail Confirm</header>
<section class="hero">
<h1>Find Your Train Journey</h1>
<p>Search trains and try our demo booking system.</p>
</section>
<div class="container">
<div class="card">
<h2>Search Trains</h2>
<form action="/search" method="POST">
<label>From Station</label>
<input name="source" placeholder="Example: Nashik Road" required>
<label>To Station</label>
<input name="destination" placeholder="Example: Bhopal" required>
<label>Journey Date</label>
<input type="date" name="journey_date" required>
<button type="submit">Search Trains</button>
</form>
</div>
<div class="notice">
<strong>Demo website:</strong> Train information and availability
are sample data, not live railway information. No real tickets
or PNRs are issued.
</div>
</div>
<footer>Indian Rail Confirm | Demo Project</footer>
</body>
</html>
"""


RESULTS = """
<!DOCTYPE html>
<html>
<head>
<title>Train Search Results</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
""" + STYLE + """
</head>
<body>
<header>🚆 Indian Rail Confirm</header>
<div class="container">
<h2>Search Results</h2>
<p>{{ source }} → {{ destination }}</p>
<p>Journey date: {{ journey_date }}</p>

{% if trains %}
    {% for train in trains %}
    <div class="card train">
        <h2>{{ train.name }}</h2>
        <p>Train Number: {{ train.number }}</p>
        <p>Departure: {{ train.departure }} |
        Arrival: {{ train.arrival }}</p>
        <p>Class: {{ train.class }}</p>
        <p>Demo Fare: ₹{{ train.fare }}</p>

        <form action="/book" method="POST">
            <input type="hidden" name="train"
                   value="{{ train.number }} - {{ train.name }}">
            <input type="hidden" name="source" value="{{ source }}">
            <input type="hidden" name="destination"
                   value="{{ destination }}">
            <input type="hidden" name="journey_date"
                   value="{{ journey_date }}">
            <label>Passenger Name</label>
            <input name="passenger" required>
            <label>Mobile Number</label>
            <input name="phone" pattern="[0-9]{10}"
                   maxlength="10" required>
            <button type="submit">Book Demo Ticket</button>
        </form>
    </div>
    {% endfor %}
{% else %}
    <div class="card">
        <h3>No sample trains found.</h3>
        <p>Try Nashik Road to Bhopal, Mumbai CSMT or Varanasi.</p>
    </div>
{% endif %}

<a class="btn" href="/">Back to Home</a>
</div>
</body>
</html>
"""


CONFIRMATION = """
<!DOCTYPE html>
<html>
<head>
<title>Booking Confirmation</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
""" + STYLE + """
</head>
<body>
<header>🚆 Indian Rail Confirm</header>
<div class="container">
<div class="card">
<h2>✅ Demo Booking Created!</h2>
<p><strong>Reference:</strong> {{ booking.reference }}</p>
<p><strong>Passenger:</strong> {{ booking.passenger }}</p>
<p><strong>Train:</strong> {{ booking.train }}</p>
<p><strong>From:</strong> {{ booking.source }}</p>
<p><strong>To:</strong> {{ booking.destination }}</p>
<p><strong>Date:</strong> {{ booking.journey_date }}</p>
<div class="notice">
This is only a demo booking reference. It is not a valid
railway ticket or PNR. No seat has been reserved.
</div>
<br>
<a class="btn" href="/">Return Home</a>
</div>
</div>
</body>
</html>
"""


@app.route("/")
def home():
    return render_template_string(HOME)


@app.route("/search", methods=["POST"])
def search():
    source = request.form.get("source", "").strip()
    destination = request.form.get("destination", "").strip()
    journey_date = request.form.get("journey_date", "").strip()

    if not source or not destination or not journey_date:
        return "Please fill in all search fields.", 400

    matching_trains = [
        train for train in TRAINS
        if train["source"].lower() == source.lower()
        and train["destination"].lower() == destination.lower()
    ]

    return render_template_string(
        RESULTS,
        trains=matching_trains,
        source=source,
        destination=destination,
        journey_date=journey_date
    )


@app.route("/book", methods=["POST"])
def book():
    passenger = request.form.get("passenger", "").strip()
    phone = request.form.get("phone", "").strip()
    train = request.form.get("train", "").strip()
    source = request.form.get("source", "").strip()
    destination = request.form.get("destination", "").strip()
    journey_date = request.form.get("journey_date", "").strip()

    if not all([
        passenger, phone, train, source,
        destination, journey_date
    ]):
        return "Please complete all booking details.", 400

    if not phone.isdigit() or len(phone) != 10:
        return "Please enter a valid 10-digit mobile number.", 400

    reference = "DEMO-" + "".join(
        random.choices(string.ascii_uppercase + string.digits, k=8)
    )

    with get_db() as db:
        db.execute("""
            INSERT INTO bookings
            (reference, passenger, phone, train, source,
             destination, journey_date, created_at)
            VALUES (?, ?, ?, ?, ?, ?, ?, ?)
        """, (
            reference, passenger, phone, train, source,
            destination, journey_date, datetime.now().isoformat()
        ))

        booking = db.execute(
            "SELECT * FROM bookings WHERE reference = ?",
            (reference,)
        ).fetchone()

    return render_template_string(CONFIRMATION, booking=booking)


@app.route("/health")
def health():
    return {"status": "OK", "website": "Indian Rail Confirm"}


if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000, debug=False)
