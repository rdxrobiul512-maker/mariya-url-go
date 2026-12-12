
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MARIYA URL GO</title>
<style>
body {
  background: #101827;
  color: white;
  font-family: Arial;
  text-align: center;
  padding: 70px 15px;
}
input, button {
  padding: 15px;
  border: none;
  border-radius: 8px;
  margin: 8px;
  width: 85%;
  max-width: 350px;
}
button {
  background: #00c878;
  color: white;
  font-weight: bold;
  cursor: pointer;
}
.footer {
  margin-top: 70px;
  color: #00c878;
  font-size: 20px;
  font-weight: bold;
}
</style>
</head>
<body>
<h1>MARIYA URL GO</h1>
<p>Enter your original URL</p>

<input id="url" type="url"
placeholder="https://example.com">

<br>
<button onclick="go()">GO</button>

<div class="footer">
  POWERED BY MARIYA
</div>

<script>
function go() {
  let url = document.getElementById("url").value.trim();
  try {
    let link = new URL(url);
    if (!["https:", "http:"].includes(link.protocol)) {
      throw new Error();
    }
    window.location.href = link.href;
  } catch {
    alert("Please enter a valid URL");
  }
}
</script>
</body>
</html>
