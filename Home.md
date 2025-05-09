Welcome to the mywebsite wiki!
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>اشترك بالقناة</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Tajawal:wght@400;700&display=swap');
        
        body {
            font-family: 'Tajawal', sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            background: #f8f1e5;
            color: #333;
        }
        
        .container {
            text-align: center;
            padding: 40px;
            background: white;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            max-width: 500px;
            position: relative;
            overflow: hidden;
            border: 2px solid #ff6b6b;
        }
        
        h1 {
            color: #ff6b6b;
            font-size: 2.2rem;
            margin-bottom: 30px;
        }
        
        .btn {
            background: #ff6b6b;
            color: white;
            border: none;
            padding: 15px 40px;
            font-size: 1.2rem;
            font-weight: bold;
            cursor: pointer;
            border-radius: 50px;
            transition: all 0.3s ease;
            box-shadow: 0 5px 15px rgba(255, 107, 107, 0.4);
            position: relative;
            overflow: hidden;
        }
        
        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(255, 107, 107, 0.6);
            background: #ff5252;
        }
        
        .btn:active {
            transform: translateY(1px);
        }
        
        .message {
            font-size: 1.8rem;
            color: #ff6b6b;
            margin-top: 30px;
            opacity: 0;
            transform: translateY(20px);
            transition: all 0.5s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }
        
        .message.show {
            opacity: 1;
            transform: translateY(0);
        }
        
        .heart {
            color: #ff6b6b;
            font-size: 2rem;
            animation: pulse 1.5s infinite;
        }
        
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.3); }
            100% { transform: scale(1); }
        }
        
        .decoration {
            position: absolute;
            font-size: 3rem;
            color: rgba(255, 107, 107, 0.1);
            z-index: -1;
        }
        
        .decoration.top-left {
            top: 10px;
            left: 20px;
        }
        
        .decoration.bottom-right {
            bottom: 10px;
            right: 20px;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="decoration top-left"><i class="fas fa-heart"></i></div>
        <div class="decoration bottom-right"><i class="fas fa-heart"></i></div>
        
        <h1>مرحباً بكم في قناتنا</h1>
        <button class="btn" id="startBtn">بدء</button>
        <div class="message" id="subscribeMessage">
            <span>اشترك بالقناة</span>
            <i class="fas fa-heart heart"></i>
        </div>
    </div>

    <script>
        document.getElementById('startBtn').addEventListener('click', function() {
            const message = document.getElementById('subscribeMessage');
            
            // إظهار الرسالة مع القلب
            message.classList.add('show');
            
            // اهتزاز الزر عند الضغط
            this.style.transform = 'translateY(2px)';
            setTimeout(() => {
                this.style.transform = 'translateY(-3px)';
            }, 100);
        });
    </script>
</body>
</html>