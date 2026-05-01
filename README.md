# Campus-Connect
Campus Connect is a swipe-based web platform that helps incoming college students find roommates, friends, and study partners at their university. Users create profiles, select their school, and match with others based on shared interests and lifestyle compatibility.
Campus Connect Website URL:
https://yourusername.github.io/campus-connect/

Name: LAUREN SHRAMKO
Date: April 30, 2026
Campus Connect Website Project

Created by: LAUREN SHRAMKO
Date: April 30, 2026

Description:
Campus Connect is a swipe-based web platform that helps incoming college students connect with roommates, friends, and study partners before arriving on campus. Users select their university, build a profile, and match with others based on shared interests and lifestyle compatibility.

Pages/Sections Included:
- Home Page
- University Selection Section
- About Section
- Compatibility Table Section

Features:
- Modern responsive design
- Swipe-style matching concept
- Compatibility-based matching system
- Clean, modern UI layout

Technologies Used:
- HTML
- CSS
- JavaScript 

Goal:
To help students build early connections before starting college.
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Campus Connect</title>
    <link rel="stylesheet" href="styles.css">
</head>

<body>

<header>
    <h1>Campus Connect</h1>
</header>

<section class="hero">
    <h2>Find your people before college starts</h2>
    <p>Swipe to connect with roommates, friends, and classmates.</p>
</section>

<section>
    <h2>How It Works</h2>
    <p>Select your university, create a profile, and start matching with students based on shared interests and lifestyle.</p>
</section>

<section>
    <h2>Compatibility Table</h2>

    <table>
        <tr>
            <th>Factor</th>
            <th>Weight</th>
        </tr>
        <tr>
            <td>Shared Interests</td>
            <td>40%</td>
        </tr>
        <tr>
            <td>Lifestyle Match</td>
            <td>40%</td>
        </tr>
        <tr>
            <td>Major</td>
            <td>20%</td>
        </tr>
    </table>
</section>

<footer>
    <p>Created by YOUR NAME — April 30, 2026</p>
</footer>

</body>
</html>
body {
    font-family: Arial, sans-serif;
    margin: 0;
    background: #0B0F19;
    color: white;
}

header {
    background: #4F46E5;
    padding: 20px;
    text-align: center;
}

.hero {
    padding: 80px 20px;
    text-align: center;
    background: linear-gradient(135deg, #4F46E5, #06B6D4);
}

section {
    padding: 40px;
}

table {
    width: 100%;
    border-collapse: collapse;
}

th, td {
    border: 1px solid white;
    padding: 10px;
    text-align: center;
}

footer {
    text-align: center;
    padding: 20px;
    background: #111827;
}
