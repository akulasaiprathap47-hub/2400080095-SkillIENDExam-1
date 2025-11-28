<!DOCTYPE html>
<html>
<head>
    <title>Multi-Step Student Form</title>
</head>
<body>

<h2>Student Registration</h2>

<!-- Step 1: Data Entry -->
<div id="step1">
    <h3>Step 1: Enter Details</h3>
    <label>Name:</label><br>
    <input type="text" id="name"><br><br>

    <label>Email:</label><br>
    <input type="email" id="email"><br><br>

    <button onclick="goNext()">Next</button>
</div>

<!-- Step 2: Summary -->
<div id="step2" style="display:none;">
    <h3>Step 2: Summary</h3>
    <p><b>Name:</b> <span id="displayName"></span></p>
    <p><b>Email:</b> <span id="displayEmail"></span></p>

    <button onclick="goBack()">Back</button>
</div>

<script>
function goNext() {
    // Get values
    let name = document.getElementById("name").value;
    let email = document.getElementById("email").value;

    // Show in summary
    document.getElementById("displayName").innerText = name;
    document.getElementById("displayEmail").innerText = email;

    // Move to step 2
    document.getElementById("step1").style.display = "none";
    document.getElementById("step2").style.display = "block";
}

function goBack() {
    document.getElementById("step2").style.display = "none";
    document.getElementById("step1").style.display = "block";
}
</script>

</body>
</html>
