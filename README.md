

<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kalkulator Sifat Koligatif</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg, #071b3a, #1265a8);
  color: #fff;
  min-height: 100vh;
  padding: 25px 15px;
}

.container {
  max-width: 650px;
  margin: auto;
}

header {
  text-align: center;
  margin-bottom: 25px;
}

header h1 {
  font-size: 27px;
  color: #75d8ff;
}

header p {
  color: #d6eaff;
}

.card {
  background: white;
  color: #17304c;
  padding: 22px;
  border-radius: 15px;
  margin-bottom: 18px;
  box-shadow: 0 5px 20px #00152c55;
}

.card h2 {
  color: #0877bd;
  font-size: 20px;
}

label {
  display: block;
  margin-top: 13px;
  font-weight: bold;
}

input {
  width: 100%;
  padding: 12px;
  margin-top: 6px;
  border: 1px solid #b9c9d8;
  border-radius: 8px;
  font-size: 15px;
}

button {
  width: 100%;
  padding: 13px;
  margin-top: 18px;
  background: #087fc3;
  border: none;
  border-radius: 8px;
  color: white;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
}

button:hover {
  background: #075d96;
}

.result {
  background: #e5f5ff;
  padding: 14px;
  border-radius: 8px;
  margin-top: 15px;
  color: #075b8e;
  font-weight: bold;
  display: none;
  overflow-wrap: anywhere;
}

.formula {
  font-size: 14px;
  color: #65788a;
  margin-top: 8px;
}

footer {
  text-align: center;
  padding: 15px;
  color: #d6eaff;
  font-size: 13px;
}
</style>
</head>

<body>

<div class="container">

<header>
  <h1>🧪 KALKULATOR SIFAT KOLIGATIF</h1>
  <p>Kalkulator Kimia - Larutan</p>
  <p>Hitung sifat koligatif larutan dengan mudah!</p>
</header>

<!-- KENAIKAN TITIK DIDIH -->
<div class="card">
<h2>1. Kenaikan Titik Didih</h2>
<p class="formula">ΔTb = i × Kb × m</p>

<label>Faktor Van't Hoff (i)</label>
<input type="number" id="i1" value="1" step="any">

<label>Konstanta Kb (°C kg/mol)</label>
<input type="number" id="kb" value="0.512" step="any">

<label>Molalitas (mol/kg)</label>
<input type="number" id="m1" step="any" placeholder="Masukkan molalitas">

<button onclick="hitungDidih()">Hitung</button>
<div class="result" id="hasil1"></div>
</div>

<!-- PENURUNAN TITIK BEKU -->
<div class="card">
<h2>2. Penurunan Titik Beku</h2>
<p class="formula">ΔTf = i × Kf × m</p>

<label>Faktor Van't Hoff (i)</label>
<input type="number" id="i2" value="1" step="any">

<label>Konstanta Kf (°C kg/mol)</label>
<input type="number" id="kf" value="1.86" step="any">

<label>Molalitas (mol/kg)</label>
<input type="number" id="m2" step="any" placeholder="Masukkan molalitas">

<button onclick="hitungBeku()">Hitung</button>
<div class="result" id="hasil2"></div>
</div>

<!-- TEKANAN OSMOTIK -->
<div class="card">
<h2>3. Tekanan Osmotik</h2>
<p class="formula">π = i × M × R × T</p>

<label>Faktor Van't Hoff (i)</label>
<input type="number" id="i3" value="1" step="any">

<label>Molaritas (mol/L)</label>
<input type="number" id="M" step="any" placeholder="Masukkan molaritas">

<label>Suhu (°C)</label>
<input type="number" id="T" value="27" step="any">

<button onclick="hitungOsmotik()">Hitung</button>
<div class="result" id="hasil3"></div>
</div>

<!-- PENURUNAN TEKANAN UAP -->
<div class="card">
<h2>4. Penurunan Tekanan Uap</h2>
<p class="formula">ΔP = X terlarut × P°</p>

<label>Mol zat terlarut (mol)</label>
<input type="number" id="ns" step="any">

<label>Mol pelarut (mol)</label>
<input type="number" id="np" step="any">

<label>Tekanan uap pelarut murni (mmHg)</label>
<input type="number" id="p0" step="any">

<button onclick="hitungUap()">Hitung</button>
<div class="result" id="hasil4"></div>
</div>

<footer>
  <p>© 2026 Kalkulator Sifat Koligatif Larutan</p>
  <p>Media Pembelajaran Kimia</p>
</footer>

</div>

<script>
function angka(id) {
  return Number(document.getElementById(id).value);
}

function tampil(id, teks) {
  const el = document.getElementById(id);
  el.innerHTML = teks;
  el.style.display = "block";
}

function validasi(id, ...nilai) {
  if (nilai.some(x => !Number.isFinite(x)) ||
      nilai.some(x => x <= 0)) {
    tampil(id, "Masukkan semua angka yang valid dan lebih besar dari 0!");
    return false;
  }
  return true;
}

function hitungDidih() {
  let i = angka("i1");
  let kb = angka("kb");
  let m = angka("m1");

  if (!validasi("hasil1", i, kb, m)) return;

  let hasil = i * kb * m;

  tampil("hasil1",
    "Kenaikan titik didih (ΔTb) = " +
    hasil.toFixed(4) + " °C"
  );
}

function hitungBeku() {
  let i = angka("i2");
  let kf = angka("kf");
  let m = angka("m2");

  if (!validasi("hasil2", i, kf, m)) return;

  let hasil = i * kf * m;

  tampil("hasil2",
    "Penurunan titik beku (ΔTf) = " +
    hasil.toFixed(4) + " °C"
  );
}

function hitungOsmotik() {
  let i = angka("i3");
  let M = angka("M");
  let suhu = angka("T") + 273.15;

  if (!validasi("hasil3", i, M, suhu)) return;

  const R = 0.082057;
  let hasil = i * M * R * suhu;

  tampil("hasil3",
    "Tekanan osmotik (π) = " +
    hasil.toFixed(4) + " atm"
  );
}

function hitungUap() {
  let ns = angka("ns");
  let np = angka("np");
  let p0 = angka("p0");

  if (!validasi("hasil4", ns, np, p0)) return;

  let x = ns / (ns + np);
  let dp = x * p0;
  let p = p0 - dp;

  tampil("hasil4",
    "Fraksi mol zat terlarut = " + x.toFixed(4) +
    "<br>Penurunan tekanan uap (ΔP) = " +
    dp.toFixed(4) + " mmHg" +
    "<br>Tekanan uap larutan (P) = " +
    p.toFixed(4) + " mmHg"
  );
}
</script>

</body>
</html>
