# Simple-log-in-form-
<!DOCTYPE html>
<html>
<head>
    <title>Travel Login</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f2f6f9;
        }
        .login-box {
            width: 300px;
            margin: 100px auto;
            padding: 20px;
            background: white;
            border-radius: 6px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
            text-align: center;
        }
        input {
            width: 100%;
            padding: 8px;
            margin: 10px 0;
        }
        button {
            width: 100%;
            padding: 8px;
            background: #2196f3;
            color: white;
            border: none;
            cursor: pointer;
        }
        button:hover {
            background: #1976d2;
        }
        a {
            font-size: 12px;
            text-decoration: none;
        }
    </style>
</head>
<body>

<div class="login-box">
    <h3>Travel Login</h3>
    <form>
        <input type="text" placeholder="Username" required>
        <input type="password" placeholder="Password" required>
        <button type="submit">Login</button>
        <p><a href="#">Forgot Password?</a></p>
    </form>
</div>

</body>
</html>
