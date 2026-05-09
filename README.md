<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<title>Gold App Morocco</title>

<style>
body {
    font-family: Arial;
    background: linear-gradient(135deg, #111, #1c1c1c);
    color: #fff;
    text-align: center;
}

.container {
    margin-top: 40px;
    padding: 20px;
}

.card {
    background: #222;
    padding: 20px;
    border-radius: 20px;
    box-shadow: 0 0 20px rgba(255,215,0,0.2);
    max-width: 350px;
    margin: auto;
}

h2 {
    color: gold;
}

input, select {
    width: 90%;
    padding: 12px;
    margin: 10px;
    border-radius: 10px;
    border: none;
    font-size: 16px;
}

.priceBox {
    font-size: 18px;
    margin-top: 10px;
    color: #ccc;
}

.result {
    margin-top: 20px;
    font-size: 28px;
    color: gold;
}

small {
    color: gray;
}
</style>

</head>
<body>

<div class="container">
<div class="card">

<h2>💰 سعر الذهب الآن</h2>

<div class="priceBox" id="livePrice">جاري التحميل...</div>

<input type="number" id="weight" placeholder="الوزن (غرام)">

<select id="karat">
    <option value="1">24K</option>
    <option value="0.875">21K</option>
    <option value="0.75">18K</option>
    <option value="0.583">14K</option>
</select>

<div class="result" id="result">0 درهم</div>

<small id="time"></small>

</div>
</div>

<script>
let goldGramMAD = 0;

// جلب السعر المباشر
async function getGoldPrice() {
    try {
        let res = await fetch("https://api.gold-api.com/price/XAU");
        let data = await res.json();

        let ounceUSD = data.price;

        // تحويل تقريبي: 1 أونصة = 31.1 غرام
        let gramUSD = ounceUSD / 31.1;

        // تحويل USD → MAD (تقريبي)
        goldGramMAD = gramUSD * 10;

        document.getElementById("livePrice").innerHTML =
            "سعر الغرام: " + goldGramMAD.toFixed(2) + " درهم";

        document.getElementById("time").innerHTML =
            "آخر تحديث: " + new Date().toLocaleTimeString();

        calculate();

    } catch (e) {
        document.getElementById("livePrice").innerHTML = "❌ خطأ في جلب السعر";
    }
}

// الحساب
function calculate() {
    let weight = document.getElementById("weight").value || 0;
    let karat = document.getElementById("karat").value;

    let total = weight * karat * goldGramMAD;

    document.getElementById("result").innerHTML =
        total.toFixed(2) + " درهم";
}

// تحديث تلقائي
setInterval(getGoldPrice, 30000);

// إعادة الحساب عند التغيير
document.getElementById("weight").addEventListener("input", calculate);
document.getElementById("karat").addEventListener("change", calculate);

// أول تشغيل
getGoldPrice();
</script>

</body>
</html>
