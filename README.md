
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Match Predictor AI</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#0b1220;color:#fff;font-family:Arial,sans-serif;padding:20px}
header{text-align:center;padding:25px 10px}
h1{color:#43e6a0;margin-bottom:8px}
p{color:#aab6ca}
.card{background:#172338;padding:18px;border-radius:15px;margin:15px 0}
h2{font-size:18px;color:#43e6a0}
button{background:#43e6a0;color:#07140f;border:0;padding:14px;border-radius:10px;font-weight:bold;width:100%;font-size:16px}
select{width:100%;padding:13px;border-radius:9px;background:#0b1220;color:white;border:1px solid #40516c;margin:10px 0}
.result{padding:14px;background:#0b1728;border-radius:10px;margin-top:12px}
footer{text-align:center;color:#8492a8;font-size:12px;margin-top:25px}
</style>
</head>
<body>
<header>
<h1>⚽ MATCH PREDICTOR AI</h1>
<p>منصة تحليل وتوقع مباريات كرة القدم</p>
</header>

<div class="card">
<h2>إعدادات التحليل</h2>
<label>اختار نوع الرهان</label>
<select id="market">
<option value="btts">كلا الفريقين يسجلان</option>
<option value="over25">أكثر من 2.5 أهداف</option>
<option value="both">كلا الفريقين يسجلان + أكثر من 2.5</option>
</select>
<button onclick="analyze()">ابدأ التحليل</button>
</div>

<div class="card">
<h2>نتائج التحليل</h2>
<div id="result" class="result">
في انتظار ربط مصدر المباريات...
</div>
</div>

<div class="card">
<h2>حالة النظام</h2>
<p id="status">الواجهة جاهزة — محرك البيانات غير مربوط بعد.</p>
</div>

<footer>Match Predictor AI | التحليل احتمالي وليس ضماناً للنتائج</footer>

<script>
function analyze(){
document.getElementById("result").innerHTML=
"لم يتم ربط مصدر المباريات بعد. لن نقدم توقعات وهمية.";
}
</script>
</body>
</html>
