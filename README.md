window.SpeechRecognition || window.webkitSpeechRecognition;
    recognition = new SpeechRecognition();
    recognition.continuous = false;
    recognition.interimResults = false;
    recognition.lang = 'en-US';

    recognition.onresult = (event) => {
      const text = event.results[0][0].transcript;
      document.getElementById('userInput').value = text;
      sendMessage();
    };

    recognition.onend = () => {
      isListening = false;
      document.getElementById('micBtn').classList.remove('listening');
    };

    recognition.onerror = () => {
      isListening = false;
      document.getElementById('micBtn').classList.remove('listening');
    };
  }

  function toggleMic() {
    if (!recognition) {
      alert('Speech recognition is not supported in this browser. Please use Chrome or Edge.');
      return;
    }

    if (isListening) {
      recognition.stop();
      return;
    }

    isListening = true;
    document.getElementById('micBtn').classList.add('listening');
    recognition.start();
  }

  // =============== CHAT LOGIC ===============
  function addMessage(text, isUser) {
    const div = document.createElement('div');
    div.className = 'message ' + (isUser ? 'user' : 'ai');
    div.textContent = text;
    document.getElementById('chat').appendChild(div);
    document.getElementById('chat').scrollTop = document.getElementById('chat').scrollHeight;
  }

  // Simple local AI responses (you can later connect to a real API)
  function getAIResponse(userText) {
    const text = userText.toLowerCase();

    if (text.includes('hello') || text.includes('hi') || text.includes('hey')) {
      return "Hello! It's nice to talk with you. How are you feeling today?";
    }
    if (text.includes('how are you')) {
      return "I'm doing well, thank you for asking! How about you?";
    }
    if (text.includes('story') || text.includes('tell me a story')) {
      return "Once upon a time, there was a kind little rabbit who loved helping others. One day the rabbit found a lost bird and helped it find its way home. The bird was so happy that it sang a beautiful song for the rabbit. The end!";
    }
    if (text.includes('math') || text.includes('calculate') || text.includes('plus') || text.includes('minus')) {
      return "I can help with simple math! Tell me the numbers, for example: What is 12 plus 8?";
    }
    if (text.includes('time') || text.includes('what time')) {
      return "The current time is " + new Date().toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'});
    }
    if (text.includes('date') || text.includes('today')) {
      return "Today is " + new Date().toLocaleDateString('en-US', {weekday: 'long', year: 'numeric', month: 'long', day: 'numeric'});
    }
    if (text.includes('joke')) {
      return "Why did the scarecrow win an award? Because he was outstanding in his field!";
    }
    if (text.includes('thank')) {
      return "You're very welcome! I'm always happy to help.";
    }
    if (text.includes('bye') || text.includes('goodbye')) {
      return "Goodbye! Take care and come back anytime you want to talk.";
    }

    // Default friendly reply
    return "That's interesting! Tell me more, or ask me about a story, a joke, the time, or simple math.";
  }

  function sendMessage() {
    const input = document.getElementById('userInput');
    const text = input.value.trim();
    if (!text) return;

    addMessage(text, true);
    input.value = '';

    // Simulate thinking delay
    setTimeout(() => {
      const reply = getAIResponse(text);
      addMessage(reply, false);
      speak(reply);
    }, 600);
  }

  // =============== MODE SWITCHING ===============
  function setMode(mode) {
    document.body.className = mode;
    document.getElementById('modeSelect').value = mode;
  }

  function toggleSettings() {
    document.getElementById('settingsPanel').classList.toggle('open');
  }

  // Speak the welcome message on load
  window.onload = () => {
    setTimeout(() => {
      speak("Hello! I am your friendly AI helper. You can type or press the microphone and talk to me.");
    }, 800);
  };
</script>
</body>
</html>window.SpeechRecognition || window.webkitSpeechRecognition;
    recognition = new SpeechRecognition();
    recognition.continuous = false;
    recognition.interimResults = false;
    recognition.lang = 'en-US';

    recognition.onresult = (event) => {
      const text = event.results[0][0].transcript;
      document.getElementById('userInput').value = text;
      sendMessage();
    };

    recognition.onend = () => {
      isListening = false;
      document.getElementById('micBtn').classList.remove('listening');
    };

    recognition.onerror = () => {
      isListening = false;
      document.getElementById('micBtn').classList.remove('listening');
    };
  }

  function toggleMic() {
    if (!recognition) {
      alert('Speech recognition is not supported in this browser. Please use Chrome or Edge.');
      return;
    }

    if (isListening) {
      recognition.stop();
      return;
    }

    isListening = true;
    document.getElementById('micBtn').classList.add('listening');
    recognition.start();
  }

  // =============== CHAT LOGIC ===============
  function addMessage(text, isUser) {
    const div = document.createElement('div');
    div.className = 'message ' + (isUser ? 'user' : 'ai');
    div.textContent = text;
    document.getElementById('chat').appendChild(div);
    document.getElementById('chat').scrollTop = document.getElementById('chat').scrollHeight;
  }

  // Simple local AI responses (you can later connect to a real API)
  function getAIResponse(userText) {
    const text = userText.toLowerCase();

    if (text.includes('hello') || text.includes('hi') || text.includes('hey')) {
      return "Hello! It's nice to talk with you. How are you feeling today?";
    }
    if (text.includes('how are you')) {
      return "I'm doing well, thank you for asking! How about you?";
    }
    if (text.includes('story') || text.includes('tell me a story')) {
      return "Once upon a time, there was a kind little rabbit who loved helping others. One day the rabbit found a lost bird and helped it find its way home. The bird was so happy that it sang a beautiful song for the rabbit. The end!";
    }
    if (text.includes('math') || text.includes('calculate') || text.includes('plus') || text.includes('minus')) {
      return "I can help with simple math! Tell me the numbers, for example: What is 12 plus 8?";
    }
    if (text.includes('time') || text.includes('what time')) {
      return "The current time is " + new Date().toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'});
    }
    if (text.includes('date') || text.includes('today')) {
      return "Today is " + new Date().toLocaleDateString('en-US', {weekday: 'long', year: 'numeric', month: 'long', day: 'numeric'});
    }
    if (text.includes('joke')) {
      return "Why did the scarecrow win an award? Because he was outstanding in his field!";
    }
    if (text.includes('thank')) {
      return "You're very welcome! I'm always happy to help.";
    }
    if (text.includes('bye') || text.includes('goodbye')) {
      return "Goodbye! Take care and come back anytime you want to talk.";
    }

    // Default friendly reply
    return "That's interesting! Tell me more, or ask me about a story, a joke, the time, or simple math.";
  }

  function sendMessage() {
    const input = document.getElementById('userInput');
    const text = input.value.trim();
    if (!text) return;

    addMessage(text, true);
    input.value = '';

    // Simulate thinking delay
    setTimeout(() => {
      const reply = getAIResponse(text);
      addMessage(reply, false);
      speak(reply);
    }, 600);
  }

  // =============== MODE SWITCHING ===============
  function setMode(mode) {
    document.body.className = mode;
    document.getElementById('modeSelect').value = mode;
  }

  function toggleSettings() {
    document.getElementById('settingsPanel').classList.toggle('open');
  }

  // Speak the welcome message on load
  window.onload = () => {
    setTimeout(() => {
      speak("Hello! I am your friendly AI helper. You can type or press the microphone and talk to me.");
    }, 800);
  };
</script>
</body>
</html>