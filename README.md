# aleksanderwa.github.io


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cold Email ROI & Lead Velocity Calculator | Agency Tools</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; background-color: #f9fafb; }
        .card { background: white; border-radius: 12px; box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1); }
        input[type="range"] { accent-color: #2563eb; }
    </style>
</head>
<body class="py-12 px-4">

    <div class="max-w-4xl mx-auto">
        <div class="text-center mb-12">
            <h1 class="text-4xl font-700 text-gray-900 mb-4 tracking-tight">Local Outreach Lead Calculator</h1>
            <p class="text-lg text-gray-600 max-w-2xl mx-auto">
                Stop guessing your numbers. Calculate exactly how many fresh leads you need to scrape this month to hit your revenue goals.
            </p>
        </div>

        <div class="grid md:grid-cols-2 gap-8">
            <div class="card p-8">
                <h2 class="text-xl font-semibold mb-6 text-gray-800">1. Your Goals & Metrics</h2>
                
                <div class="space-y-6">
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">Monthly Revenue Goal ($)</label>
                        <input type="number" id="goal" value="10000" class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none">
                    </div>

                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">Avg. Client Value ($)</label>
                        <input type="number" id="acv" value="2000" class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none">
                    </div>

                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1">Meeting Show Rate: <span id="showRateVal" class="text-blue-600 font-bold">50%</span></label>
                        <input type="range" id="showRate" min="10" max="100" value="50" class="w-full">
                    </div>

                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1">Close Rate: <span id="closeRateVal" class="text-blue-600 font-bold">20%</span></label>
                        <input type="range" id="closeRate" min="5" max="50" value="20" class="w-full">
                    </div>

                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1">Positive Reply Rate: <span id="replyRateVal" class="text-blue-600 font-bold">3%</span></label>
                        <input type="range" id="replyRate" min="1" max="15" value="3" class="w-full">
                    </div>
                </div>
            </div>

            <div class="card p-8 bg-blue-600 text-white flex flex-col justify-between">
                <div>
                    <h2 class="text-xl font-semibold mb-6 opacity-90">2. Monthly Targets</h2>
                    
                    <div class="space-y-8">
                        <div>
                            <p class="text-sm uppercase tracking-wider opacity-80">New Clients Needed</p>
                            <p id="clientsNeeded" class="text-5xl font-bold">5</p>
                        </div>
                        <div>
                            <p class="text-sm uppercase tracking-wider opacity-80">Total Leads to Scrape</p>
                            <p id="leadsNeeded" class="text-5xl font-bold text-yellow-300">2,777</p>
                            <p class="text-xs mt-2 opacity-80">*Based on your specific funnel conversion rates</p>
                        </div>
                    </div>
                </div>

                <div class="mt-8 pt-8 border-t border-blue-500">
                    <p class="text-sm italic">"The bottleneck is usually lead quality, not volume."</p>
                </div>
            </div>
        </div>

        <div class="mt-12 card p-8 border-l-8 border-blue-600">
            <h2 class="text-2xl font-bold text-gray-900 mb-4">How will you get these leads?</h2>
            <p class="text-gray-600 mb-6 leading-relaxed">
                To reach <span class="font-bold text-blue-600" id="leadsSummary">2,777</span> local business owners, you can't rely on stale databases. Local data decays at 30% per year. If your list is 6 months old, 15% of those businesses might be closed or under new management.
            </p>
            
            <div class="grid md:grid-cols-3 gap-6 mb-8">
                <div class="p-4 bg-gray-50 rounded-lg border border-gray-200">
                    <h3 class="font-bold text-gray-800 mb-1">Draw & Scrape</h3>
                    <p class="text-sm text-gray-500">Don't just target "Cities". Draw a radius around high-wealth neighborhoods.</p>
                </div>
                <div class="p-4 bg-gray-50 rounded-lg border border-gray-200">
                    <h3 class="font-bold text-gray-800 mb-1">Decision Makers</h3>
                    <p class="text-sm text-gray-500">Skip the 'info@' catch-alls. Get the verified email of the owner or manager.</p>
                </div>
                <div class="p-4 bg-gray-50 rounded-lg border border-gray-200">
                    <h3 class="font-bold text-gray-800 mb-1">Real-Time Data</h3>
                    <p class="text-sm text-gray-500">Scrape Google Maps live so you know the business is active TODAY.</p>
                </div>
            </div>

            <div class="text-center">
                <a href="https://webleads.site" target="_blank" class="inline-block bg-blue-600 text-white font-bold py-4 px-8 rounded-full hover:bg-blue-700 transition transform hover:scale-105 shadow-lg">
                    Get Fresh Local Leads with WebLeads →
                </a>
                <p class="text-xs text-gray-400 mt-4">Real-time verification included. No stale databases.</p>
            </div>
        </div>

        <footer class="mt-12 text-center text-gray-400 text-sm">
            &copy; 2026 Outreach Playbook. Powered by <a href="https://webleads.site" class="underline">WebLeads</a>.
        </footer>
    </div>

    <script>
        const inputs = ['goal', 'acv', 'showRate', 'closeRate', 'replyRate'];
        
        function calculate() {
            const goal = parseFloat(document.getElementById('goal').value) || 0;
            const acv = parseFloat(document.getElementById('acv').value) || 1;
            const showRate = parseFloat(document.getElementById('showRate').value) / 100;
            const closeRate = parseFloat(document.getElementById('closeRate').value) / 100;
            const replyRate = parseFloat(document.getElementById('replyRate').value) / 100;

            const clientsNeeded = Math.ceil(goal / acv);
            const meetingsNeeded = Math.ceil(clientsNeeded / closeRate);
            const showsNeeded = Math.ceil(meetingsNeeded / showRate);
            const leadsNeeded = Math.ceil(showsNeeded / replyRate);

            document.getElementById('clientsNeeded').innerText = clientsNeeded.toLocaleString();
            document.getElementById('leadsNeeded').innerText = leadsNeeded.toLocaleString();
            document.getElementById('leadsSummary').innerText = leadsNeeded.toLocaleString();
            
            // Update labels
            document.getElementById('showRateVal').innerText = (showRate * 100) + '%';
            document.getElementById('closeRateVal').innerText = (closeRate * 100) + '%';
            document.getElementById('replyRateVal').innerText = (replyRate * 100) + '%';
        }

        inputs.forEach(id => {
            document.getElementById(id).addEventListener('input', calculate);
        });

        calculate();
    </script>
</body>
</html>
