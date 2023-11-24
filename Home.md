!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Advising System</title>
  <link rel="stylesheet" href="css2.css">
</head>
<body>
  <div class="container">
    <h1>Advising System</h1>
    <form id="advisingForm">
      <label for="question">Ask your question:</label>
      <textarea id="question" rows="4" required></textarea>
      <button type="button" onclick="submitQuestion()">Submit</button>
    </form>
    <div id="response"></div>
  </div>
  <script src="pup2.js"></script>
</body>
</html>

