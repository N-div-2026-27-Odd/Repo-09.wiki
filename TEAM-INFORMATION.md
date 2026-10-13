<!DOCTYPE html>
<html>
<head>
    <title>Engineering Design Worksheet</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 40px;
            background-color: #f4f6f9;
        }

        .container {
            max-width: 800px;
            margin: auto;
            background: white;
            padding: 30px;
            border: 1px solid #ccc;
            border-radius: 10px;
        }

        h2 {
            text-align: center;
            color: #1f4e79;
        }

        h3 {
            background-color: #1f4e79;
            color: white;
            padding: 12px;
        }

        label {
            display: block;
            margin-top: 15px;
            font-weight: bold;
        }

        input, textarea {
            width: 100%;
            padding: 10px;
            margin-top: 5px;
            box-sizing: border-box;
            border: 1px solid #aaa;
            border-radius: 4px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 15px;
        }

        th, td {
            border: 1px solid #777;
            padding: 12px;
            text-align: left;
        }

        th {
            background-color: #d9eaf7;
        }

        button {
            margin-top: 20px;
            padding: 12px 25px;
            background-color: #1f4e79;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        @media print {
            body { background: white; margin: 0; }
            .container { border: none; }
            button { display: none; }
        }
    </style>
</head>

<body>
<div class="container">

    <h2>ENGINEERING DESIGN WORKSHEET</h2>
    <h3>1. TEAM INFORMATION</h3>

    <label>Project Title:</label>
    <input type="text" placeholder="Enter project title">

    <label>Team Name:</label>
    <input type="text" placeholder="Enter team name">

    <label>College Name:</label>
    <input type="text" placeholder="Enter college name">

    <label>Department:</label>
    <input type="text" placeholder="Enter department">

    <label>Semester and Section:</label>
    <input type="text" placeholder="Enter semester and section">

    <h3>Team Members</h3>

    <table>
        <tr>
            <th>Sl. No.</th>
            <th>Name of Team Member</th>
            <th>USN</th>
            <th>Role</th>
        </tr>
        <tr>
            <td>1</td>
            <td><input type="text" placeholder="Name"></td>
            <td><input type="text" placeholder="USN"></td>
            <td><input type="text" placeholder="Role"></td>
        </tr>
        <tr>
            <td>2</td>
            <td><input type="text" placeholder="Name"></td>
            <td><input type="text" placeholder="USN"></td>
            <td><input type="text" placeholder="Role"></td>
        </tr>
        <tr>
            <td>3</td>
            <td><input type="text" placeholder="Name"></td>
            <td><input type="text" placeholder="USN"></td>
            <td><input type="text" placeholder="Role"></td>
        </tr>
        <tr>
            <td>4</td>
            <td><input type="text" placeholder="Name"></td>
            <td><input type="text" placeholder="USN"></td>
            <td><input type="text" placeholder="Role"></td>
        </tr>
    </table>

    <label>Project Guide Name:</label>
    <input type="text" placeholder="Enter guide name">

    <label>Academic Year:</label>
    <input type="text" placeholder="Enter academic year">

    <label>Project Description:</label>
    <textarea rows="4"
    placeholder="Briefly describe your project"></textarea>

    <button onclick="window.print()">Print Worksheet</button>

</div>
</body>
</html>