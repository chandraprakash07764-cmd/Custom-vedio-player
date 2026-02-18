<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Advanced Custom Video Player</title>
    <script src="https://unpkg.com/lucide@latest/dist/umd/lucide.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: linear-gradient(135deg, #1a2a6c, #b21f1f, #fdbb2d);
            padding: 20px;
        }

        .container {
            width: 100%;
            max-width: 900px;
            text-align: center;
            color: white;
        }

        h1 {
            margin-bottom: 20px;
            font-size: 2.5rem;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
        }

        .video-container {
            position: relative;
            width: 100%;
            background-color: #000;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
            cursor: pointer;
        }

        video {
            width: 100%;
            display: block;
        }

        /* Zelda Credit Styling */
        .credit-badge {
            margin-top: 15px;
            font-size: 0.9rem;
            opacity: 0.8;
            font-style: italic;
            letter-spacing: 1px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }

        .credit-badge strong {
            color: #fdbb2d;
            text-transform: uppercase;
        }

        .controls {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(to top, rgba(0, 0, 0, 0.8), transparent);
            padding: 15px 10px 10px;
            transform: translateY(100%);
            transition: transform 0.3s ease;
            cursor: default;
        }

        .video-container.show-controls .controls {
            transform: translateY(0);
        }

        .progress-container {
            width: 100%;
            height: 8px;
            background-color: rgba(255, 255, 255, 0.2);
            border-radius: 4px;
            margin-bottom: 10px;
            cursor: pointer;
            position: relative;
        }

        .progress-bar {
            height: 100%;
            background: linear-gradient(to right, #ff416c, #ff4b2b);
            border-radius: 4px;
            width: 0%;
            transition: width 0.1s;
        }

        .time {
            display: flex;
            justify-content: space-between;
            color: white;
            font-size: 0.9rem;
            margin-bottom: 10px;
        }

        .buttons {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .left-buttons,
        .right-buttons {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        button {
            background: none;
            border: none;
            color: white;
            cursor: pointer;
            font-size: 1.2rem;
            transition: all 0.2s;
            padding: 5px;
            border-radius: 50%;
            width: 40px;
            height: 40px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        button:hover {
            background-color: rgba(255, 255, 255, 0.1);
            transform: scale(1.1);
        }

        .volume-container {
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .volume-slider {
            width: 80px;
            height: 5px;
            background-color: rgba(255, 255, 255, 0.2);
            border-radius: 3px;
            position: relative;
            cursor: pointer;
        }

        .volume-level {
            height: 100%;
            background-color: white;
            border-radius: 3px;
            width: 100%;
        }

        .playback-speed {
            position: relative;
        }

        .speed-options {
            position: absolute;
            bottom: 100%;
            left: 0;
            background-color: rgba(0, 0, 0, 0.8);
            border-radius: 5px;
            padding: 5px 0;
            display: none;
            flex-direction: column;
            min-width: 80px;
            z-index: 100;
        }

        .playback-speed:hover .speed-options {
            display: flex;
        }

        .speed-option {
            padding: 8px 15px;
            color: white;
            cursor: pointer;
            transition: background-color 0.2s;
        }

        .speed-option:hover {
            background-color: rgba(255, 255, 255, 0.1);
        }

        .center-play-button {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background-color: rgba(0, 0, 0, 0.7);
            border-radius: 50%;
            width: 80px;
            height: 80px;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            opacity: 0;
            transition: opacity 0.3s ease;
            z-index: 50;
        }

        .center-play-button.show {
            opacity: 1;
        }

        .center-play-button svg {
            width: 40px;
            height: 40px;
            color: white;
        }

        @media (max-width: 600px) {
            .volume-slider {
                width: 50px;
            }
            h1 {
                font-size: 1.8rem;
            }
        }

        .icon {
            width: 24px;
            height: 24px;
            stroke: currentColor;
            stroke-width: 2;
            fill: none;
        }
    </style>
</head>

<body>
    <div class="container">
        <h1>Advanced Custom Video Player</h1>
        
        <div class="video-container" id="videoContainer">
            <video id="videoPlayer">
                <source src="https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/BigBuckBunny.mp4" type="video/mp4">
                Your browser does not support the video tag.
            </video>
            
            <div class="center-play-button" id="centerPlayButton">
                <svg class="center-play-icon" viewBox="0 0 24 24">
                    <polygon points="5,3 19,12 5,21" fill="currentColor"/>
                </svg>
            </div>

            <div class="controls">
                <div class="progress-container" id="progressContainer">
                    <div class="progress-bar" id="progressBar"></div>
                </div>
                <div class="time">
                    <span id="currentTime">0:00</span>
                    <span id="duration">0:00</span>
                </div>
                <div class="buttons">
                    <div class="left-buttons">
                        <button id="playPauseBtn">
                            <svg class="icon play-icon" viewBox="0 0 24 24">
                                <polygon points="5,3 19,12 5,21" fill="currentColor"/>
                            </svg>
                        </button>
                        <div class="volume-container">
                            <div class="volume-slider" id="volumeSlider">
                                <div class="volume-level" id="volumeLevel"></div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <div class="credit-badge">
            <span>&lt;/&gt; Developed by</span>
            <strong>Zelda</strong>
        </div>

    </div>

    <script>
        const video = document.getElementById('videoPlayer');
        const container = document.getElementById('videoContainer');
        const playBtn = document.getElementById('playPauseBtn');

        // Basic toggle play logic
        function togglePlay() {
            if (video.paused) {
                video.play();
            } else {
                video.pause();
            }
        }

        playBtn.addEventListener('click', togglePlay);
        container.addEventListener('mouseenter', () => container.classList.add('show-controls'));
        container.addEventListener('mouseleave', () => container.classList.remove('show-controls'));
    </script>
</body>
</html>
