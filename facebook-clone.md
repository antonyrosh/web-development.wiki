Welcome to the web-development wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Facebook Clone - Login</title>
    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: #f0f2f5;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }
        
        .login-container {
            background: white;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
            width: 300px;
        }

        .login-container h2 {
            text-align: center;
            margin-bottom: 20px;
            color: #4267B2;
        }

        .login-container label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
        }

        .login-container input[type="text"], 
        .login-container input[type="password"],
        .login-container input[type="date"] {
            width: 100%;
            padding: 10px;
            margin-bottom: 15px;
            border-radius: 5px;
            border: 1px solid #ddd;
        }

        .login-container .gender {
            display: flex;
            justify-content: space-between;
            margin-bottom: 15px;
        }

        .login-container .gender label {
            font-weight: normal;
        }

        .login-container button {
            width: 100%;
            padding: 10px;
            background: #4267B2;
            color: white;
            border: none;
            border-radius: 5px;
            font-size: 16px;
            cursor: pointer;
        }

        .login-container button:hover {
            background: #365899;
        }
        .logo-text{
            color: white;
            font-size: 40px;
            text-decoration: black;
            font-family: Helvice Neue, Helvetica
            Arial, sans-serif;
            margin-left: 170px;
        } 
        
    </style>
</head>
<body>
    <div class="login-container">
        <h2>Fake book</h2>
        <form>
            <label for="first-name">First Name:</label>
            <input type="text" id="first-name" name="first-name" required>
            
            <label for="last-name">Last Name:</label>
            <input type="text" id="last-name" name="last-name" required>
            
            <label for="password">New Password:</label>
            <input type="password" id="password" name="password" required>
            
            <label for="birthday">Birthday:</label>
            <input type="date" id="birthday" name="birthday" value="1987-09-26" required>
            
            <div class="gender">
                <div>
                    <input type="radio" id="male" name="gender" value="male" checked>
                    <label for="male">Male</label>
                </div>
                <div>
                    <input type="radio" id="female" name="gender" value="female">
                    <label for="female">Female</label>
                </div>
            </div>
            
            <button type="submit">Sign Up</button>
        </form>
    </div>
</body>
</html>