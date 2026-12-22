<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>TechFest Registration</title>
</head>
<body>
  <a href="../index.html">← Back to Home</a>

  <h1>TechFest 2027 - Registration</h1>
  <p>TechFest is our annual college event with coding, robotics and design contests.</p>

  <form action="#" method="post">
    <p><label for="name">Name:</label>
       <input type="text" id="name" name="name" required></p>
    <p><label for="email">Email:</label>
       <input type="email" id="email" name="email" required></p>
    <p><label for="phone">Phone (10 digits):</label>
       <input type="tel" id="phone" name="phone" pattern="[0-9]{10}" required></p>
    <p><label for="dob">Date of Birth:</label>
       <input type="date" id="dob" name="dob" required></p>
    <p><label for="category">Event Category:</label>
       <select id="category" name="category" required>
         <option value="">-- Select --</option>
         <option value="coding">Coding Contest</option>
         <option value="robotics">Robotics</option>
         <option value="design">Web Design</option>
       </select></p>
    <p><input type="checkbox" id="terms" name="terms" required>
       <label for="terms">I accept the event terms and conditions</label></p>
    <button type="submit">Submit</button>
    <button type="reset">Reset</button>
  </form>
</body>
</html>
