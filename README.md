
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ProSMM - Social Media Panel</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* CSS Variables for Modern Theme */
        :root {
            --primary-color: #4361ee;
            --secondary-color: #3f37c9;
            --bg-color: #f4f7fe;
            --sidebar-bg: #111c43;
            --sidebar-text: #a3aed1;
            --card-bg: #ffffff;
            --text-dark: #2b3674;
            --text-muted: #a3aed1;
            --border-color: #e2e8f0;
            --success: #05cd99;
            --warning: #ffce20;
            --danger: #ee5d50;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-dark);
        }

        /* View Manager */
        .view-section { display: none; }
        .view-section.active { display: flex; min-height: 100vh; }

        /* Auth Page (Login/Signup) */
        #auth-view {
            justify-content: center;
            align-items: center;
            background: linear-gradient(135deg, var(--primary-color), var(--sidebar-bg));
        }

        .auth-card {
            background: var(--card-bg);
            padding: 40px;
            border-radius: 20px;
            width: 100%;
            max-width: 400px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            text-align: center;
        }

        .auth-card h2 { margin-bottom: 20px; color: var(--text-dark); }
        .auth-card input {
            width: 100%;
            padding: 12px 15px;
            margin: 10px 0;
            border: 1px solid var(--border-color);
            border-radius: 8px;
            outline: none;
        }
        .btn {
            background: var(--primary-color);
            color: white;
            padding: 12px 20px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            width: 100%;
            font-size: 16px;
            font-weight: 600;
            transition: 0.3s;
        }
        .btn:hover { background: var(--secondary-color); }
        .toggle-auth { color: var(--primary-color); cursor: pointer; margin-top: 15px; display: block; font-size: 14px; }

        /* Panel Layout (User & Admin) */
        .sidebar {
            width: 260px;
            background-color: var(--sidebar-bg);
            color: var(--sidebar-text);
            padding: 20px 0;
            display: flex;
            flex-direction: column;
        }
        
        .logo {
            font-size: 24px;
            font-weight: bold;
            color: white;
            text-align: center;
            padding-bottom: 20px;
            border-bottom: 1px solid rgba(255,255,255,0.1);
            margin-bottom: 20px;
        }

        .nav-item {
            padding: 15px 25px;
            display: flex;
            align-items: center;
            gap: 15px;
            cursor: pointer;
            transition: 0.3s;
        }

        .nav-item:hover, .nav-item.active {
            background: rgba(255,255,255,0.1);
            color: white;
            border-left: 4px solid var(--primary-color);
        }

        .main-content {
            flex: 1;
            display: flex;
            flex-direction: column;
        }

        .topbar {
            background: var(--card-bg);
            padding: 20px 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 10px rgba(0,0,0,0.02);
        }

        .balance-badge {
            background: var(--bg-color);
            padding: 8px 15px;
            border-radius: 20px;
            font-weight: bold;
            color: var(--primary-color);
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .content-area {
            padding: 30px;
            overflow-y: auto;
        }

        /* Dashboard Cards */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .stat-card {
            background: var(--card-bg);
            padding: 25px;
            border-radius: 15px;
            display: flex;
            align-items: center;
            gap: 20px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.03);
        }

        .stat-icon {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
        }
        
        .icon-blue { background: rgba(67, 97, 238, 0.1); color: var(--primary-color); }
        .icon-green { background: rgba(5, 205, 153, 0.1); color: var(--success); }
        .icon-orange { background: rgba(255, 206, 32, 0.1); color: var(--warning); }

        .stat-details h4 { color: var(--text-muted); font-size: 14px; font-weight: 500; }
        .stat-details h2 { color: var(--text-dark); font-size: 24px; margin-top: 5px; }

        /* Order Form */
        .card {
            background: var(--card-bg);
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.03);
            margin-bottom: 20px;
        }

        .card-title { margin-bottom: 20px; font-size: 18px; border-bottom: 1px solid var
