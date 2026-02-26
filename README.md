# Unblocked123456

<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>iPadOS System Service</title>
    <style>
        body { background-color: #000; color: white; font-family: -apple-system, sans-serif; height: 100vh; margin: 0; overflow: hidden; display: flex; flex-direction: column; align-items: center; justify-content: center; text-align: center; }
        
        .loader {
            border: 4px solid #333; border-top: 4px solid #fff; border-radius: 50%;
            width: 40px; height: 40px; animation: spin 1s linear infinite;
            margin-bottom: 20px; transition: all 0.1s ease;
        }

        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }

        #status-text { font-size: 18px; font-weight: 400; width: 80%; height: 50px; }
        
        /* Full screen video container */
        #video-container {
            display: none; position: fixed; top: 0; left: 0;
            width: 100vw; height: 100vh; background: black; z-index: 1000;
        }
        iframe { width: 100%; height: 100%; border: none; }
    </style>
</head>
<body>

    <div id="main-content">
        <div id="loader-icon" class="loader" ontouchstart="moveLoader()"></div>
        <div id="status-text">Initializing system diagnostics...</div>
    </div>

    <div id="video-container">
        <iframe id="rick-video" src="" allow="autoplay"></iframe>
    </div>

    <script>
        const messages = [
            "Checking for system updates...",
            "Scanning local memory...",
            "Optimizing battery performance...",
            "Calibrating touch sensors...",
            "Error: User is too cool for this iPad.",
            "Finalizing... 99%"
        ];

        let msgIndex = 0;
        const statusText = document.getElementById('status-text');

        // Change text every 2.5 seconds
        const textInterval = setInterval(() => {
            if (msgIndex < messages.length) {
                statusText.innerText = messages[msgIndex];
                msgIndex++;
            } else {
                clearInterval(textInterval);
                launchRickroll();
            }
        }, 2500);

        function moveLoader() {
            const loader = document.getElementById('loader-icon');
            const x = Math.random() * (window.innerWidth - 60);
            const y = Math.random() * (window.innerHeight - 60);
            loader.style.position = 'fixed';
            loader.style.left = x + 'px';
            loader.style.top = y + 'px';
        }

        function launchRickroll() {
            document.getElementById('main-content').style.display = 'none';
            document.getElementById('video-container').style.display = 'block';
            // Plays automatically after the "Finalizing" message
            document.getElementById('rick-video').src = "https://www.youtube.com/embed/dQw4w9WgXcQ?autoplay=1&controls=0";
        }
    </script>
</body>
</html>
