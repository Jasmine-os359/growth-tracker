# growth-tracker
个人成长轨迹记录网站
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>成长足迹 - 记录个人成长轨迹</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* 基础样式 */
        :root {
            --primary-color: #4a6fa5;
            --secondary-color: #6b8cbc;
            --accent-color: #ff7e5f;
            --light-color: #f5f7fa;
            --dark-color: #2c3e50;
            --text-color: #333;
            --border-radius: 8px;
            --box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--light-color);
            color: var(--text-color);
            line-height: 1.6;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* 导航栏 */
        header {
            background-color: white;
            box-shadow: var(--box-shadow);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 0;
        }

        .logo {
            display: flex;
            align-items: center;
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--primary-color);
        }

        .logo i {
            margin-right: 10px;
            font-size: 1.8rem;
        }

        .nav-links {
            display: flex;
            list-style: none;
        }

        .nav-links li {
            margin-left: 25px;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--dark-color);
            font-weight: 500;
            cursor: pointer;
        }

        .nav-links a:hover {
            color: var(--primary-color);
        }

        .auth-buttons {
            display: flex;
            gap: 15px;
        }

        .btn {
            padding: 8px 20px;
            border-radius: var(--border-radius);
            font-weight: 500;
            cursor: pointer;
            border: none;
            transition: all 0.3s ease;
        }

        .btn-outline {
            background: transparent;
            border: 2px solid var(--primary-color);
            color: var(--primary-color);
        }

        .btn-primary {
            background: var(--primary-color);
            color: white;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: var(--box-shadow);
        }

        /* 页面内容 */
        .page {
            display: none;
            padding: 40px 0;
            min-height: calc(100vh - 70px);
        }

        .page.active {
            display: block;
        }

        /* 首页样式 */
        .hero-section {
            text-align: center;
            padding: 60px 0;
        }

        .hero-section h1 {
            font-size: 2.5rem;
            margin-bottom: 20px;
            color: var(--dark-color);
        }

        .hero-section p {
            font-size: 1.2rem;
            max-width: 700px;
            margin: 0 auto 30px;
            color: var(--text-color);
        }

        .feature-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 50px;
        }

        .feature-card {
            background: white;
            padding: 25px;
            border-radius: var(--border-radius);
            box-shadow: var(--box-shadow);
            text-align: center;
        }

        .feature-card i {
            font-size: 2.5rem;
            color: var(--primary-color);
            margin-bottom: 15px;
        }

        .feature-card h3 {
            margin-bottom: 15px;
        }

        /* 登录注册表单 */
        .auth-container {
            max-width: 500px;
            margin: 0 auto;
            background: white;
            padding: 30px;
            border-radius: var(--border-radius);
            box-shadow: var(--box-shadow);
        }

        .auth-tabs {
            display: flex;
            margin-bottom: 20px;
            border-bottom: 1px solid #eee;
        }

        .auth-tab {
            padding: 10px 20px;
            cursor: pointer;
            font-weight: 500;
        }

        .auth-tab.active {
            color: var(--primary-color);
            border-bottom: 2px solid var(--primary-color);
        }

        .auth-form {
            display: none;
        }

        .auth-form.active {
            display: block;
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
        }

        .form-control {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: var(--border-radius);
            font-size: 1rem;
        }

        .form-control:focus {
            border-color: var(--primary-color);
            outline: none;
            box-shadow: 0 0 0 2px rgba(74, 111, 165, 0.2);
        }

        .error-message {
            color: #e74c3c;
            font-size: 0.9rem;
            margin-top: 5px;
            display: none;
        }

        /* 用户信息 */
        .user-info {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .user-avatar {
            width: 36px;
            height: 36px;
            border-radius: 50%;
            background-color: var(--primary-color);
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <!-- 导航栏 -->
    <header>
        <div class="container">
            <nav>
                <div class="logo">
                    <i class="fas fa-seedling"></i>
                    <span>成长足迹</span>
                </div>
                <ul class="nav-links">
                    <li><a class="nav-link" data-page="home">首页</a></li>
                    <li><a class="nav-link" data-page="timeline">成长轨迹</a></li>
                    <li><a class="nav-link" data-page="analysis">心情分析</a></li>
                    <li><a class="nav-link" data-page="settings">个人设置</a></li>
                    <li><a class="nav-link" data-page="about">关于我们</a></li>
                </ul>
                <div class="auth-buttons" id="authButtons">
                    <button class="btn btn-outline" id="loginBtn">登录</button>
                    <button class="btn btn-primary" id="registerBtn">注册</button>
                    <div class="user-info" id="userInfo" style="display: none;">
                        <div class="user-avatar" id="userAvatar">U</div>
                        <span id="userName">用户</span>
                        <button class="btn btn-outline" id="logoutBtn">退出登录</button>
                    </div>
                </div>
            </nav>
        </div>
    </header>

    <!-- 首页 -->
    <section id="home" class="page active">
        <div class="container">
            <div class="hero-section">
                <h1>记录您的成长足迹</h1>
                <p>成长足迹是一个帮助您记录个人成长历程的平台，通过文字、图片和视频，创建属于您自己的成长时间轴。</p>
                <button class="btn btn-primary" style="padding: 12px 30px; font-size: 1.1rem;" id="startBtn">开始记录</button>
            </div>
            
            <div class="feature-grid">
                <div class="feature-card">
                    <i class="fas fa-book"></i>
                    <h3>记录生活点滴</h3>
                    <p>通过文字记录您的想法、感悟和重要时刻，构建属于您的个人成长日记。</p>
                </div>
                <div class="feature-card">
                    <i class="fas fa-images"></i>
                    <h3>珍藏美好瞬间</h3>
                    <p>上传图片和视频，让您的成长轨迹更加生动形象，留住每一个珍贵瞬间。</p>
                </div>
                <div class="feature-card">
                    <i class="fas fa-chart-line"></i>
                    <h3>可视化成长历程</h3>
                    <p>通过时间轴清晰展示您的成长轨迹，回顾过去，展望未来。</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 登录注册页面 -->
    <section id="auth" class="page">
        <div class="container">
            <div class="auth-container">
                <div class="auth-tabs">
                    <div class="auth-tab active" data-tab="login">登录</div>
                    <div class="auth-tab" data-tab="register">注册</div>
                </div>
                
                <form id="loginForm" class="auth-form active">
                    <div class="form-group">
                        <label for="loginEmail">邮箱</label>
                        <input type="email" id="loginEmail" class="form-control" placeholder="请输入您的邮箱" required>
                    </div>
                    <div class="form-group">
                        <label for="loginPassword">密码</label>
                        <input type="password" id="loginPassword" class="form-control" placeholder="请输入您的密码" required>
                    </div>
                    <button type="submit" class="btn btn-primary" style="width: 100%;">登录</button>
                </form>
                
                <form id="registerForm" class="auth-form">
                    <div class="form-group">
                        <label for="registerName">用户名</label>
                        <input type="text" id="registerName" class="form-control" placeholder="请输入您的用户名" required>
                    </div>
                    <div class="form-group">
                        <label for="registerEmail">邮箱</label>
                        <input type="email" id="registerEmail" class="form-control" placeholder="请输入您的邮箱" required>
                    </div>
                    <div class="form-group">
                        <label for="registerPassword">密码</label>
                        <input type="password" id="registerPassword" class="form-control" placeholder="请输入您的密码" required>
                    </div>
                    <div class="form-group">
                        <label for="confirmPassword">确认密码</label>
                        <input type="password" id="confirmPassword" class="form-control" placeholder="请再次输入密码" required>
                    </div>
                    <button type="submit" class="btn btn-primary" style="width: 100%;">注册</button>
                </form>
            </div>
        </div>
    </section>

    <!-- 其他页面（简化版） -->
    <section id="timeline" class="page">
        <div class="container">
            <h2>成长轨迹</h2>
            <p>这里将显示您的成长记录时间轴</p>
            <button class="btn btn-primary" id="addMemoryBtn">添加记录</button>
        </div>
    </section>

    <section id="analysis" class="page">
        <div class="container">
            <h2>心情分析</h2>
            <p>这里将显示您的心情变化分析图表</p>
        </div>
    </section>

    <section id="settings" class="page">
        <div class="container">
            <h2>个人设置</h2>
            <p>这里可以修改您的个人信息和设置</p>
        </div>
    </section>

    <section id="about" class="page">
        <div class="container">
            <h2>关于我们</h2>
            <p>成长足迹 - 记录每一个成长的瞬间</p>
        </div>
    </section>

    <script>
        // 页面导航功能
        document.querySelectorAll('.nav-link').forEach(link => {
            link.addEventListener('click', function(e) {
                e.preventDefault();
                const pageId = this.getAttribute('data-page');
                
                // 隐藏所有页面
                document.querySelectorAll('.page').forEach(page => {
                    page.classList.remove('active');
                });
                
                // 显示目标页面
                document.getElementById(pageId).classList.add('active');
            });
        });

        // 登录/注册按钮功能
        document.getElementById('loginBtn').addEventListener('click', function() {
            document.querySelectorAll('.page').forEach(page => {
                page.classList.remove('active');
            });
            document.getElementById('auth').classList.add('active');
            document.querySelector('.auth-tab[data-tab="login"]').click();
        });

        document.getElementById('registerBtn').addEventListener('click', function() {
            document.querySelectorAll('.page').forEach(page => {
                page.classList.remove('active');
            });
            document.getElementById('auth').classList.add('active');
            document.querySelector('.auth-tab[data-tab="register"]').click();
        });

        // 开始记录按钮
        document.getElementById('startBtn').addEventListener('click', function() {
            document.querySelectorAll('.page').forEach(page => {
                page.classList.remove('active');
            });
            document.getElementById('auth').classList.add('active');
        });

        // 登录/注册标签切换
        document.querySelectorAll('.auth-tab').forEach(tab => {
            tab.addEventListener('click', function() {
                // 更新标签状态
                document.querySelectorAll('.auth-tab').forEach(t => {
                    t.classList.remove('active');
                });
                this.classList.add('active');
                
                // 显示对应表单
                const tabId = this.getAttribute('data-tab');
                document.querySelectorAll('.auth-form').forEach(form => {
                    form.classList.remove('active');
                });
                document.getElementById(tabId + 'Form').classList.add('active');
            });
        });

        // 表单提交
        document.getElementById('loginForm').addEventListener('submit', function(e) {
            e.preventDefault();
            const email = document.getElementById('loginEmail').value;
            const password = document.getElementById('loginPassword').value;
            
            if (email && password) {
                // 模拟登录成功
                document.getElementById('loginBtn').style.display = 'none';
                document.getElementById('registerBtn').style.display = 'none';
                document.getElementById('userInfo').style.display = 'flex';
                document.getElementById('userName').textContent = email.split('@')[0];
                
                alert('登录成功！');
                document.querySelectorAll('.page').forEach(page => {
                    page.classList.remove('active');
                });
                document.getElementById('timeline').classList.add('active');
            }
        });

        document.getElementById('registerForm').addEventListener('submit', function(e) {
            e.preventDefault();
            const name = document.getElementById('registerName').value;
            const email = document.getElementById('registerEmail').value;
            const password = document.getElementById('registerPassword').value;
            const confirmPassword = document.getElementById('confirmPassword').value;
            
            if (name && email && password && password === confirmPassword) {
                // 模拟注册成功
                document.getElementById('loginBtn').style.display = 'none';
                document.getElementById('registerBtn').style.display = 'none';
                document.getElementById('userInfo').style.display = 'flex';
                document.getElementById('userName').textContent = name;
                document.getElementById('userAvatar').textContent = name.charAt(0).toUpperCase();
                
                alert('注册成功！');
                document.querySelectorAll('.page').forEach(page => {
                    page.classList.remove('active');
                });
                document.getElementById('timeline').classList.add('active');
            } else if (password !== confirmPassword) {
                alert('两次输入的密码不一致！');
            }
        });

        // 退出登录
        document.getElementById('logoutBtn').addEventListener('click', function() {
            document.getElementById('loginBtn').style.display = 'block';
            document.getElementById('registerBtn').style.display = 'block';
            document.getElementById('userInfo').style.display = 'none';
            
            document.querySelectorAll('.page').forEach(page => {
                page.classList.remove('active');
            });
            document.getElementById('home').classList.add('active');
            
            alert('您已退出登录！');
        });

        // 添加记录按钮
        document.getElementById('addMemoryBtn').addEventListener('click', function() {
            alert('添加记录功能即将开放！');
        });

        console.log('网站加载完成！');
    </script>
</body>
</html>
