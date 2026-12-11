

<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title><u>VIP Movie Seat Booking</u></title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #111;
            color: white;
        }

        header {
            background: linear-gradient(90deg, #171717, #493500);
            padding: 22px;
            text-align: center;
            color: skyblue;
            font-size: 27px;
            font-weight: bold;
        }

        .container {
            max-width: 850px;
            margin: 25px auto;
            padding: 20px;
            background: #202020;
            border-radius: 12px;
        }

        h2, h3 {
            color: gold;
            text-align: center;
        }

        .details {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 12px;
        }

        input, select {
            width: 100%;
            padding: 12px;
            margin: 7px 0;
            border: 1px solid #555;
            border-radius: 6px;
            background: #333;
            color: white;
        }

        .screen {
            background: linear-gradient(white, #999);
            color: black;
            text-align: center;
            padding: 12px;
            margin: 35px auto;
            width: 80%;
            border-radius: 50% 50% 5px 5px;
            box-shadow: 0 0 18px #aaa;
        }

        .seat-layout {
            display: grid;
            grid-template-columns: repeat(8, 1fr);
            gap: 10px;
            max-width: 600px;
            margin: auto;
        }

        .seat {
            padding: 12px 3px;
            border: none;
            border-radius: 7px;
            color: white;
            cursor: pointer;
            font-size: 13px;
        }

        .vip {
            background: #d4a017;
            color: black;
        }

        .gold {
            background: #168c69;
        }

        .silver {
            background: #4778b9;
        }

        .seat.selected {
            background: #fff !important;
            color: black !important;
            outline: 2px solid gold;
        }

        .seat.booked {
            background: #e53935 !important;
            cursor: not-allowed;
            color: white !important;
        }

        .legend {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 18px;
            margin: 22px 0;
            font-size: 13px;
        }

        .legend span {
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .color-box {
            width: 14px;
            height: 14px;
            border-radius: 3px;
            display: inline-block;
        }

        .summary {
            background: #303030;
            padding: 18px;
            border-radius: 10px;
            margin-top: 25px;
        }

        .summary p {
            font-size: 16px;
        }

        .book-btn {
            width: 100%;
            padding: 15px;
            background: gold;
            color: black;
            border: none;
            border-radius: 7px;
            font-size: 18px;
            font-weight: bold;
            cursor: pointer;
            margin-top: 15px;
        }

        .book-btn:hover {
            background: orange;
        }

        #result {
            background: #153c2a;
            padding: 18px;
            margin-top: 20px;
            border-radius: 8px;
            display: none;
            overflow-wrap: anywhere;
        }

        @media(max-width: 500px) {
            .container {
                width: 95%;
                padding: 12px;
            }

            .seat-layout {
                gap: 5px;
            }

            .seat {
                padding: 10px 1px;
                font-size: 11px;
            }

            .details {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>

<body>

<header>
    👑 VIP MOVIE TICKET BOOKING
</header>

<div class="container">

    <h2>Book Your Premium Seats</h2>

    <!-- Customer Details -->
    <h3>Customer Details</h3>

    <div class="details">
        <input type="text" id="customer"
               placeholder="Enter Your Name">

        <input type="tel" id="mobile"
               placeholder="Enter Mobile Number"
               maxlength="10">
    </div>

    <!-- Movie Selection -->
    <h3>Select Movie</h3>

    <select id="movie">
        <option>Hanuman</option>
        <option>RRR</option>
        <option>Devara</option>
        <option>Salaar</option>
        <option>Baahubali</option>
    </select>

    <!-- Theatre -->
    <h3>Select Theatre</h3>

    <select id="theatre">
        <option>PVR Cinemas</option>
        <option>INOX Cinemas</option>
        <option>Asian Cinemas</option>
    </select>

    <!-- Date and Time -->
    <div class="details">
        <div>
            <label>Select Date</label>
            <input type="date" id="date">
        </div>

        <div>
            <label>Select Show Time</label>
            <select id="time">
                <option>10:00 AM</option>
                <option>1:00 PM</option>
                <option>4:00 PM</option>
                <option>7:00 PM</option>
            </select>
        </div>
    </div>

    <!-- Seat Selection -->
    <h3>Select Your Seats</h3>

    <div class="screen">
        SCREEN THIS SIDE
    </div>

    <div class="legend">
        <span><i class="color-box vip"></i> VIP ₹500</span>
        <span><i class="color-box gold"></i> Gold ₹300</span>
        <span><i class="color-box silver"></i> Silver ₹200</span>
        <span><i class="color-box booked"></i> Booked</span>
        <span><i class="color-box selected"></i> Selected</span>
    </div>

    <div class="seat-layout" id="seatLayout"></div>

    <!-- Booking Summary -->
    <div class="summary">

        <h3>Booking Summary</h3>

        <p id="vipCount">VIP Seats: 0</p>
        <p id="goldCount">Gold Seats: 0</p>
        <p id="silverCount">Silver Seats: 0</p>

        <p id="selected">Selected Seats: None</p>

        <h2 id="total">Total Amount: ₹0</h2>

        <button class="book-btn" onclick="bookTickets()">
            CONFIRM BOOKING
        </button>

    </div>

    <!-- Booking Result -->
    <div id="result">
        <h2>🎉 Booking Successful!</h2>
        <p id="ticketDetails"></p>
    </div>

</div>

<script>

    // Seat prices
    const prices = {
        VIP: 500,
        Gold: 300,
        Silver: 200
    };

    // Store selected seats
    let selectedSeats = [];

    // Create seat layout
    const layout = document.getElementById("seatLayout");

    for (let i = 1; i <= 40; i++) {

        let seat = document.createElement("button");

        seat.classList.add("seat");

        let category;

        if (i <= 8) {
            category = "VIP";
            seat.classList.add("vip");
        }
        else if (i <= 24) {
            category = "Gold";
            seat.classList.add("gold");
        }
        else {
            category = "Silver";
            seat.classList.add("silver");
        }

        seat.innerText = i;
        seat.dataset.category = category;

        // Example booked seats
        if ([3, 10, 18, 29, 35].includes(i)) {
            seat.classList.add("booked");
        }

        seat.onclick = function() {

            if (seat.classList.contains("booked")) {
                return;
            }

            if (seat.classList.contains("selected")) {

                seat.classList.remove("selected");

                selectedSeats = selectedSeats.filter(
                    item => item.number !== i
                );

            } else {

                seat.classList.add("selected");

                selectedSeats.push({
                    number: i,
                    category: category
                });

            }

            updateSummary();
        };

        layout.appendChild(seat);
    }

    // Calculate ticket amount
    function updateSummary() {

        let vip = 0;
        let gold = 0;
        let silver = 0;
        let total = 0;

        selectedSeats.forEach(seat => {

            if (seat.category === "VIP") {
                vip++;
            }

            else if (seat.category === "Gold") {
                gold++;
            }

            else {
                silver++;
            }

            total += prices[seat.category];

        });

        document.getElementById("vipCount").innerText =
            "VIP Seats: " + vip;

        document.getElementById("goldCount").innerText =
            "Gold Seats: " + gold;

        document.getElementById("silverCount").innerText =
            "Silver Seats: " + silver;

        document.getElementById("selected").innerText =
            "Selected Seats: " +
            (selectedSeats.length
                ? selectedSeats.map(s => s.number).join(", ")
                : "None");

        document.getElementById("total").innerText =
            "Total Amount: ₹" + total;
    }

    // Confirm booking
    function bookTickets() {

        let name = document.getElementById("customer").value.trim();

        let mobile = document.getElementById("mobile").value.trim();

        let movie = document.getElementById("movie").value;

        let theatre = document.getElementById("theatre").value;

        let date = document.getElementById("date").value;

        let time = document.getElementById("time").value;

        if (name === "" || mobile === "" || date === "") {
            alert("Please enter all customer details and date!");
            return;
        }

        if (!/^[0-9]{10}$/.test(mobile)) {
            alert("Enter a valid 10-digit mobile number!");
            return;
        }

        if (selectedSeats.length === 0) {
            alert("Please select your seats!");
            return;
        }

        const today = new Date();
        today.setHours(0, 0, 0, 0);

        const selectedDate = new Date(date + "T00:00:00");

        if (selectedDate < today) {
            alert("Please select today or a future date!");
            return;
        }

        let total = 0;

        selectedSeats.forEach(seat => {
            total += prices[seat.category];
        });

        // Display ticket details safely
        const result = document.getElementById("result");
        const details = document.getElementById("ticketDetails");

        details.innerHTML = "";

        const lines = [
            "Customer: " + name,
            "Mobile: " + mobile,
            "Movie: " + movie,
            "Theatre: " + theatre,
            "Date: " + date,
            "Show Time: " + time,
            "Seats: " + selectedSeats.map(s =>
                s.number + " (" + s.category + ")"
            ).join(", "),
            "Total Amount: ₹" + total
        ];

        lines.forEach(line => {
            const p = document.createElement("p");
            p.textContent = line;
            details.appendChild(p);
        });

        result.style.display = "block";

        // Mark selected seats as booked
        document.querySelectorAll(".seat.selected").forEach(seat => {
            seat.classList.remove("selected");
            seat.classList.add("booked");
        });

        // Clear selected seats
        selectedSeats = [];

        updateSummary();

        result.scrollIntoView({ behavior: "smooth" });
    }

</script>

</body>
</html>
