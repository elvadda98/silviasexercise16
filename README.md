<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ESL Vocabulary Exercise</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f0f8ff;
            margin: 0;
            padding: 20px;
            color: #333;
        }
        .container {
            max-width: 800px;
            margin: 0 auto;
            background-color: white;
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
        }
        h1, h2 {
            color: #008080;
        }
        .nav-buttons {
            display: flex;
            justify-content: space-between;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }
        button {
            background: linear-gradient(135deg, #4CAF90, #008080);
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 14px;
            transition: all 0.3s;
        }
        button:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
        }
        .score {
            font-size: 18px;
            font-weight: bold;
            color: #008080;
            margin-left: auto;
        }
        .section {
            display: none;
        }
        .section.active {
            display: block;
        }
        .vocab-item {
            background: linear-gradient(135deg, #e6f7ff, #b3f0ff);
            border-left: 5px solid #008080;
            padding: 15px;
            margin-bottom: 15px;
            border-radius: 8px;
        }
        .word-bank {
            background: linear-gradient(135deg, #4CAF90, #008080);
            color: white;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 20px;
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
        }
        .word-bank div {
            background: rgba(255, 255, 255, 0.2);
            padding: 8px 12px;
            border-radius: 5px;
            cursor: pointer;
            transition: all 0.2s;
        }
        .word-bank div:hover {
            background: rgba(255, 255, 255, 0.3);
        }
        .sentence {
            background: #f9f9f9;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 15px;
            border-left: 4px solid #4CAF90;
        }
        input[type="text"] {
            padding: 8px;
            border: 1px solid #ddd;
            border-radius: 4px;
            width: 180px;
        }
        .match-container {
            display: flex;
            justify-content: space-between;
            margin-bottom: 20px;
        }
        .match-column {
            width: 48%;
            background: #f9f9f9;
            padding: 15px;
            border-radius: 8px;
        }
        .match-item {
            padding: 10px;
            margin-bottom: 10px;
            border-radius: 5px;
            cursor: pointer;
            transition: all 0.2s;
        }
        .match-item:hover {
            background: #e6f7ff;
        }
        .correct {
            background-color: #d4edda !important;
            color: #155724;
        }
        .incorrect {
            background-color: #f8d7da !important;
            color: #721c24;
        }
        .selected {
            background-color: #d1ecf1 !important;
        }
        .feedback {
            margin-top: 5px;
            font-size: 14px;
            font-style: italic;
        }
        .microphone-btn {
            background: linear-gradient(135deg, #ff6b6b, #ee5a24);
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-left: 10px;
        }
        .pronunciation-input {
            display: inline-flex;
            align-items: center;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="score">Score: 0 / 18</div>
        <div class="nav-buttons">
            <button onclick="showSection('vocabulary')">Vocabulary List</button>
            <button onclick="showSection('writing')">Fill in the Gaps (Writing)</button>
            <button onclick="showSection('matching')">Match Definitions</button>
            <button onclick="showSection('pronunciation')">Fill in the Gaps (Pronunciation)</button>
        </div>

        <!-- Vocabulary List Section -->
        <div id="vocabulary" class="section active">
            <h2>Vocabulary List</h2>
            <div class="vocab-item">
                <h3>delay <button onclick="speak('delay')">▶️ Hear</button></h3>
                <p><strong>Context:</strong> a period of time by which something is late</p>
                <p><strong>Meaning:</strong> a situation in which something happens later than it should</p>
                <p><strong>Example:</strong> There was a delay in the train schedule due to bad weather.</p>
            </div>
            <div class="vocab-item">
                <h3>shirt <button onclick="speak('shirt')">▶️ Hear</button></h3>
                <p><strong>Context:</strong> a garment for the upper body</p>
                <p><strong>Meaning:</strong> a piece of clothing for the upper body, typically with sleeves and a collar</p>
                <p><strong>Example:</strong> He wore a blue shirt to the meeting.</p>
            </div>
            <div class="vocab-item">
                <h3>iron <button onclick="speak('iron')">▶️ Hear</button></h3>
                <p><strong>Context:</strong> as stirare (to press clothes)</p>
                <p><strong>Meaning:</strong> to remove wrinkles from clothes using a heated iron</p>
                <p><strong>Example:</strong> She needs to iron her dress before the party.</p>
            </div>
            <div class="vocab-item">
                <h3>draining <button onclick="speak('draining')">▶️ Hear</button></h3>
                <p><strong>Context:</strong> exhausting, tiring</p>
                <p><strong>Meaning:</strong> causing someone to feel very tired or weak</p>
                <p><strong>Example:</strong> Working all night was really draining.</p>
            </div>
            <div class="vocab-item">
                <h3>upset <button onclick="speak('upset')">▶️ Hear</button></h3>
                <p><strong>Context:</strong> unhappy, disappointed, or worried</p>
                <p><strong>Meaning:</strong> unhappy, disappointed, or worried</p>
                <p><strong>Example:</strong> She was upset after the argument with her friend.</p>
            </div>
            <div class="vocab-item">
                <h3>pretend <button onclick="speak('pretend')">▶️ Hear</button></h3>
                <p><strong>Context:</strong> as fare finta (to act as if something is true)</p>
                <p><strong>Meaning:</strong> to behave as if something is true when it is not</p>
                <p><strong>Example:</strong> The children pretended to be pirates.</p>
            </div>
        </div>

        <!-- Fill in the Gaps (Writing) Section -->
        <div id="writing" class="section">
            <h2>Fill in the Gaps (Writing)</h2>
            <div class="word-bank" id="writingWordBank">
                <div onclick="selectWord('pretend')">pretend</div>
                <div onclick="selectWord('delay')">delay</div>
                <div onclick="selectWord('iron')">iron</div>
                <div onclick="selectWord('shirt')">shirt</div>
                <div onclick="selectWord('draining')">draining</div>
            </div>
            <div class="sentence" id="sentence1">
                <p>There was a long <input type="text" id="input1" placeholder="___"> at the airport.</p>
                <div class="feedback" id="feedback1"></div>
            </div>
            <div class="sentence" id="sentence2">
                <p>He wore a white <input type="text" id="input2" placeholder="___"> to the party.</p>
                <div class="feedback" id="feedback2"></div>
            </div>
            <div class="sentence" id="sentence3">
                <p>The <input type="text" id="input3" placeholder="___"> says it will rain tomorrow.</p>
                <div class="feedback" id="feedback3"></div>
            </div>
            <div class="sentence" id="sentence4">
                <p>Looking after three children all day is <input type="text" id="input4" placeholder="___">.</p>
                <div class="feedback" id="feedback4"></div>
            </div>
            <div class="sentence" id="sentence5">
                <p>He forgot to <input type="text" id="input5" placeholder="___"> his clothes before the interview.</p>
                <div class="feedback" id="feedback5"></div>
            </div>
            <button onclick="checkWritingAnswers()">Check Answers</button>
            <button onclick="resetWriting()">Reset</button>
        </div>

        <!-- Match Definitions Section -->
        <div id="matching" class="section">
            <h2>Match Definitions</h2>
            <div class="match-container">
                <div class="match-column">
                    <h3>Words</h3>
                    <div class="match-item" onclick="selectWordMatch('draining')">draining</div>
                    <div class="match-item" onclick="selectWordMatch('iron')">iron</div>
                    <div class="match-item" onclick="selectWordMatch('shirt')">shirt</div>
                    <div class="match-item" onclick="selectWordMatch('delay')">delay</div>
                    <div class="match-item" onclick="selectWordMatch('pretend')">pretend</div>
                </div>
                <div class="match-column">
                    <h3>Definitions</h3>
                    <div class="match-item" onclick="selectDefinitionMatch('a situation in which something happens later than it should')">a situation in which something happens later than it should</div>
                    <div class="match-item" onclick="selectDefinitionMatch('to behave as if something is true when it is not')">to behave as if something is true when it is not</div>
                    <div class="match-item" onclick="selectDefinitionMatch('a piece of clothing for the upper body, typically with sleeves and a collar')">a piece of clothing for the upper body, typically with sleeves and a collar</div>
                    <div class="match-item" onclick="selectDefinitionMatch('to remove wrinkles from clothes using a heated iron')">to remove wrinkles from clothes using a heated iron</div>
                    <div class="match-item" onclick="selectDefinitionMatch('causing someone to feel very tired or weak')">causing someone to feel very tired or weak</div>
                </div>
            </div>
            <button onclick="checkMatchingAnswers()">Check Matches</button>
            <button onclick="resetMatching()">Reset</button>
        </div>

        <!-- Fill in the Gaps (Pronunciation) Section -->
        <div id="pronunciation" class="section">
            <h2>Fill in the Gaps (Pronunciation)</h2>
            <div class="word-bank" id="pronunciationWordBank">
                <div>shirt</div>
                <div>pretend</div>
                <div>draining</div>
                <div>delay</div>
                <div>iron</div>
            </div>
            <div class="sentence">
                <p>There was a <span class="pronunciation-input"><input type="text" id="pronunciationInput1" placeholder="___" readonly> <button class="microphone-btn" onclick="startRecognition('delay', 'pronunciationInput1')">🎤</button></span> in the flight schedule.</p>
                <div class="feedback" id="pronunciationFeedback1"></div>
            </div>
            <div class="sentence">
                <p>He wore a blue <span class="pronunciation-input"><input type="text" id="pronunciationInput2" placeholder="___" readonly> <button class="microphone-btn" onclick="startRecognition('shirt', 'pronunciationInput2')">🎤</button></span> to work.</p>
                <div class="feedback" id="pronunciationFeedback2"></div>
            </div>
            <div class="sentence">
                <p>She needs to <span class="pronunciation-input"><input type="text" id="pronunciationInput3" placeholder="___" readonly> <button class="microphone-btn" onclick="startRecognition('iron', 'pronunciationInput3')">🎤</button></span> her blouse.</p>
                <div class="feedback" id="pronunciationFeedback3"></div>
            </div>
            <div class="sentence">
                <p>Looking after the kids all day is <span class="pronunciation-input"><input type="text" id="pronunciationInput4" placeholder="___" readonly> <button class="microphone-btn" onclick="startRecognition('draining', 'pronunciationInput4')">🎤</button></span>.</p>
                <div class="feedback" id="pronunciationFeedback4"></div>
            </div>
            <div class="sentence">
                <p>They decided to <span class="pronunciation-input"><input type="text" id="pronunciationInput5" placeholder="___" readonly> <button class="microphone-btn" onclick="startRecognition('pretend', 'pronunciationInput5')">🎤</button></span> they didn't hear the noise.</p>
                <div class="feedback" id="pronunciationFeedback5"></div>
            </div>
        </div>
    </div>

    <script>
        let score = 0;
        const totalScore = 18;
        let selectedWord = null;
        let selectedDefinition = null;
        let selectedWordMatch = null;
        let selectedInput = null;
        let recognition = null;

        // Initialize speech recognition
        if ('webkitSpeechRecognition' in window) {
            recognition = new webkitSpeechRecognition();
        } else if ('SpeechRecognition' in window) {
            recognition = new SpeechRecognition();
        }

        if (recognition) {
            recognition.continuous = false;
            recognition.interimResults = false;
            recognition.lang = 'en-US';

            recognition.onresult = function(event) {
                const result = event.results[0][0].transcript.trim().toLowerCase();
                const expectedWord = selectedInput.dataset.expected.toLowerCase();
                const inputField = document.getElementById(selectedInput.id);

                if (result === expectedWord) {
                    inputField.value = selectedInput.dataset.expected;
                    inputField.className = 'correct';
                    document.getElementById('pronunciationFeedback' + selectedInput.id.slice(-1)).textContent = 'Correct!';
                    document.getElementById('pronunciationFeedback' + selectedInput.id.slice(-1)).style.color = 'green';
                    if (!selectedInput.dataset.scored) {
                        score++;
                        selectedInput.dataset.scored = 'true';
                        updateScore();
                    }
                } else {
                    inputField.className = 'incorrect';
                    document.getElementById('pronunciationFeedback' + selectedInput.id.slice(-1)).textContent = `Incorrect. You said: "${result}". Try again!`;
                    document.getElementById('pronunciationFeedback' + selectedInput.id.slice(-1)).style.color = 'red';
                }
            };

            recognition.onerror = function(event) {
                document.getElementById('pronunciationFeedback' + selectedInput.id.slice(-1)).textContent = 'Error occurred in recognition: ' + event.error;
                document.getElementById('pronunciationFeedback' + selectedInput.id.slice(-1)).style.color = 'red';
            };
        }

        function startRecognition(expectedWord, inputId) {
            selectedInput = document.getElementById(inputId);
            selectedInput.dataset.expected = expectedWord;
            if (recognition) {
                recognition.start();
            } else {
                alert('Speech recognition not supported in your browser.');
            }
        }

        function showSection(sectionId) {
            document.querySelectorAll('.section').forEach(section => {
                section.classList.remove('active');
            });
            document.getElementById(sectionId).classList.add('active');
        }

        function speak(word) {
            const u = new SpeechSynthesisUtterance(word);
            u.lang = "en-US";
            speechSynthesis.speak(u);
        }

        function selectWord(word) {
            selectedWord = word;
            document.querySelectorAll('#writingWordBank div').forEach(div => {
                div.style.backgroundColor = div.textContent === word ? '#a5d8ff' : 'rgba(255, 255, 255, 0.2)';
            });
        }

        function checkWritingAnswers() {
            // Check sentence 1
            const input1 = document.getElementById('input1').value.trim().toLowerCase();
            if (input1 === 'delay') {
                document.getElementById('input1').className = 'correct';
                document.getElementById('feedback1').textContent = 'Correct!';
                document.getElementById('feedback1').style.color = 'green';
                if (!document.getElementById('input1').dataset.scored) {
                    score++;
                    document.getElementById('input1').dataset.scored = 'true';
                }
            } else {
                document.getElementById('input1').className = 'incorrect';
                document.getElementById('feedback1').textContent = 'Incorrect. Try again!';
                document.getElementById('feedback1').style.color = 'red';
            }

            // Check sentence 2
            const input2 = document.getElementById('input2').value.trim().toLowerCase();
            if (input2 === 'shirt') {
                document.getElementById('input2').className = 'correct';
                document.getElementById('feedback2').textContent = 'Correct!';
                document.getElementById('feedback2').style.color = 'green';
                if (!document.getElementById('input2').dataset.scored) {
                    score++;
                    document.getElementById('input2').dataset.scored = 'true';
                }
            } else {
                document.getElementById('input2').className = 'incorrect';
                document.getElementById('feedback2').textContent = 'Incorrect. Try again!';
                document.getElementById('feedback2').style.color = 'red';
            }

            // Check sentence 3
            const input3 = document.getElementById('input3').value.trim().toLowerCase();
            if (input3 === 'forecast') {
                document.getElementById('input3').className = 'correct';
                document.getElementById('feedback3').textContent = 'Correct!';
                document.getElementById('feedback3').style.color = 'green';
                if (!document.getElementById('input3').dataset.scored) {
                    score++;
                    document.getElementById('input3').dataset.scored = 'true';
                }
            } else {
                document.getElementById('input3').className = 'incorrect';
                document.getElementById('feedback3').textContent = 'Incorrect. Try again!';
                document.getElementById('feedback3').style.color = 'red';
            }

            // Check sentence 4
            const input4 = document.getElementById('input4').value.trim().toLowerCase();
            if (input4 === 'draining') {
                document.getElementById('input4').className = 'correct';
                document.getElementById('feedback4').textContent = 'Correct!';
                document.getElementById('feedback4').style.color = 'green';
                if (!document.getElementById('input4').dataset.scored) {
                    score++;
                    document.getElementById('input4').dataset.scored = 'true';
                }
            } else {
                document.getElementById('input4').className = 'incorrect';
                document.getElementById('feedback4').textContent = 'Incorrect. Try again!';
                document.getElementById('feedback4').style.color = 'red';
            }

            // Check sentence 5
            const input5 = document.getElementById('input5').value.trim().toLowerCase();
            if (input5 === 'iron') {
                document.getElementById('input5').className = 'correct';
                document.getElementById('feedback5').textContent = 'Correct!';
                document.getElementById('feedback5').style.color = 'green';
                if (!document.getElementById('input5').dataset.scored) {
                    score++;
                    document.getElementById('input5').dataset.scored = 'true';
                }
            } else {
                document.getElementById('input5').className = 'incorrect';
                document.getElementById('feedback5').textContent = 'Incorrect. Try again!';
                document.getElementById('feedback5').style.color = 'red';
            }

            updateScore();
        }

        function resetWriting() {
            document.querySelectorAll('#writing input[type="text"]').forEach(input => {
                input.value = '';
                input.className = '';
                input.dataset.scored = '';
            });
            document.querySelectorAll('#writing .feedback').forEach(feedback => {
                feedback.textContent = '';
            });
        }

        function selectWordMatch(word) {
            selectedWordMatch = word;
            document.querySelectorAll('.match-item').forEach(item => {
                if (item.textContent === word) {
                    item.classList.add('selected');
                } else {
                    item.classList.remove('selected');
                }
            });
        }

        function selectDefinitionMatch(definition) {
            if (selectedWordMatch) {
                const definitionElement = Array.from(document.querySelectorAll('.match-item')).find(el => el.textContent === definition);
                if (definitionElement) {
                    definitionElement.classList.add('selected');
                    checkMatch(selectedWordMatch, definition);
                }
            }
        }

        function checkMatch(word, definition) {
            const correctPairs = {
                'delay': 'a situation in which something happens later than it should',
                'shirt': 'a piece of clothing for the upper body, typically with sleeves and a collar',
                'iron': 'to remove wrinkles from clothes using a heated iron',
                'draining': 'causing someone to feel very tired or weak',
                'pretend': 'to behave as if something is true when it is not'
            };

            if (correctPairs[word] === definition) {
                document.querySelectorAll('.match-item').forEach(item => {
                    if (item.textContent === word || item.textContent === definition) {
                        item.classList.add('correct');
                        item.classList.remove('selected');
                    }
                });
                if (!document.querySelector(`.match-item:not(.correct):contains('${word}')`).dataset.scored) {
                    score++;
                    document.querySelector(`.match-item:not(.correct):contains('${word}')`).dataset.scored = 'true';
                    updateScore();
                }
            } else {
                alert('Incorrect match. Try again!');
            }
            selectedWordMatch = null;
        }

        function checkMatchingAnswers() {
            updateScore();
        }

        function resetMatching() {
            document.querySelectorAll('.match-item').forEach(item => {
                item.classList.remove('correct', 'selected');
                item.dataset.scored = '';
            });
        }

        function updateScore() {
            document.querySelector('.score').textContent = `Score: ${score} / ${totalScore}`;
        }
    </script>
</body>
</html>
