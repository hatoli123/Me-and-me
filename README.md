# Me-and-me
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>😂😂😂</title>
    <style>
        body {
            background: linear-gradient(135deg, #0f172a, #020617);
            color: white;
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            text-align: center;
        }

        .box {
            background: #1e293b;
            padding: 35px;
            border-radius: 18px;
            box-shadow: 0 15px 40px rgba(0,0,0,0.5);
            animation: popIn 0.8s ease;
        }

        h1 {
            font-size: 2.4rem;
            margin-bottom: 15px;
        }

        p {
            font-size: 1.6rem;
            animation: shake 0.4s infinite;
        }

        .laugh {
            font-size: 2.2rem;
            margin-top: 15px;
            animation: bounce 0.6s infinite alternate;
        }

        @keyframes bounce {
            from { transform: translateY(0); }
            to { transform: translateY(-12px); }
        }

        @keyframes shake {
            0% { transform: translateX(0); }
            25% { transform: translateX(-3px); }
            50% { transform: translateX(3px); }
            75% { transform: translateX(-3px); }
            100% { transform: translateX(0); }
        }

        @keyframes popIn {
            from {
                transform
