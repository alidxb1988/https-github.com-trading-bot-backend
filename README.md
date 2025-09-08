# https-github.com-trading-bot-backend
Ai Trading Bot Backend
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Complete AI Trading Bot</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
        
        * {
            box-sizing: border-box;
            font-family: 'Inter', sans-serif;
        }
        
        body {
            background-color: #f9fafb;
            color: #111827;
        }
        
        .gradient-bg {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }
        
        .card {
            background: white;
            border-radius: 12px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05), 0 1px 3px rgba(0, 0, 0, 0.1);
            padding: 1.5rem;
            margin-bottom: 1.5rem;
        }
        
        .console-output {
            font-family: 'Monaco', 'Menlo', 'Ubuntu Mono', monospace;
            font-size: 13px;
            line-height: 1.4;
            background-color: #1f2937;
            color: #e5e7eb;
            padding: 1rem;
            border-radius: 6px;
            overflow-x: auto;
        }
        
        .nav-tab {
            padding: 0.75rem 1rem;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.2s;
        }
        
        .nav-tab.active {
            background-color: #e0e7ff;
            color: #4f46e5;
        }
        
        .form-input {
            width: 100%;
            padding: 0.75rem;
            border: 1px solid #d1d5db;
            border-radius: 6px;
            transition: border-color 0.2s;
        }
        
        .form-input:focus {
            outline: none;
            border-color: #4f46e5;
            box-shadow: 0 0 0 3px rgba(79, 70, 229, 0.2);
        }
        
        .btn {
            padding: 0.75rem 1.5rem;
            border-radius: 6px;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.2s;
        }
        
        .btn-primary {
            background-color: #4f46e5;
            color: white;
        }
        
        .btn-primary:hover {
            background-color: #4338ca;
        }
        
        .btn-success {
            background-color: #10b981;
            color: white;
        }
        
        .btn-success:hover {
            background-color: #059669;
        }
        
        .btn-danger {
            background-color: #ef4444;
            color: white;
        }
        
        .btn-danger:hover {
            background-color: #dc2626;
        }
        
        .config-section {
            display: none;
        }
        
        .config-section.active {
            display: block;
        }
        
        .progress-bar {
            height: 8px;
            border-radius: 4px;
            overflow: hidden;
            background-color: #e5e7eb;
        }
        
        .progress-fill {
            height: 100%;
            border-radius: 4px;
            transition: width 0.5s ease;
        }
        
        .deployment-status {
            display: flex;
            align-items: center;
            margin-bottom: 0.5rem;
        }
        
        .status-indicator {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            margin-right: 0.5rem;
        }
        
        .status-pending {
            background-color: #f59e0b;
        }
        
        .status-success {
            background-color: #10b981;
        }
        
        .status-error {
            background-color: #ef4444;
        }
        
        .pulse {
            animation: pulse 2s infinite;
        }
        
        @keyframes pulse {
            0% { opacity: 1; }
            50% { opacity: 0.6; }
            100% { opacity: 1; }
        }
        
        .api-key-wrapper {
            position: relative;
        }
        
        .api-key-toggle {
            position: absolute;
            right: 10px;
            top: 50%;
            transform: translateY(-50%);
            cursor: pointer;
            color: #6b7280;
        }
        
        .notification {
            position: fixed;
            top: 1rem;
            right: 1rem;
            padding: 1rem;
            border-radius: 6px;
            color: white;
            z-index: 1000;
            transform: translateX(100%);
            transition: transform 0.3s ease;
        }
        
        .notification.show {
            transform: translateX(0);
        }
        
        .notification.success {
            background-color: #10b981;
        }
        
        .notification.error {
            background-color: #ef4444;
        }
        
        .notification.info {
            background-color: #3b82f6;
        }
        
        .strategy-card {
            border: 1px solid #e5e7eb;
            border-radius: 8px;
            padding: 1.5rem;
            margin-bottom: 1rem;
            transition: all 0.2s;
        }
        
        .strategy-card.active {
            border-color: #4f46e5;
            background-color: #f5f7ff;
        }
        
        .strategy-card:hover {
            border-color: #4f46e5;
        }
        
        .strategy-config {
            display: none;
            margin-top: 1rem;
            padding-top: 1rem;
            border-top: 1px solid #e5e7eb;
        }
        
        .strategy-config.active {
            display: block;
        }
        
        .toggle-switch {
            position: relative;
            display: inline-block;
            width: 50px;
            height: 24px;
        }
        
        .toggle-switch input {
            opacity: 0;
            width: 0;
            height: 0;
        }
        
        .toggle-slider {
            position: absolute;
            cursor: pointer;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background-color: #ccc;
            transition: .4s;
            border-radius: 24px;
        }
        
        .toggle-slider:before {
            position: absolute;
            content: "";
            height: 16px;
            width: 16px;
            left: 4px;
            bottom: 4px;
            background-color: white;
            transition: .4s;
            border-radius: 50%;
        }
        
        input:checked + .toggle-slider {
            background-color: #10b981;
        }
        
        input:checked + .toggle-slider:before {
            transform: translateX(26px);
        }
        
        .deployment-option {
            border: 1px solid #e5e7eb;
            border-radius: 8px;
            padding: 1.5rem;
            cursor: pointer;
            transition: all 0.2s;
        }
        
        .deployment-option:hover {
            border-color: #4f46e5;
        }
        
        .deployment-option.selected {
            border-color: #4f46e5;
            background-color: #e0e7ff;
        }
        
        .deployment-config {
            display: none;
            margin-top: 1rem;
        }
        
        .deployment-config.active {
            display: block;
        }
    </style>
</head>
<body class="min-h-screen">
    <!-- Header -->
    <header class="gradient-bg text-white shadow-lg sticky top-0 z-50">
        <div class="container mx-auto px-4 py-4">
            <div class="flex items-center justify-between">
                <div class="flex items-center space-x-3">
                    <div class="w-10 h-10 bg-white bg-opacity-20 rounded-lg flex items-center justify-center">
                        <span class="text-white font-bold text-lg">AI</span>
                    </div>
                    <div>
                        <h1 class="text-xl md:text-2xl font-bold">Complete AI Trading Bot</h1>
                        <p class="text-purple-100 text-xs md:text-sm">6 Strategies • DigitalOcean Backend</p>
                    </div>
                </div>
                <div class="flex items-center space-x-4">
                    <div class="text-right">
                        <p class="text-xs text-purple-100">Status</p>
                        <p class="text-lg font-bold" id="statusText">Ready</p>
                    </div>
                    <div class="w-3 h-3 rounded-full bg-green-400" id="statusIndicator"></div>
                </div>
            </div>
        </div>
    </header>

    <!-- Navigation -->
    <div class="container mx-auto px-4 py-4 bg-white shadow-sm">
        <div class="flex overflow-x-auto space-x-2">
            <div class="nav-tab active" data-target="dashboard">Dashboard</div>
            <div class="nav-tab" data-target="trading">Trading</div>
            <div class="nav-tab" data-target="deployment">Deployment</div>
            <div class="nav-tab" data-target="exchange">Exchange</div>
            <div class="nav-tab" data-target="strategies">Strategies</div>
            <div class="nav-tab" data-target="deploy">Deploy</div>
        </div>
    </div>

    <div class="container mx-auto px-4 py-8 max-w-7xl">
        <!-- Dashboard Section -->
        <div id="dashboard" class="config-section active">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
                <div class="bg-gradient-to-r from-blue-500 to-blue-600 rounded-xl p-5 text-white">
                    <div class="flex items-center justify-between">
                        <div>
                            <p class="text-sm opacity-90">Portfolio Value</p>
                            <p class="text-2xl font-bold" id="portfolioValue">$12,847.32</p>
                            <p class="text-sm mt-1"><i class="fas fa-arrow-up mr-1"></i> <span id="dailyChange">+2.3%</span> today</p>
                        </div>
                        <div class="text-3xl">
                            <i class="fas fa-chart-line"></i>
                        </div>
                    </div>
                </div>
                
                <div class="bg-gradient-to-r from-green-500 to-green-600 rounded-xl p-5 text-white">
                    <div class="flex items-center justify-between">
                        <div>
                            <p class="text-sm opacity-90">Active Trades</p>
                            <p class="text-2xl font-bold" id="activeTrades">5</p>
                            <p class="text-sm mt-1"><span id="tradeSummary">3 buys, 2 sells</span></p>
                        </div>
                        <div class="text-3xl">
                            <i class="fas fa-exchange-alt"></i>
                        </div>
                    </div>
                </div>
                
                <div class="bg-gradient-to-r from-purple-500 to-purple-600 rounded-xl p-5 text-white">
                    <div class="flex items-center justify-between">
                        <div>
                            <p class="text-sm opacity-90">AI Accuracy</p>
                            <p class="text-2xl font-bold" id="aiAccuracy">94.7%</p>
                            <p class="text-sm mt-1"><span id="predictionStats">198/209 predictions</span></p>
                        </div>
                        <div class="text-3xl">
                            <i class="fas fa-robot"></i>
                        </div>
                    </div>
                </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
                <div class="card">
                    <h2 class="text-xl font-semibold mb-4">Trading Activity</h2>
                    <div class="space-y-3" id="tradingActivity">
                        <div class="flex justify-between items-center p-3 bg-green-50 rounded-lg">
                            <div>
                                <p class="font-medium">BTCUSDT Buy</p>
                                <p class="text-sm text-gray-600">0.0056 BTC @ $44,321.50</p>
                            </div>
                            <div class="text-right">
                                <p class="font-semibold text-green-500">+2.8%</p>
                                <p class="text-sm text-gray-600">5 min ago</p>
                            </div>
                        </div>
                        
                        <div class="flex justify-between items-center p-3 bg-red-50 rounded-lg">
                            <div>
                                <p class="font-medium">ADAUSDT Sell</p>
                                <p class="text-sm text-gray-600">420 ADA @ $1.24</p>
                            </div>
                            <div class="text-right">
                                <p class="font-semibold text-red-500">-1.2%</p>
                                <p class="text-sm text-gray-600">18 min ago</p>
                            </div>
                        </div>
                        
                        <div class="flex justify-between items-center p-3 bg-green-50 rounded-lg">
                            <div>
                                <p class="font-medium">SOLUSDT Buy</p>
                                <p class="text-sm text-gray-600">5.08 SOL @ $98.45</p>
                            </div>
                            <div class="text-right">
                                <p class="font-semibold text-green-500">+3.5%</p>
                                <p class="text-sm text-gray-600">42 min ago</p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="card">
                    <h2 class="text-xl font-semibold mb-4">Performance Chart</h2>
                    <div class="w-full h-64">
                        <canvas id="performanceChart"></canvas>
                    </div>
                </div>
            </div>

            <div class="card mt-8">
                <h2 class="text-xl font-semibold mb-4">System Status</h2>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                    <div class="space-y-4">
                        <div>
                            <div class="flex justify-between mb-1">
                                <span class="text-sm font-medium text-gray-700">CPU Usage</span>
                                <span class="text-sm font-medium text-gray-700" id="cpuUsage">24%</span>
                            </div>
                            <div class="progress-bar">
                                <div class="progress-fill bg-blue-500" style="width: 24%" id="cpuBar"></div>
                            </div>
                        </div>
                        
                        <div>
                            <div class="flex justify-between mb-1">
                                <span class="text-sm font-medium text-gray-700">Memory Usage</span>
                                <span class="text-sm font-medium text-gray-700" id="memoryUsage">1.2GB / 2GB</span>
                            </div>
                            <div class="progress-bar">
                                <div class="progress-fill bg-green-500" style="width: 60%" id="memoryBar"></div>
                            </div>
                        </div>
                        
                        <div>
                            <div class="flex justify-between mb-1">
                                <span class="text-sm font-medium text-gray-700">Network I/O</span>
                                <span class="text-sm font-medium text-gray-700" id="networkIO">45KB/s</span>
                            </div>
                            <div class="progress-bar">
                                <div class="progress-fill bg-purple-500" style="width: 15%" id="networkBar"></div>
                            </div>
                        </div>
                    </div>
                    
                    <div class="grid grid-cols-2 gap-4">
                        <div class="bg-gray-50 p-3 rounded-lg">
                            <p class="text-sm text-gray-600">Uptime</p>
                            <p class="font-semibold" id="uptime">2d 14h 36m</p>
                        </div>
                        <div class="bg-gray-50 p-3 rounded-lg">
                            <p class="text-sm text-gray-600">Trades Today</p>
                            <p class="font-semibold" id="tradesToday">12</p>
                        </div>
                        <div class="bg-gray-50 p-3 rounded-lg">
                            <p class="text-sm text-gray-600">Win Rate</p>
                            <p class="font-semibold text-green-500" id="winRate">67.8%</p>
                        </div>
                        <div class="bg-gray-50 p-3 rounded-lg">
                            <p class="text-sm text-gray-600">Avg Profit</p>
                            <p class="font-semibold text-green-500" id="avgProfit">+2.3%</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Trading Configuration Section -->
        <div id="trading" class="config-section">
            <div class="card">
                <h2 class="text-2xl font-semibold mb-4">Trading Configuration</h2>
                
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-6">
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">Primary Strategy</label>
                        <select id="primaryStrategy" class="form-input">
                            <option value="hft">High-Frequency Trading</option>
                            <option value="ai-ml" selected>AI-Enhanced Multi-Strategy</option>
                            <option value="zero-loss">Zero-Loss Long-Term</option>
                            <option value="dca">Dollar-Cost Averaging</option>
                            <option value="momentum">Momentum Trading</option>
                            <option value="mean-reversion">Mean Reversion</option>
                        </select>
                    </div>
                    
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">Risk Level</label>
                        <select id="riskLevel" class="form-input">
                            <option value="low">Low</option>
                            <option value="medium" selected>Medium</option>
                            <option value="high">High</option>
                            <option value="aggressive">Aggressive</option>
                        </select>
                    </div>
                </div>

                <div class="mb-6">
                    <label class="block text-sm font-medium text-gray-700 mb-2">Trading Pairs</label>
                    <input type="text" id="tradingPairs" class="form-input" value="BTCUSDT, ETHUSDT, SOLUSDT, ADAUSDT, XRPUSDT, BNBUSDT, DOTUSDT">
                    <p class="text-xs text-gray-500 mt-1">Comma-separated list of trading pairs</p>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-6">
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">Trade Amount ($)</label>
                        <input type="number" id="tradeAmount" class="form-input" value="100">
                    </div>
                    
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">Max Open Trades</label>
                        <input type="number" id="maxOpenTrades" class="form-input" value="5" min="1" max="20">
                    </div>
                    
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">AI Confidence Threshold</label>
                        <input type="number" id="confidenceThreshold" class="form-input" value="75" min="50" max="100">
                    </div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-6">
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">Stop Loss (%)</label>
                        <input type="number" id="stopLoss" class="form-input" value="5" min="1" max="50" step="0.5">
                    </div>
                    
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">Take Profit (%)</label>
                        <input type="number" id="takeProfit" class="form-input" value="10" min="1" max="100" step="0.5">
                    </div>
                </div>

                <div class="flex space-x-3">
                    <button class="btn btn-success" id="saveTradingConfig">
                        <i class="fas fa-save mr-1"></i> Save Configuration
                    </button>
                    
                    <button class="btn btn-primary" id="startTrading">
                        <i class="fas fa-play mr-1"></i> Start Trading
                    </button>
                    
                    <button class="btn btn-danger" id="stopTrading" disabled>
                        <i class="fas fa-stop mr-1"></i> Stop Trading
                    </button>
                </div>
            </div>
        </div>

        <!-- Deployment Options Section -->
        <div id="deployment" class="config-section">
            <div class="card">
                <h2 class="text-2xl font-semibold mb-4">Deployment Options</h2>
                
                <div class="mb-6">
                    <p class="text-gray-600 mb-4">Choose where you want to deploy and run your trading bot:</p>
                    
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                        <div class="deployment-option" data-target="local-config">
                            <div class="flex items-center">
                                <div class="w-10 h-10 bg-blue-100 rounded-full flex items-center justify-center mr-3">
                                    <i class="fas fa-desktop text-blue-600"></i>
                                </div>
                                <div>
                                    <h3 class="font-semibold">Local Deployment</h3>
                                    <p class="text-sm text-gray-500">Run the bot on your local machine</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="deployment-option selected" data-target="do-app-config">
                            <div class="flex items-center">
                                <div class="w-10 h-10 bg-purple-100 rounded-full flex items-center justify-center mr-3">
                                    <i class="fas fa-cloud text-purple-600"></i>
                                </div>
                                <div>
                                    <h3 class="font-semibold">DigitalOcean App Platform</h3>
                                    <p class="text-sm text-gray-500">Deploy with managed backend</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- DigitalOcean App Configuration -->
                <div id="do-app-config" class="deployment-config active">
                    <h3 class="text-lg font-semibold mb-4">DigitalOcean App Platform Deployment</h3>
                    
                    <div class="bg-blue-50 p-4 rounded-lg mb-6 border-l-4 border-blue-500">
                        <h3 class="font-semibold text-blue-800 mb-2">Pre-Built Backend Solution</h3>
                        <p class="text-blue-700 mb-2">We provide a complete backend API that you can deploy directly to DigitalOcean App Platform with minimal configuration.</p>
                        <p class="text-blue-700">The backend includes trading logic, database, exchange integration, and deployment scripts.</p>
                    </div>
                    
                    <div class="mb-6">
                        <label class="block text-sm font-medium text-gray-700 mb-2">Backend GitHub Repository</label>
                        <div class="flex items-center">
                            <input type="text" class="form-input mr-2" value="https://github.com/trading-bot/backend" disabled>
                            <button class="btn btn-primary">
                                <i class="fab fa-github mr-1"></i> Fork
                            </button>
                        </div>
                        <p class="text-xs text-gray-500 mt-1">Fork this repository to your GitHub account</p>
                    </div>
                    
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-6">
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">App Name</label>
                            <input type="text" id="appName" class="form-input" value="trading-bot-backend">
                        </div>
                        
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Region</label>
                            <select id="appRegion" class="form-input">
                                <option value="nyc">New York</option>
                                <option value="sfo">San Francisco</option>
                                <option value="ams">Amsterdam</option>
                                <option value="sgp">Singapore</option>
                                <option value="fra">Frankfurt</option>
                            </select>
                        </div>
                    </div>

                    <div class="mb-6">
                        <label class="block text-sm font-medium text-gray-700 mb-2">Plan</label>
                        <select id="appPlan" class="form-input">
                            <option value="basic">Basic ($5/month)</option>
                            <option value="professional" selected>Professional ($12/month)</option>
                            <option value="performance">Performance ($25/month)</option>
                        </select>
                    </div>

                    <div class="flex space-x-3">
                        <button class="btn btn-primary" id="saveDoAppConfig">
                            <i class="fas fa-save mr-1"></i> Save Configuration
                        </button>
                        
                        <button class="btn btn-success" id="testDoConnection">
                            <i class="fas fa-plug mr-1"></i> Test Connection
                        </button>
                    </div>
                </div>
            </div>
        </div>

        <!-- Exchange Section -->
        <div id="exchange" class="config-section">
            <div class="card">
                <h2 class="text-2xl font-semibold mb-4">Exchange Configuration</h2>
                
                <div class="mb-6">
                    <label class="block text-sm font-medium text-gray-700 mb-2">Exchange</label>
                    <select id="exchangeSelect" class="form-input">
                        <option value="bybit" selected>Bybit</option>
                        <option value="binance">Binance</option>
                        <option value="kucoin">KuCoin</option>
                        <option value="coinbase">Coinbase</option>
                        <option value="kraken">Kraken</option>
                        <option value="okx">OKX</option>
                    </select>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-6">
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">API Key</label>
                        <div class="api-key-wrapper">
                            <input type="password" id="exchangeApiKey" class="form-input pr-10" placeholder="Your exchange API key">
                            <span class="api-key-toggle" id="toggleExchangeKey">
                                <i class="fas fa-eye"></i>
                            </span>
                        </div>
                    </div>
                    
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">API Secret</label>
                        <div class="api-key-wrapper">
                            <input type="password" id="exchangeApiSecret" class="form-input pr-10" placeholder="Your exchange API secret">
                            <span class="api-key-toggle" id="toggleExchangeSecret">
                                <i class="fas fa-eye"></i>
                            </span>
                        </div>
                    </div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-6">
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">Trading Mode</label>
                        <select id="tradingMode" class="form-input">
                            <option value="spot">Spot Trading</option>
                            <option value="futures" selected>Futures Trading</option>
                            <option value="margin">Margin Trading</option>
                        </select>
                    </div>
                    
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">Leverage</label>
                        <input type="number" id="exchangeLeverage" class="form-input" value="10" min="1" max="100">
                    </div>
                </div>

                <div class="mb-6">
                    <label class="flex items-center">
                        <input type="checkbox" id="sandboxMode" class="rounded border-gray-300 text-blue-600 focus:ring-blue-500" checked>
                        <span class="ml-2">Use Sandbox/Testnet (Recommended for testing)</span>
                    </label>
                </div>

                <div class="flex space-x-3">
                    <button class="btn btn-primary" id="testExchangeConnection">
                        <i class="fas fa-plug mr-1"></i> Test Connection
                    </button>
                    <button class="btn btn-success" id="saveExchangeConfig">
                        <i class="fas fa-save mr-1"></i> Save Configuration
                    </button>
                </div>
            </div>
        </div>

        <!-- Strategies Section -->
        <div id="strategies" class="config-section">
            <div class="card">
                <h2 class="text-2xl font-semibold mb-4">Trading Strategies</h2>
                <p class="text-gray-600 mb-6">Select and configure multiple strategies to run simultaneously. Each strategy will receive a portion of your allocated capital.</p>
                
                <!-- High-Frequency Trading Strategy -->
                <div class="strategy-card" id="hft-strategy">
                    <div class="flex justify-between items-center">
                        <div class="flex items-center">
                            <label class="toggle-switch mr-3">
                                <input type="checkbox" id="toggleHFT">
                                <span class="toggle-slider"></span>
                            </label>
                            <div>
                                <h3 class="text-lg font-semibold">High-Frequency Trading</h3>
                                <p class="text-sm text-gray-600">3-minute candle analysis with micro-order batching</p>
                            </div>
                        </div>
                        <div class="text-right">
                            <span class="bg-blue-100 text-blue-800 text-xs font-medium px-2.5 py-0.5 rounded">30% Profit Transfer</span>
                        </div>
                    </div>
                    
                    <div class="strategy-config" id="hft-config">
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Capital Allocation (%)</label>
                                <input type="number" class="form-input" value="40" min="0" max="100">
                            </div>
                            
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Profit Transfer Threshold ($)</label>
                                <input type="number" class="form-input" value="1500" min="100">
                            </div>
                        </div>
                        
                        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Max Leverage</label>
                                <input type="number" class="form-input" value="5" min="1" max="20">
                            </div>
                            
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Risk Per Trade (%)</label>
                                <input type="number" class="form-input" value="3" min="0.5" max="10" step="0.5">
                            </div>
                            
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Micro Orders</label>
                                <input type="number" class="form-input" value="3" min="1" max="5">
                            </div>
                        </div>
                        
                        <div class="mb-4">
                            <label class="block text-sm font-medium text-gray-700 mb-2">Trading Pairs</label>
                            <input type="text" class="form-input" value="BTCUSDT, ETHUSDT, BNBUSDT, SOLUSDT">
                        </div>
                    </div>
                </div>
                
                <!-- AI-Enhanced Multi-Strategy -->
                <div class="strategy-card" id="ai-strategy">
                    <div class="flex justify-between items-center">
                        <div class="flex items-center">
                            <label class="toggle-switch mr-3">
                                <input type="checkbox" id="toggleAI" checked>
                                <span class="toggle-slider"></span>
                            </label>
                            <div>
                                <h3 class="text-lg font-semibold">AI-Enhanced Multi-Strategy</h3>
                                <p class="text-sm text-gray-600">Combines EMA/RSI/Grid with ML confidence scoring</p>
                            </div>
                        </div>
                        <div class="text-right">
                            <span class="bg-green-100 text-green-800 text-xs font-medium px-2.5 py-0.5 rounded">Auto-Reinvestment</span>
                        </div>
                    </div>
                    
                    <div class="strategy-config active" id="ai-config">
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Capital Allocation (%)</label>
                                <input type="number" class="form-input" value="35" min="0" max="100">
                            </div>
                            
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Reinvestment Rate (%)</label>
                                <input type="number" class="form-input" value="70" min="0" max="100">
                            </div>
                        </div>
                        
                        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Base Leverage</label>
                                <input type="number" class="form-input" value="3" min="1" max="10">
                            </div>
                            
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Confidence Threshold</label>
                                <input type="number" class="form-input" value="75" min="50" max="100">
                            </div>
                            
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Volatility Adjustment</label>
                                <select class="form-input">
                                    <option value="low">Low</option>
                                    <option value="medium" selected>Medium</option>
                                    <option value="high">High</option>
                                </select>
                            </div>
                        </div>
                        
                        <div class="mb-4">
                            <label class="block text-sm font-medium text-gray-700 mb-2">Trading Pairs</label>
                            <input type="text" class="form-input" value="BTCUSDT, ETHUSDT, ADAUSDT, XRPUSDT, DOTUSDT">
                        </div>
                    </div>
                </div>
                
                <!-- Zero-Loss Long-Term Strategy -->
                <div class="strategy-card" id="zero-loss-strategy">
                    <div class="flex justify-between items-center">
                        <div class="flex items-center">
                            <label class="toggle-switch mr-3">
                                <input type="checkbox" id="toggleZeroLoss">
                                <span class="toggle-slider"></span>
                            </label>
                            <div>
                                <h3 class="text-lg font-semibold">Zero-Loss Long-Term</h3>
                                <p class="text-sm text-gray-600">Buys confirmed dips, holds until profit, reinvests in XAUT</p>
                            </div>
                        </div>
                        <div class="text-right">
                            <span class="bg-purple-100 text-purple-800 text-xs font-medium px-2.5 py-0.5 rounded">XAUT Accumulation</span>
                        </div>
                    </div>
                    
                    <div class="strategy-config" id="zero-loss-config">
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Capital Allocation (%)</label>
                                <input type="number" class="form-input" value="25" min="0" max="100">
                            </div>
                            
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">XAUT Wallet Address</label>
                                <input type="text" class="form-input" placeholder="Your XAUT wallet address">
                            </div>
                        </div>
                        
                        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Dip Threshold (%)</label>
                                <input type="number" class="form-input" value="12" min="5" max="30" step="0.5">
                            </div>
                            
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Profit Target (%)</label>
                                <input type="number" class="form-input" value="15" min="5" max="50" step="0.5">
                            </div>
                            
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">XAUT Dip (%)</label>
                                <input type="number" class="form-input" value="8" min="3" max="20" step="0.5">
                            </div>
                        </div>
                        
                        <div class="mb-4">
                            <label class="block text-sm font-medium text-gray-700 mb-2">Trading Pairs</label>
                            <input type="text" class="form-input" value="BTCUSDT, ETHUSDT, SOLUSDT, BNBUSDT">
                        </div>
                    </div>
                </div>

                <!-- DCA Strategy -->
                <div class="strategy-card" id="dca-strategy">
                    <div class="flex justify-between items-center">
                        <div class="flex items-center">
                            <label class="toggle-switch mr-3">
                                <input type="checkbox" id="toggleDCA">
                                <span class="toggle-slider"></span>
                            </label>
                            <div>
                                <h3 class="text-lg font-semibold">Dollar-Cost Averaging (DCA)</h3>
                                <p class="text-sm text-gray-600">Regular investments regardless of market conditions</p>
                            </div>
                        </div>
                        <div class="text-right">
                            <span class="bg-yellow-100 text-yellow-800 text-xs font-medium px-2.5 py-0.5 rounded">Low Risk</span>
                        </div>
                    </div>
                    
                    <div class="strategy-config" id="dca-config">
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Capital Allocation (%)</label>
                                <input type="number" class="form-input" value="20" min="0" max="100">
                            </div>
                            
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Investment Interval</label>
                                <select class="form-input">
                                    <option value="1h">1 Hour</option>
                                    <option value="4h">4 Hours</option>
                                    <option value="12h">12 Hours</option>
                                    <option value="24h" selected>24 Hours</option>
                                    <option value="48h">48 Hours</option>
                                </select>
                            </div>
                        </div>
                        
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Investment Amount ($)</label>
                                <input type="number" class="form-input" value="100">
                            </div>
                            
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Rebalance Threshold (%)</label>
                                <input type="number" class="form-input" value="10" min="5" max="30">
                            </div>
                        </div>
                        
                        <div class="mb-4">
                            <label class="block text-sm font-medium text-gray-700 mb-2">Trading Pairs</label>
                            <input type="text" class="form-input" value="BTCUSDT, ETHUSDT, SOLUSDT, ADAUSDT">
                        </div>
                    </div>
                </div>

                <!-- Momentum Strategy -->
                <div class="strategy-card" id="momentum-strategy">
                    <div class="flex justify-between items-center">
                        <div class="flex items-center">
                            <label class="toggle-switch mr-3">
                                <input type="checkbox" id="toggleMomentum">
                                <span class="toggle-slider"></span>
                            </label>
                            <div>
                                <h3 class="text-lg font-semibold">Momentum Trading</h3>
                                <p class="text-sm text-gray-600">Buy assets that are increasing in value and sell when they peak</p>
                            </div>
                        </div>
                        <div class="text-right">
                            <span class="bg-red-100 text-red-800 text-xs font-medium px-2.5 py-0.5 rounded">High Risk</span>
                        </div>
                    </div>
                    
                    <div class="strategy-config" id="momentum-config">
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Capital Allocation (%)</label>
                                <input type="number" class="form-input" value="15" min="0" max="100">
                            </div>
                            
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Momentum Period</label>
                                <select class="form-input">
                                    <option value="1h">1 Hour</option>
                                    <option value="4h">4 Hours</option>
                                    <option value="24h" selected>24 Hours</option>
                                    <option value="72h">72 Hours</option>
                                </select>
                            </div>
                        </div>
                        
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Minimum Momentum (%)</label>
                                <input type="number" class="form-input" value="5" step="0.1">
                            </div>
                            
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">RSI Period</label>
                                <input type="number" class="form-input" value="14">
                            </div>
                        </div>
                        
                        <div class="mb-4">
                            <label class="block text-sm font-medium text-gray-700 mb-2">Trading Pairs</label>
                            <input type="text" class="form-input" value="BTCUSDT, ETHUSDT, XRPUSDT, ADAUSDT, SOLUSDT">
                        </div>
                    </div>
                </div>

                <!-- Mean Reversion Strategy -->
                <div class="strategy-card" id="mean-reversion-strategy">
                    <div class="flex justify-between items-center">
                        <div class="flex items-center">
                            <label class="toggle-switch mr-3">
                                <input type="checkbox" id="toggleMeanReversion">
                                <span class="toggle-slider"></span>
                            </label>
                            <div>
                                <h3 class="text-lg font-semibold">Mean Reversion</h3>
                                <p class="text-sm text-gray-600">Trade based on the theory that prices tend to revert to their mean</p>
                            </div>
                        </div>
                        <div class="text-right">
                            <span class="bg-indigo-100 text-indigo-800 text-xs font-medium px-2.5 py-0.5 rounded">Medium Risk</span>
                        </div>
                    </div>
                    
                    <div class="strategy-config" id="mean-reversion-config">
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Capital Allocation (%)</label>
                                <input type="number" class="form-input" value="10" min="0" max="100">
                            </div>
                            
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Lookback Period</label>
                                <select class="form-input">
                                    <option value="24h">24 Hours</option>
                                    <option value="72h">72 Hours</option>
                                    <option value="168h" selected>7 Days</option>
                                    <option value="720h">30 Days</option>
                                </select>
                            </div>
                        </div>
                        
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Standard Deviation Threshold</label>
                                <input type="number" class="form-input" value="2" step="0.1">
                            </div>
                            
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Bollinger Bands Period</label>
                                <input type="number" class="form-input" value="20">
                            </div>
                        </div>
                        
                        <div class="mb-4">
                            <label class="block text-sm font-medium text-gray-700 mb-2">Trading Pairs</label>
                            <input type="text" class="form-input" value="BTCUSDT, ETHUSDT, BNBUSDT, ADAUSDT">
                        </div>
                    </div>
                </div>
                
                <div class="flex space-x-3 mt-6">
                    <button class="btn btn-success" id="saveStrategies">
                        <i class="fas fa-save mr-1"></i> Save Strategies
                    </button>
                    
                    <button class="btn btn-primary" id="optimizeAllocation">
                        <i class="fas fa-calculator mr-1"></i> Optimize Allocation
                    </button>

                    <button class="btn btn-primary" id="backtestStrategies">
                        <i class="fas fa-chart-line mr-1"></i> Backtest
                    </button>
                </div>
            </div>
        </div>

        <!-- Deploy Section -->
        <div id="deploy" class="config-section">
            <div class="card">
                <h2 class="text-2xl font-semibold mb-4">Deploy Trading Bot</h2>
                
                <div class="mb-6">
                    <h3 class="text-lg font-semibold mb-2">Deployment Target</h3>
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                        <div class="deployment-option" data-target="local-deploy">
                            <div class="flex items-center">
                                <div class="w-10 h-10 bg-blue-100 rounded-full flex items-center justify-center mr-3">
                                    <i class="fas fa-desktop text-blue-600"></i>
                                </div>
                                <div>
                                    <h3 class="font-semibold">Local Machine</h3>
                                    <p class="text-sm text-gray-500">Run on this computer</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="deployment-option selected" data-target="do-app-deploy">
                            <div class="flex items-center">
                                <div class="w-10 h-10 bg-purple-100 rounded-full flex items-center justify-center mr-3">
                                    <i class="fab fa-digital-ocean text-purple-600"></i>
                                </div>
                                <div>
                                    <h3 class="font-semibold">DigitalOcean App</h3>
                                    <p class="text-sm text-gray-500">Deploy to App Platform</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- DigitalOcean App Deployment -->
                <div id="do-app-deploy" class="deployment-config active">
                    <h3 class="text-lg font-semibold mb-4">Deploy to DigitalOcean App Platform</h3>
                    
                    <div class="mb-6">
                        <p class="mb-4">Your bot will run on DigitalOcean's managed App Platform, ensuring 24/7 operation with automatic scaling and updates.</p>
                        
                        <div class="bg-blue-50 border-l-4 border-blue-400 p-4 mb-4">
                            <div class="flex">
                                <div class="flex-shrink-0">
                                    <i class="fas fa-info-circle text-blue-400"></i>
                                </div>
                                <div class="ml-3">
                                    <p class="text-sm text-blue-700">
                                        <strong>Note:</strong> You will need a DigitalOcean account and a GitHub account with the backend repository forked.
                                    </p>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-6">
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">App Name</label>
                            <input type="text" id="deployAppName" class="form-input" value="trading-bot-prod">
                        </div>
                        
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Region</label>
                            <select id="deployRegion" class="form-input">
                                <option value="nyc">New York</option>
                                <option value="sfo" selected>San Francisco</option>
                                <option value="ams">Amsterdam</option>
                                <option value="sgp">Singapore</option>
                            </select>
                        </div>
                    </div>
                    
                    <div class="mb-6">
                        <label class="block text-sm font-medium text-gray-700 mb-2">Plan</label>
                        <select id="deployPlan" class="form-input">
                            <option value="basic">Basic ($5/month)</option>
                            <option value="professional" selected>Professional ($12/month)</option>
                            <option value="performance">Performance ($25/month)</option>
                        </select>
                    </div>

                    <div class="mb-6">
                        <label class="block text-sm font-medium text-gray-700 mb-2">Database</label>
                        <select id="deployDatabase" class="form-input">
                            <option value="none">None (Use built-in SQLite)</option>
                            <option value="do-db" selected>DigitalOcean Managed Database ($15/month)</option>
                            <option value="external">External Database</option>
                        </select>
                    </div>
                    
                    <div class="flex space-x-3">
                        <button class="btn btn-primary" id="deployDoApp">
                            <i class="fab fa-digital-ocean mr-1"></i> Deploy to App Platform
                        </button>
                        
                        <button class="btn btn-success" id="estimateCost">
                            <i class="fas fa-calculator mr-1"></i> Estimate Monthly Cost
                        </button>
                    </div>
                </div>
                
                <div class="mt-8">
                    <h3 class="text-lg font-semibold mb-4">Deployment Log</h3>
                    <div class="console-output" id="deployLog">
                        <div class="text-green-400">$ System ready for deployment</div>
                        <div class="text-gray-400">$ Select deployment target and click deploy</div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Notification Container -->
    <div id="notificationContainer"></div>

    <script>
        // API endpoints for backend communication
        const API_ENDPOINTS = {
            SAVE_CONFIG: '/api/config/save',
            TEST_CONNECTION: '/api/connection/test',
            DEPLOY: '/api/deploy/start',
            START_TRADING: '/api/trading/start',
            STOP_TRADING: '/api/trading/stop',
            GET_STATUS: '/api/status',
            GET_BALANCE: '/api/balance',
            GET_ACTIVE_TRADES: '/api/trades/active',
            BACKTEST: '/api/strategies/backtest'
        };

        // Current configuration state
        let configState = {
            trading: {},
            deployment: {},
            exchange: {},
            strategies: {}
        };

        // Current bot status
        let botStatus = {
            running: false,
            deployed: false,
            balance: 0,
            activeTrades: []
        };

        document.addEventListener('DOMContentLoaded', function() {
            initializeApp();
            setupEventListeners();
            loadSavedConfig();
            updateStatus();
        });

        function initializeApp() {
            // Initialize performance chart
            const ctx = document.getElementById('performanceChart').getContext('2d');
            const performanceChart = new Chart(ctx, {
                type: 'line',
                data: {
                    labels: ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'],
                    datasets: [{
                        label: 'Portfolio Value',
                        data: [10000, 10500, 11000, 11500, 12000, 11800, 12200, 12500, 12800, 13000, 13200, 12847],
                        borderColor: '#4f46e5',
                        backgroundColor: 'rgba(79, 70, 229, 0.1)',
                        borderWidth: 2,
                        fill: true,
                        tension: 0.3
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            display: false
                        }
                    },
                    scales: {
                        y: {
                            beginAtZero: false,
                            grid: {
                                drawBorder: false
                            }
                        },
                        x: {
                            grid: {
                                display: false
                            }
                        }
                    }
                }
            });
        }

        function setupEventListeners() {
            // Navigation tabs
            document.querySelectorAll('.nav-tab').forEach(tab => {
                tab.addEventListener('click', () => {
                    document.querySelectorAll('.nav-tab').forEach(t => t.classList.remove('active'));
                    tab.classList.add('active');
                    
                    document.querySelectorAll('.config-section').forEach(section => {
                        section.classList.remove('active');
                    });
                    
                    const target = tab.getAttribute('data-target');
                    document.getElementById(target).classList.add('active');
                });
            });

            // Deployment option selection
            document.querySelectorAll('.deployment-option').forEach(option => {
                option.addEventListener('click', () => {
                    const target = option.getAttribute('data-target');
                    
                    option.parentElement.querySelectorAll('.deployment-option').forEach(o => {
                        o.classList.remove('selected');
                    });
                    option.classList.add('selected');
                    
                    const container = option.closest('.card');
                    container.querySelectorAll('.deployment-config').forEach(config => {
                        config.classList.remove('active');
                    });
                    container.querySelector('#' + target).classList.add('active');
                });
            });

            // Strategy toggles
            document.querySelectorAll('.strategy-card').forEach(card => {
                const toggle = card.querySelector('input[type="checkbox"]');
                const config = card.querySelector('.strategy-config');
                
                toggle.addEventListener('change', () => {
                    if (toggle.checked) {
                        card.classList.add('active');
                        config.classList.add('active');
                    } else {
                        card.classList.remove('active');
                        config.classList.remove('active');
                    }
                });
            });

            // Toggle API key visibility
            document.getElementById('toggleExchangeKey').addEventListener('click', function() {
                const apiKeyInput = document.getElementById('exchangeApiKey');
                const icon = this.querySelector('i');
                
                if (apiKeyInput.type === 'password') {
                    apiKeyInput.type = 'text';
                    icon.className = 'fas fa-eye-slash';
                } else {
                    apiKeyInput.type = 'password';
                    icon.className = 'fas fa-eye';
                }
            });
            
            document.getElementById('toggleExchangeSecret').addEventListener('click', function() {
                const apiSecretInput = document.getElementById('exchangeApiSecret');
                const icon = this.querySelector('i');
                
                if (apiSecretInput.type === 'password') {
                    apiSecretInput.type = 'text';
                    icon.className = 'fas fa-eye-slash';
                } else {
                    apiSecretInput.type = 'password';
                    icon.className = 'fas fa-eye';
                }
            });

            // Save configuration handlers
            document.getElementById('saveTradingConfig').addEventListener('click', saveTradingConfig);
            document.getElementById('saveDoAppConfig').addEventListener('click', saveDoAppConfig);
            document.getElementById('saveExchangeConfig').addEventListener('click', saveExchangeConfig);
            document.getElementById('saveStrategies').addEventListener('click', saveStrategies);

            // Test connections
            document.getElementById('testDoConnection').addEventListener('click', testDoConnection);
            document.getElementById('testExchangeConnection').addEventListener('click', testExchangeConnection);

            // Deployment actions
            document.getElementById('deployDoApp').addEventListener('click', deployDoApp);
            document.getElementById('optimizeAllocation').addEventListener('click', optimizeAllocation);
            document.getElementById('backtestStrategies').addEventListener('click', backtestStrategies);
            document.getElementById('estimateCost').addEventListener('click', estimateCost);

            // Trading actions
            document.getElementById('startTrading').addEventListener('click', startTrading);
            document.getElementById('stopTrading').addEventListener('click', stopTrading);
        }

        function loadSavedConfig() {
            // Load trading config
            const tradingConfig = localStorage.getItem('tradingConfig');
            if (tradingConfig) {
                const config = JSON.parse(tradingConfig);
                document.getElementById('primaryStrategy').value = config.primaryStrategy;
                document.getElementById('riskLevel').value = config.riskLevel;
                document.getElementById('tradingPairs').value = config.tradingPairs;
                document.getElementById('tradeAmount').value = config.tradeAmount;
                document.getElementById('maxOpenTrades').value = config.maxOpenTrades;
                document.getElementById('confidenceThreshold').value = config.confidenceThreshold;
                document.getElementById('stopLoss').value = config.stopLoss;
                document.getElementById('takeProfit').value = config.takeProfit;
            }

            // Load deployment config
            const deploymentConfig = localStorage.getItem('deploymentConfig');
            if (deploymentConfig) {
                const config = JSON.parse(deploymentConfig);
                document.getElementById('appName').value = config.appName;
                document.getElementById('appRegion').value = config.region;
                document.getElementById('appPlan').value = config.plan;
            }

            // Load exchange config
            const exchangeConfig = localStorage.getItem('exchangeConfig');
            if (exchangeConfig) {
                const config = JSON.parse(exchangeConfig);
                document.getElementById('exchangeSelect').value = config.exchange;
                document.getElementById('exchangeApiKey').value = config.apiKey;
                document.getElementById('exchangeApiSecret').value = config.apiSecret;
                document.getElementById('tradingMode').value = config.tradingMode;
                document.getElementById('exchangeLeverage').value = config.leverage;
                document.getElementById('sandboxMode').checked = config.sandboxMode;
            }

            // Load strategies config
            const strategiesConfig = localStorage.getItem('strategiesConfig');
            if (strategiesConfig) {
                const config = JSON.parse(strategiesConfig);
                
                // Enable strategies based on saved config
                config.forEach(strategy => {
                    const toggle = document.getElementById(`toggle${strategy.id}`);
                    if (toggle) {
                        toggle.checked = strategy.enabled;
                        toggle.dispatchEvent(new Event('change'));
                        
                        // Set strategy-specific config values
                        if (strategy.config) {
                            for (const [key, value] of Object.entries(strategy.config)) {
                                const input = document.querySelector(`#${strategy.id}-config [name="${key}"]`);
                                if (input) input.value = value;
                            }
                        }
                    }
                });
            }
        }

        async function saveTradingConfig() {
            const config = {
                primaryStrategy: document.getElementById('primaryStrategy').value,
                riskLevel: document.getElementById('riskLevel').value,
                tradingPairs: document.getElementById('tradingPairs').value,
                tradeAmount: document.getElementById('tradeAmount').value,
                maxOpenTrades: document.getElementById('maxOpenTrades').value,
                confidenceThreshold: document.getElementById('confidenceThreshold').value,
                stopLoss: document.getElementById('stopLoss').value,
                takeProfit: document.getElementById('takeProfit').value
            };

            try {
                const response = await fetch(API_ENDPOINTS.SAVE_CONFIG, {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json'
                    },
                    body: JSON.stringify({ type: 'trading', config })
                });

                if (response.ok) {
                    localStorage.setItem('tradingConfig', JSON.stringify(config));
                    configState.trading = config;
                    showNotification('Trading configuration saved successfully!', 'success');
                } else {
                    throw new Error('Failed to save trading configuration');
                }
            } catch (error) {
                showNotification('Error saving trading configuration: ' + error.message, 'error');
            }
        }

        async function saveDoAppConfig() {
            const config = {
                appName: document.getElementById('appName').value,
                region: document.getElementById('appRegion').value,
                plan: document.getElementById('appPlan').value
            };

            try {
                const response = await fetch(API_ENDPOINTS.SAVE_CONFIG, {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json'
                    },
                    body: JSON.stringify({ type: 'deployment', config })
                });

                if (response.ok) {
                    localStorage.setItem('deploymentConfig', JSON.stringify(config));
                    configState.deployment = config;
                    showNotification('DigitalOcean App configuration saved successfully!', 'success');
                } else {
                    throw new Error('Failed to save deployment configuration');
                }
            } catch (error) {
                showNotification('Error saving deployment configuration: ' + error.message, 'error');
            }
        }

        async function saveExchangeConfig() {
            const config = {
                exchange: document.getElementById('exchangeSelect').value,
                apiKey: document.getElementById('exchangeApiKey').value,
                apiSecret: document.getElementById('exchangeApiSecret').value,
                tradingMode: document.getElementById('tradingMode').value,
                leverage: document.getElementById('exchangeLeverage').value,
                sandboxMode: document.getElementById('sandboxMode').checked
            };

            try {
                const response = await fetch(API_ENDPOINTS.SAVE_CONFIG, {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json'
                    },
                    body: JSON.stringify({ type: 'exchange', config })
                });

                if (response.ok) {
                    localStorage.setItem('exchangeConfig', JSON.stringify(config));
                    configState.exchange = config;
                    showNotification('Exchange configuration saved successfully!', 'success');
                } else {
                    throw new Error('Failed to save exchange configuration');
                }
            } catch (error) {
                showNotification('Error saving exchange configuration: ' + error.message, 'error');
            }
        }

        async function saveStrategies() {
            const strategies = [];
            
            // Get all strategy configs
            const strategyIds = ['HFT', 'AI', 'ZeroLoss', 'DCA', 'Momentum', 'MeanReversion'];
            
            strategyIds.forEach(id => {
                const toggle = document.getElementById(`toggle${id}`);
                if (toggle && toggle.checked) {
                    const config = {};
                    
                    // Get all input values for this strategy
                    const inputs = document.querySelectorAll(`#${id.toLowerCase()}-config input, #${id.toLowerCase()}-config select`);
                    inputs.forEach(input => {
                        config[input.name || input.id] = input.value;
                    });
                    
                    strategies.push({
                        id: id,
                        enabled: true,
                        config: config
                    });
                }
            });

            try {
                const response = await fetch(API_ENDPOINTS.SAVE_CONFIG, {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json'
                    },
                    body: JSON.stringify({ type: 'strategies', config: strategies })
                });

                if (response.ok) {
                    localStorage.setItem('strategiesConfig', JSON.stringify(strategies));
                    configState.strategies = strategies;
                    showNotification('Trading strategies saved successfully!', 'success');
                } else {
                    throw new Error('Failed to save strategies configuration');
                }
            } catch (error) {
                showNotification('Error saving strategies configuration: ' + error.message, 'error');
            }
        }

        async function testDoConnection() {
            showNotification('Testing DigitalOcean connection...', 'info');
            
            try {
                const response = await fetch(API_ENDPOINTS.TEST_CONNECTION, {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json'
                    },
                    body: JSON.stringify({ type: 'digitalocean' })
                });

                if (response.ok) {
                    showNotification('DigitalOcean connection successful!', 'success');
                } else {
                    throw new Error('DigitalOcean connection test failed');
                }
            } catch (error) {
                showNotification('Error testing DigitalOcean connection: ' + error.message, 'error');
            }
        }

        async function testExchangeConnection() {
            const apiKey = document.getElementById('exchangeApiKey').value;
            const apiSecret = document.getElementById('exchangeApiSecret').value;
            
            if (!apiKey || !apiSecret) {
                showNotification('Please enter your exchange API key and secret', 'error');
                return;
            }
            
            const logs = document.getElementById('deployLog');
            logs.innerHTML = '';
            
            const addLog = (message, color = 'blue') => {
                const logEntry = document.createElement('div');
                logEntry.className = `text-${color}-400`;
                logEntry.textContent = message;
                logs.appendChild(logEntry);
                logs.scrollTop = logs.scrollHeight;
            };
            
            addLog('$ Testing exchange connection...');
            
            try {
                const response = await fetch(API_ENDPOINTS.TEST_CONNECTION, {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json'
                    },
                    body: JSON.stringify({ 
                        type: 'exchange', 
                        apiKey, 
                        apiSecret,
                        exchange: document.getElementById('exchangeSelect').value,
                        sandbox: document.getElementById('sandboxMode').checked
                    })
                });

                if (response.ok) {
                    const data = await response.json();
                    addLog('$ ✓ Exchange connection successful');
                    addLog(`$ Account balance: $${data.balance.toLocaleString()}`);
                    
                    showNotification('Exchange connection successful!', 'success');
                    
                    // Update dashboard with real balance
                    document.getElementById('portfolioValue').textContent = `$${data.balance.toLocaleString()}`;
                    botStatus.balance = data.balance;
                } else {
                    throw new Error('Exchange connection test failed');
                }
            } catch (error) {
                addLog('$ ✗ Exchange connection failed', 'red');
                showNotification('Error testing exchange connection: ' + error.message, 'error');
            }
        }

        async function deployDoApp() {
            const logs = document.getElementById('deployLog');
            logs.innerHTML = '';
            
            // Update status
            const statusIndicator = document.getElementById('statusIndicator');
            const statusText = document.getElementById('statusText');
            statusIndicator.className = 'w-3 h-3 rounded-full pulse';
            statusText.textContent = 'Deploying';
            
            const addLog = (message, color = 'blue') => {
                const logEntry = document.createElement('div');
                logEntry.className = `text-${color}-400`;
                logEntry.textContent = message;
                logs.appendChild(logEntry);
                logs.scrollTop = logs.scrollHeight;
            };
            
            addLog('$ Starting deployment to DigitalOcean App Platform...');
            
            try {
                const response = await fetch(API_ENDPOINTS.DEPLOY, {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json'
                    },
                    body: JSON.stringify(configState)
                });

                if (!response.ok) {
                    throw new Error('Deployment failed');
                }

                const reader = response.body.getReader();
                const decoder = new TextDecoder();
                
                while (true) {
                    const { value, done } = await reader.read();
                    if (done) break;
                    
                    const text = decoder.decode(value);
                    const lines = text.split('\n');
                    
                    for (const line of lines) {
                        if (line.trim()) {
                            try {
                                const logData = JSON.parse(line);
                                addLog(logData.message, logData.type === 'error' ? 'red' : 'green');
                                
                                if (logData.status === 'complete') {
                                    statusIndicator.className = 'w-3 h-3 rounded-full bg-green-400';
                                    statusText.textContent = 'Live';
                                    botStatus.deployed = true;
                                    
                                    showNotification('Deployment to DigitalOcean completed successfully!', 'success');
                                }
                            } catch (e) {
                                addLog(line);
                            }
                        }
                    }
                }
            } catch (error) {
                addLog('$ ✗ Deployment failed: ' + error.message, 'red');
                statusIndicator.className = 'w-3 h-3 rounded-full bg-red-400';
                statusText.textContent = 'Error';
                showNotification('Deployment failed: ' + error.message, 'error');
            }
        }

        async function startTrading() {
            try {
                const response = await fetch(API_ENDPOINTS.START_TRADING, {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json'
                    }
                });

                if (response.ok) {
                    document.getElementById('startTrading').disabled = true;
                    document.getElementById('stopTrading').disabled = false;
                    
                    const statusIndicator = document.getElementById('statusIndicator');
                    const statusText = document.getElementById('statusText');
                    statusIndicator.className = 'w-3 h-3 rounded-full pulse';
                    statusText.textContent = 'Trading';
                    
                    botStatus.running = true;
                    showNotification('Trading started successfully!', 'success');
                    
                    // Start polling for updates
                    startStatusPolling();
                } else {
                    throw new Error('Failed to start trading');
                }
            } catch (error) {
                showNotification('Error starting trading: ' + error.message, 'error');
            }
        }

        async function stopTrading() {
            try {
                const response = await fetch(API_ENDPOINTS.STOP_TRADING, {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json'
                    }
                });

                if (response.ok) {
                    document.getElementById('stopTrading').disabled = true;
                    document.getElementById('startTrading').disabled = false;
                    
                    const statusIndicator = document.getElementById('statusIndicator');
                    const statusText = document.getElementById('statusText');
                    statusIndicator.className = 'w-3 h-3 rounded-full bg-green-400';
                    statusText.textContent = 'Ready';
                    
                    botStatus.running = false;
                    showNotification('Trading stopped.', 'info');
                    
                    // Stop polling for updates
                    stopStatusPolling();
                } else {
                    throw new Error('Failed to stop trading');
                }
            } catch (error) {
                showNotification('Error stopping trading: ' + error.message, 'error');
            }
        }

        function optimizeAllocation() {
            // Simple optimization logic
            const strategies = [
                { id: 'HFT', allocation: 40 },
                { id: 'AI', allocation: 35 },
                { id: 'ZeroLoss', allocation: 25 },
                { id: 'DCA', allocation: 20 },
                { id: 'Momentum', allocation: 15 },
                { id: 'MeanReversion', allocation: 10 }
            ];
            
            strategies.forEach(strategy => {
                const allocationInput = document.querySelector(`#${strategy.id.toLowerCase()}-config input[type="number"]`);
                if (allocationInput) {
                    allocationInput.value = strategy.allocation;
                }
            });
            
            showNotification('Capital allocation optimized for balanced risk/return!', 'success');
        }

        async function backtestStrategies() {
            showNotification('Starting backtest of selected strategies...', 'info');
            
            try {
                const response = await fetch(API_ENDPOINTS.BACKTEST, {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json'
                    },
                    body: JSON.stringify({
                        strategies: configState.strategies,
                        exchange: configState.exchange,
                        period: '30d' // 30 days backtest period
                    })
                });

                if (response.ok) {
                    const data = await response.json();
                    showNotification(`Backtest completed. Total return: ${data.totalReturn}%`, 'success');
                } else {
                    throw new Error('Backtest failed');
                }
            } catch (error) {
                showNotification('Error running backtest: ' + error.message, 'error');
            }
        }

        function estimateCost() {
            const plan = document.getElementById('deployPlan').value;
            const database = document.getElementById('deployDatabase').value;
            
            let cost = 5;
            if (plan === 'professional') cost = 12;
            if (plan === 'performance') cost = 25;
            
            if (database === 'do-db') cost += 15;
            
            showNotification(`Estimated monthly cost: $${cost} (plus bandwidth if applicable)`, 'info');
        }

        let statusPollInterval;
        function startStatusPolling() {
            statusPollInterval = setInterval(updateStatus, 5000);
        }

        function stopStatusPolling() {
            clearInterval(statusPollInterval);
        }

        async function updateStatus() {
            if (!botStatus.running && !botStatus.deployed) return;
            
            try {
                const response = await fetch(API_ENDPOINTS.GET_STATUS);
                if (response.ok) {
                    const status = await response.json();
                    botStatus = { ...botStatus, ...status };
                    
                    // Update dashboard with real data
                    document.getElementById('portfolioValue').textContent = `$${status.balance.toLocaleString()}`;
                    document.getElementById('activeTrades').textContent = status.activeTrades.length;
                    document.getElementById('tradeSummary').textContent = `${status.buyTrades || 0} buys, ${status.sellTrades || 0} sells`;
                    
                    // Update trading activity
                    if (status.recentTrades && status.recentTrades.length > 0) {
                        const activityContainer = document.getElementById('tradingActivity');
                        activityContainer.innerHTML = '';
                        
                        status.recentTrades.forEach(trade => {
                            const tradeEl = document.createElement('div');
                            tradeEl.className = `flex justify-between items-center p-3 ${trade.side === 'buy' ? 'bg-green-50' : 'bg-red-50'} rounded-lg`;
                            tradeEl.innerHTML = `
                                <div>
                                    <p class="font-medium">${trade.symbol} ${trade.side}</p>
                                    <p class="text-sm text-gray-600">${trade.amount} @ $${trade.price}</p>
                                </div>
                                <div class="text-right">
                                    <p class="font-semibold ${trade.profit >= 0 ? 'text-green-500' : 'text-red-500'}">${trade.profit >= 0 ? '+' : ''}${trade.profit}%</p>
                                    <p class="text-sm text-gray-600">${trade.time}</p>
                                </div>
                            `;
                            activityContainer.appendChild(tradeEl);
                        });
                    }
                }
            } catch (error) {
                console.error('Error updating status:', error);
            }
        }

        function showNotification(message, type = 'info') {
            // Create notification element
            const notification = document.createElement('div');
            notification.className = `notification ${type}`;
            notification.textContent = message;
            
            document.getElementById('notificationContainer').appendChild(notification);
            
            // Show notification
            setTimeout(() => {
                notification.classList.add('show');
            }, 10);
            
            // Hide after 3 seconds
            setTimeout(() => {
                notification.classList.remove('show');
                setTimeout(() => {
                    notification.remove();
                }, 300);
            }, 3000);
        }
    </script>
</body>
</html>
