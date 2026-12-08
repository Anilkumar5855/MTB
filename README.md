
<html>
<head>
    <title>Movie Seat Selection</title>

    <style>
        body {
            margin: 0;
            padding: 20px;
            font-family: Arial;
            background: #101827;
            color: white;
            text-align: center;
        }

        h1 {
            color: #ff4545;
        }

        .container {
            max-width: 600px;
            margin: auto;
            background: #1e293b;
            padding: 20px;
            border-radius: 15px;
        }

        select {
            padding: 12px;
            width: 90%;
            margin: 10px;
            border-radius: 6px;
            font-size: 16px;
        }

        .screen {
            background: white;
            color: black;
            padding: 10px;
            margin: 30px auto;
            width: 80%;
            border-radius: 50% 50% 5px 5px;
            box-shadow: 0 5px 20px white;
        }

        .seats {
            display: grid;
            grid-template-columns: repeat(8, 1fr);
            gap: 10px;
            margin: 25px auto;
            max-width: 400px;
        }

        .seat {
            background: #22c55e;
            border: none;
            color: white;
            padding: 12px 0;
            border-radius: 6px;
            cursor: pointer;
        }

        .seat.selected {
            background: #3b82f6;
        }

        .seat.booked {
            background: #64748b;
            cursor: not-allowed;
        }

        .seat:hover:not(.booked) {
            transform: scale(1.1);
        }

        .legend {
            display: flex;
            justify-content: center;
            gap: 15px;
            flex-wrap: wrap;
            margin: 20px;
        }

        .legend span {
            display: flex;
            align-items: center;
            gap: 5px;
        }

        .color {
            width: 15px;
            height: 15px;
            display: inline-block;
            border-radius: 3px;
        }

        .available { background: #22c55e; }
        .chosen { background: #3b82f6; }
        .occupied { background: #64748b; }

        .details {
            background: #334155;
            padding: 15px;
            border-radius: 10px;
            margin-top: 20px;
        }

        button.action {
            background: #ef4444;
            color: white;
            border: none;
            padding: 13px 20px;
            margin: 10px;
            border-radius: 6px;
            cursor: pointer;
            font-size: 16px;
        }

        #confirmation {
            display: none;
            background: #166534;
            padding: 15px;
            margin-top: 20px;
            border-radius: 10px;
        }

    </style>
</head>

<body>

<h1>🎬 Movie Seat Booking</h1>

<div class="container">

    <h2>Select Your Movie</h2>

    <select id="movie" onchange="updatePrice()">
        <option value="180">Avengers - ₹180</option>
        <option value="150">Spider-Man - ₹150</option>
        <option value="200">The Batman - ₹200</option>
        <option value="120">Pushpa 2 - ₹120</option>
    </select>

    <h2>Select Show Time</h2>

    <select id="time">
        <option>10:00 AM</option>
        <option>1:30 PM</option>
        <option>4:30 PM</option>
        <option>7:30 PM</option>
    </select>

    <div class="screen">
        SCREEN THIS WAY
    </div>

    <div class="legend">
        <span><i class="color available"></i> Available</span>
        <span><i class="color chosen"></i> Selected</span>
        <span><i class="color occupied"></i> Booked</span>
    </div>

    <h2>Select Your Seats</h2>

    <div class="seats" id="seats"></div>

    <div class="details">

        <h2>Booking Details</h2>

        <p>Movie: <span id="movieName">Avengers</span></p>

        <p>Selected Seats:
            <span id="seatNumbers">None</span>
        </p>

        <p>Total Seats:
            <span id="count">0</span>
        </p>

        <p>Price Per Seat:
            ₹<span id="price">180</span>
        </p>

        <h2>Total Amount: ₹<span id="total">0</span></h2>

    </div>

    <button class="action" onclick="bookSeats()">
        Confirm Booking
    </button>

    <button class="action" onclick="resetSeats()">
        Reset Seats
    </button>

    <div id="confirmation">
        <h2>🎉 Booking Successful!</h2>
        <p id="ticket"></p>
    </div>

</div>

<script>

    let selectedSeats = [];

    let bookedSeats = [5, 10, 15, 20, 25];

    let price = 180;

    let movieNames = {
        "180": "Avengers",
        "150": "Spider-Man",
        "200": "The Batman",
        "120": "Pushpa 2"
    };

    const seatsContainer =
        document.getElementById("seats");

    // Create 40 seats

    for(let i = 1; i <= 40; i++) {

        let seat = document.createElement("button");

        seat.innerText = i;
        seat.className = "seat";

        if(bookedSeats.includes(i)) {
            seat.classList.add("booked");
        }

        seat.onclick = function() {

            if(bookedSeats.includes(i)) {
                alert("This seat is already booked!");
                return;
            }

            if(selectedSeats.includes(i)) {

                selectedSeats =
                    selectedSeats.filter(s => s !== i);

                seat.classList.remove("selected");

            } else {

                selectedSeats.push(i);

                seat.classList.add("selected");
            }

            updateDetails();
        };

        seatsContainer.appendChild(seat);
    }

    // Update movie price

    function updatePrice() {

        let movie =
            document.getElementById("movie");

        price = Number(movie.value);

        document.getElementById("price").innerText =
            price;

        document.getElementById("movieName").innerText =
            movieNames[movie.value];

        updateDetails();
    }

    // Update booking details

    function updateDetails() {

        document.getElementById("seatNumbers").innerText =
            selectedSeats.length ?
            selectedSeats.join(", ") : "None";

        document.getElementById("count").innerText =
            selectedSeats.length;

        document.getElementById("total").innerText =
            selectedSeats.length * price;
    }

    // Confirm booking

    function bookSeats() {

        if(selectedSeats.length === 0) {
            alert("Please select your seats!");
            return;
        }

        let seatsBooked = [...selectedSeats];

        document.querySelectorAll(".seat.selected")
            .forEach(seat => {

                seat.classList.remove("selected");
                seat.classList.add("booked");

            });

        bookedSeats.push(...selectedSeats);

        let total = selectedSeats.length * price;

        document.getElementById("ticket").innerHTML =
            "Movie: " + movieNames[
                document.getElementById("movie").value
            ] + "<br>" +
            "Seats: " + seatsBooked.join(", ") + "<br>" +
            "Show Time: " +
            document.getElementById("time").value + "<br>" +
            "Total Amount: ₹" + total;

        document.getElementById("confirmation").style.display =
            "block";

        selectedSeats = [];

        updateDetails();
    }

    // Reset selection

    function resetSeats() {

        selectedSeats = [];

        document.querySelectorAll(".seat").forEach(seat => {
            seat.classList.remove("selected");
        });

        document.getElementById("confirmation").style.display =
            "none";

        updateDetails();
    }

</script>

</body>
</html>
