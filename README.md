# CINV-Risk-Management-Amravati-cinv-care-ssh-sujan-chemotherapy-induced-nausea-website-
Patient education website on Chemotherapy Induced Nausea Vomiting for Super Speciality Hospital &amp; Sujan Cancer Hospital, Amravati`
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CINV Care - Amravati</title>
<style>
    body {font-family: Arial; margin:0; padding:20px; background:#f0f8ff;}
    .container {max-width:800px; margin:auto; background:white; padding:20px; border-radius:10px; box-shadow:0 0 10px #ccc;}
    h1 {color:#004d99; text-align:center;}
    .risk-box {padding:15px; margin:10px 0; border-radius:8px; font-weight:bold;}
    .high {background:#ffcccc; color:#990000;}
    .mod {background:#fff3cd; color:#856404;}
    .low {background:#d4edda; color:#155724;}
    button {background:#004d99; color:white; padding:10px 20px; border:none; border-radius:5px; cursor:pointer;}
</style>
</head>
<body>
<div class="container">
    <h1>CINV CARE - Amravati</h1>
    <p><b>Chemotherapy Induced Nausea & Vomiting Risk Assessment</b></p>
    <p><i>In association with Super Speciality Hospital & Sujan Cancer Hospital</i></p>

    <h3>CINV Risk Calculator</h3>
    <form id="riskForm">
        <label>Age: <input type="number" id="age" required></label><br><br>
        <label>Gender: 
            <select id="gender">
                <option value="female">Female</option>
                <option value="male">Male</option>
            </select>
        </label><br><br>
        <label>Chemo Emetogenic Risk:
            <select id="chemo">
                <option value="4">High Risk - HEC</option>
                <option value="3">Moderate Risk - MEC</option>
                <option value="2">Low Risk - LEC</option>
            </select>
        </label><br><br>
        <label><input type="checkbox" id="history"> History of Nausea/Vomiting</label><br>
        <label><input type="checkbox" id="anxiety"> Anxiety before Chemo</label><br><br>
        <button type="button" onclick="calculateRisk()">Check My Risk</button>
    </form>

    <div id="result"></div>

    <h3>When to Contact Doctor</h3>
    <ul>
        <li>Vomiting more than 3 times in 24 hours</li>
        <li>Not able to drink fluids for 24 hours</li>
        <li>Fever >100.4 F</li>
    </ul>
</div>

<script>
function calculateRisk(){
    let score = 0;
    let chemo = parseInt(document.getElementById('chemo').value);
    let age = parseInt(document.getElementById('age').value);
    let gender = document.getElementById('gender').value;
    let history = document.getElementById('history').checked;
    let anxiety = document.getElementById('anxiety').checked;

    score = score + chemo;
    if(age < 50) score++;
    if(gender == 'female') score++;
    if(history) score++;
    if(anxiety) score++;

    let resultDiv = document.getElementById('result');
    if(score >= 7){
        resultDiv.innerHTML = '<div class="risk-box high">HIGH RISK for CINV. Discuss 4-drug prophylaxis with your Oncologist.</div>';
    } else if(score >= 5){
        resultDiv.innerHTML = '<div class="risk-box mod">MODERATE RISK for CINV. Discuss 3-drug prophylaxis with your Oncologist.</div>';
    } else {
        resultDiv.innerHTML = '<div class="risk-box low">LOW RISK for CINV. Standard prophylaxis is enough.</div>';
    }
}
</script>
</body>
</html>
