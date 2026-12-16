<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KB-STUDIO - AI ভিডিও জেনারেটর</title>
    <style>
        :root {
            --bg-dark: #0f172a;
            --card-bg: #1e293b;
            --input-bg: #0f172a;
            --primary: #3b82f6;
            --success: #10b981;
            --danger: #ef4444;
            --purple: #8b5cf6;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
        }
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        body {
            background-color: var(--bg-dark);
            color: var(--text-main);
            padding: 20px;
            display: flex;
            justify-content: center;
        }
        .container {
            width: 100%;
            max-width: 600px;
            background: var(--card-bg);
            padding: 24px;
            border-radius: 16px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.5);
        }
        .header {
            margin-bottom: 20px;
            border-bottom: 1px solid #334155;
            padding-bottom: 15px;
        }
        .header h1 {
            font-size: 22px;
            margin-bottom: 5px;
        }
        .header p {
            font-size: 13px;
            color: var(--text-muted);
            margin-bottom: 10px;
        }
        .badge {
            display: inline-block;
            background: rgba(16, 185, 129, 0.2);
            color: #34d399;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: bold;
        }
        .api-settings {
            background: rgba(59, 130, 246, 0.1);
            border: 1px solid #3b82f6;
            padding: 15px;
            border-radius: 10px;
            margin-bottom: 20px;
        }
        .api-settings label {
            color: #93c5fd;
            font-weight: bold;
        }
        .api-settings small {
            display: block;
            color: var(--text-muted);
            font-size: 11px;
            margin-top: 6px;
            line-height: 1.4;
        }
        .api-settings a {
            color: #60a5fa;
            text-decoration: underline;
        }
        .form-group {
            margin-bottom: 16px;
        }
        label {
            display: block;
            font-size: 14px;
            margin-bottom: 6px;
            color: #cbd5e1;
        }
        input, select, textarea {
            width: 100%;
            padding: 12px;
            background: var(--input-bg);
            border: 1px solid #334155;
            border-radius: 8px;
            color: white;
            font-size: 14px;
            outline: none;
        }
        input:focus, select:focus, textarea:focus {
            border-color: var(--primary);
        }
        textarea {
            resize: vertical;
            min-height: 90px;
        }
        .btn-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            margin-top: 15px;
        }
        button {
            padding: 12px;
            border: none;
            border-radius: 8px;
            color: white;
            font-weight: bold;
            font-size: 14px;
            cursor: pointer;
            transition: opacity 0.2s;
        }
        button:hover { opacity: 0.9; }
        button:disabled { opacity: 0.5; cursor: not-allowed; }
        .btn-primary { background: var(--primary); }
        .btn-success { background: var(--success); }
        .btn-purple { background: var(--purple); width: 100%; font-size: 14px; }
        .btn-secondary { background: #334155; }
        .btn-danger { background: var(--danger); }

        .scenes-list {
            margin-top: 25px;
        }
        .scene-card {
            background: var(--input-bg);
            border: 1px solid #334155;
            padding: 15px;
            border-radius: 10px;
            margin-bottom: 15px;
        }
        .scene-header {
            display: flex;
            justify-content: space-between;
            font-size: 13px;
            color: #60a5fa;
            margin-bottom: 8px;
            font-weight: bold;
        }
        .scene-prompt {
            font-size: 13px;
            color: #e2e8f0;
            line-height: 1.5;
            margin-bottom: 12px;
            background: #1e293b;
            padding: 10px;
            border-radius: 6px;
        }
        .media-output {
            margin-top: 12px;
            text-align: center;
        }
        .media-output video {
            width: 100%;
            border-radius: 8px;
            border: 1px solid #475569;
            background: #000;
        }
        .download-btn {
            display: inline-block;
            margin-top: 10px;
            padding: 10px 18px;
            background: var(--success);
            color: white;
            text-decoration: none;
            border-radius: 6px;
            font-size: 13px;
            font-weight: bold;
            width: 100%;
        }
        .loader {
            display: inline-block;
            width: 26px;
            height: 26px;
            border: 3px solid rgba(255,255,255,.3);
            border-radius: 50%;
            border-top-color: #fff;
            animation: spin 1s ease-in-out infinite;
            margin: 10px auto;
        }
        @keyframes spin {
            to { transform: rotate(360deg); }
        }
    </style>
</head>
<body>

<div class="container">
    <div class="header">
        <h1>KB-STUDIO AI</h1>
        <p>নিজস্ব AI ভিডিও সিন, ক্যামেরা ও MP4 জেনারেটর (Auto-Save enabled)</p>
        <span class="badge">GitHub Ready • Full Video Setup</span>
    </div>

    <div class="api-settings">
        <div class="form-group" style="margin-bottom: 10px;">
            <label>🔑 Fal.ai API Key</label>
            <input type="password" id="falApiKey" placeholder="আপনার Fal.ai API Key এখানে পেস্ট করুন..." oninput="saveApiKey()">
        </div>
        <div class="form-group" style="margin-bottom: 0;">
            <label>🤖 ভিডিও মডেল বেছে নিন</label>
            <select id="videoModel">
                <option value="fal-ai/minimax-video">MiniMax Hailuo (হাই-কোয়ালিটি সিনেমাটিক)</option>
                <option value="fal-ai/luma-dream-machine">Luma Dream Machine (রিয়্যালিস্টিক ও স্মুথ)</option>
                <option value="fal-ai/kling-video/v1/standard/text-to-video">Kling AI v1 (প্রো-লেভেল ভিডিও)</option>
                <option value="fal-ai/fast-svd">Fast Video (দ্রুত ও কম খরচে টেস্টের জন্য)</option>
            </select>
        </div>
        <small>আপনার API Key শুধুমাত্র আপনার ব্রাউজারেই সেভ থাকবে। Key পেতে <a href="https://fal.ai" target="_blank">Fal.ai Dashboard</a>-এ যান।</small>
    </div>

    <div class="form-group">
        <label>প্রজেক্টের নাম</label>
        <input type="text" id="projectName" value="EPISODE - 1">
    </div>

    <div class="form-group">
        <label>ক্যারেক্টার ও ভিজ্যুয়াল লক</label>
        <input type="text" id="visualStyle" value="Cinematic Realism, 8k resolution, photorealistic, dramatic lighting">
    </div>

    <div class="form-group">
        <label>অ্যাসপেক্ট রেশিও</label>
        <select id="aspectRatio">
            <option value="9:16">9:16 Vertical (Shorts / Reels)</option>
            <option value="16:9">16:9 Landscape (YouTube)</option>
            <option value="1:1">1:1 Square (Instagram)</option>
        </select>
    </div>

    <div class="form-group">
        <label>ক্যামেরা মুভমেন্ট ও শট</label>
        <select id="cameraMovement">
            <option value="Slow Push-In, Medium Close-Up">Slow Push-In (Medium Close-Up)</option>
            <option value="Drone Aerial Wide Shot">Drone Aerial (Wide Shot)</option>
            <option value="Fast Tracking Shot">Fast Tracking Shot</option>
            <option value="Static Tripod Shot">Static Tripod Shot</option>
            <option value="Low Angle Dramatic Shot">Low Angle Dramatic Shot</option>
        </select>
    </div>

    <div class="form-group">
        <label>এই সিনের দৃশ্য, অ্যাকশন বা হুক বর্ণনা (ইংরেজিতে লিখুন)</label>
        <textarea id="sceneDesc" placeholder="যেমন: A futuristic cyberpunk city at night with neon lights, rain falling..."></textarea>
    </div>

    <div class="btn-grid">
        <button class="btn-primary" onclick="addScene()">+ সিন যোগ করুন</button>
        <button class="btn-success" onclick="copyAllPrompts()">সব প্রম্পট কপি</button>
        <button class="btn-secondary" onclick="downloadJSON()">JSON ডাউনলোড</button>
        <button class="btn-danger" onclick="clearAll()">সব মুছুন</button>
    </div>

    <div class="scenes-list" id="scenesContainer"></div>
</div>

<script>
    let scenes = JSON.parse(localStorage.getItem('kb_studio_scenes')) || [];

    window.onload = function() {
        const savedKey = localStorage.getItem('kb_fal_api_key');
        if (savedKey) {
            document.getElementById('falApiKey').value = savedKey;
        }
        renderScenes();
    };

    function saveApiKey() {
        const key = document.getElementById('falApiKey').value.trim();
        localStorage.setItem('kb_fal_api_key', key);
    }

    function saveToLocal() {
        localStorage.setItem('kb_studio_scenes', JSON.stringify(scenes));
    }

    function addScene() {
        const project = document.getElementById('projectName').value.trim();
        const style = document.getElementById('visualStyle').value.trim();
        const ratio = document.getElementById('aspectRatio').value;
        const camera = document.getElementById('cameraMovement').value;
        const desc = document.getElementById('sceneDesc').value.trim();

        if (!desc) {
            alert("দয়া করে সিনের বর্ণনা লিখুন!");
