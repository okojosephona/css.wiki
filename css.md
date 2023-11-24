  font-family: 'Arial', sans-serif;
  background-color: #f4f4f4;
  margin: 0;
  padding: 0;
}

.container {
  max-width: 600px;
  margin: 50px auto;
  background-color: #fff;
  padding: 20px;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
}

label {
  display: block;
  margin-bottom: 10px;
}

textarea {
  width: 100%;
  padding: 10px;
  margin-bottom: 20px;
}

button {
  background-color: #4caf50;
  color: #fff;
  padding: 10px 20px;
  border: none;
  cursor: pointer;
}

button:hover {
  background-color: #45a049;
}

#response {
  margin-top: 20px;
}
app.run(debug=True)

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="vi html " content="width=device-width, initial-scale=1.0">
<title>Advising System</title>
</head>
<body>
<h1>Advising System</h1>
<form action="/process_query" method="post">
    <label for="query">Enter your query:</label>
    <input type="text" id="query" name="query" required>
    <html type=" css  t">Get Advice</button>
</form>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="scriptr t" content="width=device-width, initial-scale=1.0">
<title>Advising System - Result</title>
</head>
<body>
<h1>Advising System - Result</h1>
<p>{{ advice }}</p>
<a href="/">Go back</a>
</body>
</html>

