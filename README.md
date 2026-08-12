<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Phoenix Life</title>
    <style>
        /* Reset and Theme Customization */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #CE1126; /* Vibrant red base background */
            color: #FFFFFF;
            height: 100vh;
            display: flex;
            flex-direction: column;
            overflow: hidden;
        }

        /* Gateway Sign In Screen Overlay */
        .gateway-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: #CE1126; /* Pure red gateway background */
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 9999;
            transition: opacity 0.4s ease, transform 0.4s ease;
        }
        .gateway-overlay.unlocked {
            opacity: 0;
            pointer-events: none;
            transform: scale(1.02);
        }
        .login-card {
            background: rgba(0, 0, 0, 0.9); /* Dark card body for high contrast */
            border: 3px solid #D4AF37; /* Thick minimalist gold line */
            border-radius: 12px;
            padding: 40px;
            width: 90%;
            max-width: 420px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.6);
            text-align: center;
        }
        .login-card h2 {
            color: #D4AF37; 
            text-transform: uppercase;
            letter-spacing: 3px;
            margin-bottom: 10px;
            font-size: 1.8rem;
        }
        .login-subtitle {
            font-size: 0.9rem;
            color: #FFFFFF;
            margin-bottom: 30px;
            opacity: 0.9;
            letter-spacing: 1px;
        }
        .form-group {
            margin-bottom: 20px;
            text-align: left;
        }
        .form-group label {
            display: block;
            margin-bottom: 8px;
            color: #D4AF37; 
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        .form-group input {
            width: 100%;
            padding: 12px 15px;
            background: rgba(255, 255, 255, 0.1);
            border: 1px solid #D4AF37;
            border-radius: 6px;
            color: #FFF;
            font-size: 1rem;
            outline: none;
        }
        .form-group input:focus {
            border-color: #FFFFFF;
            box-shadow: 0 0 8px rgba(212, 175, 55, 0.5);
        }
        .error-message {
            color: #FF4D4D;
            font-size: 0.85rem;
            margin-bottom: 15px;
            display: none;
            font-weight: bold;
        }

        /* Navigation Header */
        header {
            width: 100%;
            padding: 15px 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 3px solid #D4AF37; 
            background: #B00F1E; 
        }
        .brand-area {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        .mini-logo-box {
            width: 35px;
            height: 35px;
            border: 2px solid #D4AF37; 
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 0.65rem;
            font-weight: bold;
            color: #D4AF37;
            background: rgba(0,0,0,0.4);
        }
        .brand-name {
            font-size: 1.3rem;
            font-weight: bold;
            color: #D4AF37; 
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        /* Pure Red Anthem Container Box */
        .anthem-container-box {
            width: 220px;
            height: 45px;
            background: #CE1126; /* Color lock background spot to match theme */
            border: 2px solid #D4AF37; 
            border-radius: 6px;
            overflow: hidden;
        }
        .anthem-container-box iframe {
            width: 100%;
            height: 100%;
            border: none;
        }

        /* Main Workspace Grid Split */
        .workspace-container {
            flex: 1;
            display: grid;
            grid-template-columns: 1fr 1fr 1fr;
            gap: 15px;
            padding: 15px;
            background: #CE1126; 
            overflow: hidden;
        }

        /* Column Interface Box Panels */
        .panel {
            background: rgba(0, 0, 0, 0.85); 
            border: 2px solid #D4AF37; 
            border-radius: 8px;
            display: flex;
            flex-direction: column;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(0,0,0,0.4);
        }
        .panel-header {
            background: rgba(212, 175, 55, 0.15);
            border-bottom: 2px solid #D4AF37;
            padding: 12px;
            font-size: 0.95rem;
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 1px;
            color: #D4AF37;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        /* App Frames Layouts */
        .wrapper-frame {
            flex: 1;
            background: #000000;
        }
        .wrapper-frame iframe {
            width: 100%;
            height: 100%;
            border: none;
        }

        /* Event Chart Editor Styles */
        .chart-wrapper {
            flex: 1;
            padding: 15px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }
        .event-table {
            width: 100%;
            border-collapse: collapse;
            background: rgba(255,255,255,0.05);
        }
        .event-table th, .event-table td {
            border: 1px solid rgba(212, 175, 55, 0.4);
            padding: 10px;
            text-align: left;
        }
        .event-table th {
            background: rgba(0,0,0,0.5);
            color: #D4AF37;
            font-size: 0.85rem;
        }
        .event-table input {
            width: 100%;
            background: transparent;
            border: none;
            color: #FFF;
            font-size: 0.95rem;
            outline: none;
            padding: 4px;
        }
        .event-table input:focus {
            background: rgba(212, 175, 55, 0.15);
            border-bottom: 1px solid #D4AF37;
        }
        .chart-actions {
            display: flex;
            gap: 10px;
        }
        .btn {
            flex: 1;
            padding: 12px;
            background: #D4AF37; 
            color: #CE1126; 
            border: none;
            border-radius: 4px;
            font-weight: bold;
            text-transform: uppercase;
            font-size: 0.85rem;
            cursor: pointer;
            transition: all 0.2s ease;
        }
        .btn:hover {
            background: #FFFFFF;
            color: #000000;
        }
        .btn-secondary {
            background: transparent;
            border: 1px solid #D4AF37;
            color: #D4AF37;
        }
        .btn-secondary:hover {
            background: rgba(212, 175, 55, 0.2);
            color: #FFFFFF;
        }
    </style>
</head>
<body>

    <!-- Gateway Sign In Interface -->
    <div class="gateway-overlay" id="gatewayScreen">
        <div class="login-card">
            <h2>Phoenix Gateway</h2>
            <div class="login-subtitle">Authorization Required</div>
            
            <div class="error-message" id="loginError">Access Denied: Invalid Credentials</div>
            
            <form onsubmit="verifyGatewayAccess(event)">
                <div class="form-group">
                    <label for="gatewayName">Operator Name</label>
                    <input type="text" id="gatewayName" required placeholder="Enter username...">
                </div>
                <div class="form-group">
                    <label for="gatewayPass">Passcode</label>
                    <input type="password" id="gatewayPass" required placeholder="••••••••">
                </div>
                <button type="submit" class="btn">Authenticate</button>
            </form>
        </div>
    </div>

    <!-- Main Secured Hub Layout -->
    <header>
        <div class="brand-area">
            <div class="mini-logo-box">PHX</div>
            <div class="brand-name">Phoenix Life</div>
        </div>
        <!-- Safe static theme-locked audio frame wrapper -->
        <div class="anthem-container-box">
            <iframe src="https://suno.com" allow="encrypted-media"></iframe>
        </div>
    </header>

    <div class="workspace-container">
        
        <!-- Left Side Pane: Video Conferencing Grid -->
        <div class="panel">
            <div class="panel-header">
                <span>📹 Video Conference</span>
                <span style="font-size: 0.75rem; color: #D4AF37;">Live Room</span>
            </div>
            <div class="wrapper-frame">
                <iframe src="https://jit.si" allow="camera; microphone; fullscreen; display-capture; autoplay"></iframe>
            </div>
        </div>

        <!-- Center Pane: Schedule Matrix Manager -->
        <div class="panel">
            <div class="panel-header">
                <span>📅 Dynamic Event Chart</span>
                <span style="font-size: 0.75rem; color: #FFFFFF; cursor:pointer;" onclick="saveEvents()">💾 Auto-Saves</span>
            </div>
            <div class="chart-wrapper">
                <table class="event-table" id="eventTable">
