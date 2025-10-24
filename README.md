# Naanmudhalvan--Aadhar
Demo for aadhar verification project 

Navigation Menu
Aadhar-Verification-System

Code
Issues
Commit 4d5bbfb
preethi-240106
preethi-240106
authored
last week
Verified
index.html
Aadhar verifation project
main
1 parent 
2a83884
 commit 
4d5bbfb
1 file changed
 
‎README.md‎
Original file line number	Diff line number	Diff line change
@@ -1 +1,51 @@
# Aadhar-Verification-System
# Aadhar-Verification-System
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Aadhaar Verification System</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #e8f5e9;
      display: flex; flex-direction: column;
      align-items: center; justify-content: center;
      height: 100vh;
    }
    .box {
      background: #d0f0d0; padding: 30px; border-radius: 20px;
      box-shadow: 0 0 10px #aaa; width: 300px; text-align: center;
    }
    input, button {
      width: 90%; padding: 10px; margin-top: 10px; border-radius: 10px;
      border: 1px solid #ccc;
    }
    button {
      background-color: #4caf50; color: white; border: none;
    }
  </style>
</head>
<body>
  <div class="box">
    <h2>Aadhaar Verification</h2>
    <input type="text" id="aadhaar" placeholder="Enter Aadhaar Number" maxlength="12" />
    <button onclick="verify()">Verify</button>
    <p id="result"></p>
  </div>
  <script>
    function verify() {
      const num = document.getElementById("aadhaar").value;
      const result = document.getElementById("result");
      if (/^[0-9]{12}$/.test(num)) {
        result.textContent = "✅ Aadhaar Number is Valid (Demo Verification)";
        result.style.color = "green";
      } else {
        result.textContent = "❌ Invalid Aadhaar Number";
        result.style.color = "red";
      }
    }
  </script>
</body>
</html>
