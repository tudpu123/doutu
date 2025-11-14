<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>跳转页面</title>
    <!-- 添加QQ浏览器兼容meta标签 -->
    <meta name="format-detection" content="telephone=no">
    <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">
    <style>
        body {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            margin: 0;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
            background-color: #f5f5f5;
        }
        .container {
            text-align: center;
            padding: 2rem;
            background-color: white;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
        }
        h1 {
            color: #333;
            margin-bottom: 1rem;
        }
        p {
            color: #666;
            margin-bottom: 2rem;
        }
        .link-btn {
            display: inline-block;
            padding: 10px 20px;
            background-color: #1890ff;
            color: white;
            text-decoration: none;
            border-radius: 4px;
            font-size: 16px;
            transition: background-color 0.3s;
        }
        .link-btn:hover {
            background-color: #40a9ff;
        }
        .timer {
            color: #999;
            margin-top: 2rem;
            font-size: 14px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>正在跳转...</h1>
        <p>如果您没有自动跳转到目标页面，请点击下方链接：</p>
        <a href="https://tudpu123.github.io/tcq.CCCC/" class="link-btn" target="_blank">访问目标页面</a>
        <p class="timer">将在 <span id="countdown">5</span> 秒后自动跳转</p>
    </div>

    <script>
        // 自动跳转功能
        let countdown = 5;
        const countdownElement = document.getElementById('countdown');
        const timer = setInterval(() => {
            countdown--;
            countdownElement.textContent = countdown;
            if (countdown <= 0) {
                clearInterval(timer);
                // 使用window.open确保在QQ浏览器中能正常打开
                window.open('https://tudpu123.github.io/tcq.CCCC/', '_blank');
            }
        }, 1000);
    </script>
</body>
</html>
