
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Movie Ticket Booking</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #10121b;
    color: white;
}

header {
    background: #e50914;
    padding: 20px;
    text-align: center;
}

header h1 {
    font-size: 28px;
}

.container {
    max-width: 950px;
    margin: 30px auto;
    padding: 20px;
}

h2 {
    margin-bottom: 15px;
    color: #ff4757;
}

.movie-section {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.movie {
    background: #222638;
    padding: 12px;
    border-radius: 12px;
    width: 180px;
    cursor: pointer;
    text-align: center;
    border: 2px solid transparent;
}

.movie.selected {
    border-color: #ff4757;
}

.movie img {
    width: 100%;
    height: 210px;
    object-fit: cover;
    border-radius: 8px;
}

.movie h3 {
    margin-top: 10px;
}

.movie p {
    margin-top: 5px;
    color: #ccc;
}

.booking {
    margin-top: 35px;
    background: #222638;
    padding: 25px;
    border-radius: 12px;
}

select {
    padding: 10px;
    margin: 10px 0 20px;
    border-radius: 5px;
    width: 100%;
    max-width: 300px;
}

.screen {
    background: white;
    color: black;
    text-align: center;
    padding: 10px;
    margin: 25px auto;
    width: 80%;
    border-radius: 50% 50% 5px 5px;
    box-shadow: 0 5px 15px #aaa;
}

.seats {
    display: grid;
    grid-template-columns: repeat(8, 1fr);
    gap: 10px;
    max-width: 440px;
    margin: 25px auto;
}

.seat {
    height: 32px;
    background: #555b70;
    border: none;
    border-radius: 7px 7px 3px 3px;
    cursor: pointer;
    color: white;
}

.seat.selected {
    background: #2ecc71;
}

.seat.booked {
    background: #e50914;
    cursor: not-allowed;
}

.seat:not(.booked):hover {
    transform: scale(1.1);
}

.legend {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 18px;
    margin: 20px 0;
}

.legend span {
    display: flex;
    align-items: center;
    gap: 6px;
    font-size: 14px;
}

.box {
    width: 15px;
    height: 15px;
    display: inline-block;
    border-radius: 3px;
}

.available { background: #555b70; }
.chosen { background: #2ecc71; }
.reserved { background: #e50914; }

.summary {
    margin-top: 25px;
    line-height: 2;
}

button.book {
    background: #e50914;
    color: white;
    border: none;
    padding: 13px 25px;
    margin-top: 15px;
    border-radius: 6px;
    cursor: pointer;
    font-size: 16px;
}

button.book:hover {
    background: #ff2631;
}

#message {
    margin-top: 20px;
    color: #2ecc71;
    font-weight: bold;
}

@media(max-width: 500px) {
    .movie {
        width: calc(50% - 10px);
    }

    .seats {
        gap: 6px;
    }

    .seat {
        height: 28px;
    }
}
</style>
</head>

<body>

<header>
    <h1>🎬 Movie Ticket Booking</h1>
    <p>Book Your Favourite Movie Tickets</p>
</header>

<div class="container">

    <h2>Choose Your Movie</h2>

    <div class="movie-section">

        <div class="movie selected" onclick="selectMovie(this, 'Pushpa 2', 180)">
            <img src="https://placehold.co/300x400/7c241b/ffffff?text=Pushpa+2" alt="Pushpa 2">
            <h3>Pushpa 2</h3>
            <p>₹180 per seat</p>
        </div>

        <div class="movie" onclick="selectMovie(this, 'Kalki 2898 AD', 200)">
            <img src="https://placehold.co/300x400/25344b/ffffff?text=Kalki+2898+AD" alt="Kalki">
            <h3>Kalki 2898 AD</h3>
            <p>₹200 per seat</p>
        </div>

        <div class="movie" onclick="selectMovie(this, 'Devara', 150)">
            <img src="https://placehold.co/300x400/244b46/ffffff?text=Devara" alt="Devara">
            <h3>Devara</h3>
            <p>₹150 per seat</p>
        </div>

    </div>

    <div class="booking">

        <h2>Select Theatre and Show</h2>

        <label for="theatre">Choose Theatre:</label><br>
        <select id="theatre">
            <option>Asian Cinemas</option>
            <option>PVR Cinemas</option>
            <option>INOX Cinemas</option>
        </select>

        <br>

        <label for="show">Choose Show Time:</label><br>
        <select id="show">
            <option>10:00 AM</option>
            <option>1:30 PM</option>
            <option>6:00 PM</option>
            <option>9:30 PM</option>
        </select>

        <h2>Select Your Seats</h2>

        <div class="screen">SCREEN THIS WAY</div>

        <div class="seats" id="seats"></div>

        <div class="legend">
            <span><i class="box available"></i> Available</span>
            <span><i class="box chosen"></i> Selected</span>
            <span><i class="box reserved"></i> Booked</span>
        </div>

        <div class="summary">
            <p>Movie: <span id="movieName">Pushpa 2</span></p>
            <p>Selected Seats: <span id="seatCount">0</span></p>
            <p>Total Amount: ₹<span id="total">0</span></p>
        </div>

        <button class="book" onclick="bookTickets()">
            Confirm Booking
        </button>

        <p id="message"></p>

    </div>
</div>

<script>

let movieName = "Pushpa 2";
let ticketPrice = 180;

// Some seats are already booked for demonstration
let bookedSeats = [3, 10, 18, 25];

const seatsContainer = document.getElementById("seats");

// Create 40 seats
for (let i = 1; i <= 40; i++) {

    let seat = document.createElement("button");

    seat.classList.add("seat");
    seat.innerText = i;
    seat.type = "button";
    seat.dataset.number = i;

    if (bookedSeats.includes(i)) {
        seat.classList.add("booked");
        seat.disabled = true;
    }

    seat.addEventListener("click", function() {

        seat.classList.toggle("selected");

        updateSummary();

    });

    seatsContainer.appendChild(seat);
}

// Select movie
function selectMovie(element, name, price) {

    document.querySelectorAll(".movie").forEach(movie => {
        movie.classList.remove("selected");
    });

    element.classList.add("selected");

    movieName = name;
    ticketPrice = price;

    document.getElementById("movieName").innerText = name;

    updateSummary();
}

// Update ticket details
function updateSummary() {

    let selectedSeats =
        document.querySelectorAll(".seat.selected");

    let count = selectedSeats.length;

    let totalAmount = count * ticketPrice;

    document.getElementById("seatCount").innerText = count;

    document.getElementById("total").innerText = totalAmount;

}

// Confirm booking
function bookTickets() {

    let selectedSeats =
        document.querySelectorAll(".seat.selected");

    if (selectedSeats.length === 0) {

        alert("Please select at least one seat!");

        return;
    }

    let seatNumbers = [];

    selectedSeats.forEach(seat => {

        seatNumbers.push(seat.dataset.number);

        seat.classList.remove("selected");
        seat.classList.add("booked");
        seat.disabled = true;

        bookedSeats.push(Number(seat.dataset.number));

    });

    let theatre = document.getElementById("theatre").value;
    let show = document.getElementById("show").value;
    let total = seatNumbers.length * ticketPrice;

    document.getElementById("message").innerHTML =
        "✅ Booking Successful!<br>" +
        "Movie: " + movieName + "<br>" +
        "Theatre: " + theatre + "<br>" +
        "Show: " + show + "<br>" +
        "Seats: " + seatNumbers.join(", ") + "<br>" +
        "Total Amount: ₹" + total;

    updateSummary();

}

</script>

</body>
</html>
