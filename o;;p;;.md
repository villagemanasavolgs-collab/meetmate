

**<!DOCTYPE html>**

**<html lang="en">**

**<head>**

**<meta charset="UTF-8">**

**<meta name="viewport" content="width=device-width, initial-scale=1">**

**<title>MeetMate</title>**

**<style>**

**\*{box-sizing:border-box}**

**body{margin:0;font-family:Arial,sans-serif;background:#fff4f8;color:#302332}**

**header{background:#ad1457;color:white;padding:24px;text-align:center}**

**main{max-width:1100px;margin:auto;padding:20px}**

**select,button{padding:12px;border-radius:10px;border:1px solid #ddd;font-size:15px}**

**button{background:#ad1457;color:white;cursor:pointer;width:100%;border:0}**

**#profiles{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:18px;margin-top:20px}**

**.card{background:white;border-radius:18px;padding:18px;box-shadow:0 4px 18px #0001}**

**.avatar{background:#fce4ec;border-radius:12px;text-align:center;font-size:70px;padding:25px}**

**small{color:#80576b}**

**dialog{border:0;border-radius:18px;padding:25px;max-width:90%}**

**</style>**

**</head>**

**<body>**

**<header>**

**<h1>MeetMate</h1>**

**<p>Find a Friend. Share a Moment.</p>**

**</header>**

**<main>**

**<h2>Discover Companions</h2>**

**<p>Adults only • Platonic companionship • Public meetings</p>**

**<p>Demo only. All profiles are fictional. No real bookings or payments.</p>**

**<select id="state" onchange="render()">**

**<option value="All">All Locations</option>**

**<option>Telangana</option>**

**<option>Andhra Pradesh</option>**

**</select>**

**<div id="profiles"></div>**

**<dialog id="booking">**

**<h2 id="person"></h2>**

**<p>Choose duration</p>**

**<select id="hours" onchange="calculate()">**

**<option value="1">1 Hour</option>**

**<option value="2">2 Hours</option>**

**<option value="3">3 Hours</option>**

**<option value="4">4 Hours</option>**

**</select>**

**<div id="total"></div>**

**<button onclick="alert('Demo only. No payment collected.')">Simulate Payment</button>**

**<br><br>**

**<button onclick="booking.close()">Close</button>**

**</dialog>**

**</main>**

**<script>**

**const people=\[**

**\["Ananya",24,"Hyderabad","Telangana",500],**

**\["Sravani",25,"Warangal","Telangana",600],**

**\["Nithya",23,"Karimnagar","Telangana",450],**

**\["Divya",26,"Khammam","Telangana",550],**

**\["Meghana",24,"Nizamabad","Telangana",500],**

**\["Sneha",25,"Vijayawada","Andhra Pradesh",600],**

**\["Pooja",23,"Guntur","Andhra Pradesh",450],**

**\["Latha",27,"Visakhapatnam","Andhra Pradesh",700],**

**\["Harika",24,"Tirupati","Andhra Pradesh",550],**

**\["Keerthi",26,"Kurnool","Andhra Pradesh",500]**

**];**

**let rate=0;**

**function render(){**

**const selected=document.getElementById("state").value;**

**document.getElementById("profiles").innerHTML=people.map((p,i)=>{**

**if(selected!=="All" \&\& p\[3]!==selected)return "";**

**return `<div class="card">**

**<div class="avatar">👩</div>**

**<small>FICTIONAL DEMO PROFILE</small>**

**<h2>${p\[0]}</h2>**

**<p>Age: ${p\[1]}</p>**

**<p>${p\[2]}, ${p\[3]}</p>**

**<h3>₹${p\[4]} / Hour</h3>**

**<button onclick="book(${i})">Try Demo Booking</button>**

**</div>`;**

**}).join("");**

**}**

**function book(i){**

**rate=people\[i]\[4];**

**document.getElementById("person").textContent=people\[i]\[0]+" - Demo Booking";**

**document.getElementById("hours").value=1;**

**calculate();**

**document.getElementById("booking").showModal();**

**}**

**function calculate(){**

**const amount=rate\*Number(document.getElementById("hours").value);**

**document.getElementById("total").innerHTML=**

**`<h3>Total: ₹${amount}</h3>**

**<p>Companion (70%): ₹${amount\*.7}</p>**

**<p>Platform (30%): ₹${amount\*.3}</p>`;**

**}**

**render();**

**</script>**

**</body>**

**</html>**





