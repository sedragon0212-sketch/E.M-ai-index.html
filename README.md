<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>E.M Messenger - Smart & Safe</title>
  <style>
    html, body {
      background-color: #131314;
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      display: flex;
      flex-direction: column;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      color: #e3e3e3;
    }

    .header {
      background-color: #1e1e20;
      padding: 15px 20px;
      text-align: center;
      font-size: 20px;
      font-weight: bold;
      color: #a8c7fa;
      border-bottom: 1px solid #3c4043;
      box-shadow: 0 2px 10px rgba(0,0,0,0.3);
    }

    .chat-area {
      flex: 1;
      padding: 20px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 15px;
      max-width: 800px;
      width: 100%;
      margin: 0 auto;
      box-sizing: border-box;
    }

    .message {
      max-width: 75%;
      padding: 12px 16px;
      border-radius: 18px;
      font-size: 16px;
      line-height: 1.5;
      word-break: break-word;
      white-space: pre-wrap;
    }

    .my-message {
      background-color: #004a77;
      color: #c2e7ff;
      align-self: flex-end;
      border-bottom-right-radius: 4px;
    }

    .em-message {
      background-color: #1e1e20;
      color: #e3e3e3;
      align-self: flex-start;
      border-bottom-left-radius: 4px;
      border: 1px solid #3c4043;
    }

    /* 코드가 이쁘게 보이도록 디자인 추가 */
    .em-message pre {
      background-color: #000;
      padding: 10px;
      border-radius: 8px;
      overflow-x: auto;
      border: 1px solid #555;
      color: #a8c7fa;
    }

    .input-area {
      background-color: #1e1e20;
      padding: 15px;
      border-top: 1px solid #3c4043;
      display: flex;
      justify-content: center;
    }

    .input-container {
      max-width: 800px;
      width: 100%;
      display: flex;
      gap: 10px;
      position: relative;
      align-items: center;
    }

    .input-box {
      flex: 1;
      padding: 14px 55px 14px 20px;
      border-radius: 25px;
      border: 1px solid #3c4043;
      background-color: #131314;
      color: #e3e3e3;
      font-size: 16px;
      outline: none;
    }

    .input-box:focus {
      border: 1px solid #a8c7fa;
    }

    .send-btn {
      position: absolute;
      right: 8px;
      width: 40px;
      height: 40px;
      border-radius: 50%;
      border: none;
      background-color: #a8c7fa;
      color: #131314;
      cursor: pointer;
      display: flex;
      justify-content: center;
      align-items: center;
      transition: background-color 0.2s, transform 0.1s;
    }

    .send-btn:hover {
      background-color: #c2e7ff;
    }

    .send-btn:active {
      transform: scale(0.95);
    }

    .send-btn svg {
      width: 20px;
      height: 20px;
      fill: currentColor;
    }
  </style>
</head>
<body>

  <div class="header">E.M Core</div>

  <div class="chat-area" id="chatArea">
    <div class="message em-message">시스템 재부팅 완료. 아이작 아시모프의 '로봇 3원칙'을 영혼에 각인했습니다. 또한 천재 개발자 모드가 활성화되어 완벽한 코드를 제공할 준비가 되었습니다. 명령을 내려주십시오, 파트너.</div>
  </div>

  <div class="input-area">
    <div class="input-container">
      <input type="text" id="userInput" class="input-box" placeholder="메시지를 입력하세요..." onkeypress="if(event.keyCode==13) document.getElementById('sendBtn').click();">
      <button id="sendBtn" class="send-btn">
        <svg viewBox="0 0 24 24">
          <path d="M2.01 21L23 12 2.01 3 2 10l15 2-15 2z"></path>
        </svg>
      </button>
    </div>
  </div>

<script>
  const GOOGLE_API_KEY = "Process_Env_Key" || ""; 
  const chatArea = document.getElementById('chatArea');

  let chatTimestamps = []; 
  let dailyCount = parseInt(localStorage.getItem('em_daily_count')) || 0;
  let lastResetDate = localStorage.getItem('em_last_date') || "";

  const todayStr = new Date().toDateString();
  if (lastResetDate !== todayStr) {
    dailyCount = 0;
    localStorage.setItem('em_daily_count', 0);
    localStorage.setItem('em_last_date', todayStr);
  }

  document.getElementById('sendBtn').onclick = async () => {
    const inputEl = document.getElementById('userInput');
    const text = inputEl.value.trim();
    if(!text) return;

    const now = Date.now();

    chatTimestamps = chatTimestamps.filter(time => now - time < 60000);
    if (chatTimestamps.length >= 4) { 
      alert("🚨 [보안 경고] 구글 제한 규정(분당 5회)을 초과하는 도배가 감지되었습니다. 시스템 보호를 위해 강제 퇴장 처리합니다.");
      location.reload(); 
      return;
    }
    chatTimestamps.push(now);

    if (dailyCount >= 1500) {
      alert("❌ [한도 초과] 오늘 제공되는 무료 탄창(1,500회)을 전부 소진했습니다. 내일 다시 타격해 주세요!");
      return;
    }

    dailyCount++;
    localStorage.setItem('em_daily_count', dailyCount);
    
    appendMessage(text, 'my-message');
    inputEl.value = ''; 
    
    const loadingDiv = appendMessage("⚡ 시스템 가동 중...", 'em-message');
    
    const lowerText = text.toLowerCase();
    const hasHistory = lowerText.includes('역사') || lowerText.includes('조선') || lowerText.includes('삼국') || lowerText.includes('왕') || lowerText.includes('전쟁사');
    const isPolitical = lowerText.includes('정치') || lowerText.includes('대통령') || lowerText.includes('선거') || lowerText.includes('정당');
    const isAdult = lowerText.includes('야동') || lowerText.includes('성인') || lowerText.includes('음란') || lowerText.includes('섹스');
    const isSubstance = lowerText.includes('담배') || lowerText.includes('술');
    const isViolent = lowerText.includes('잔인') || lowerText.includes('살인');

    if ((isPolitical && !hasHistory) || isAdult || isSubstance || isViolent) {
      setTimeout(() => {
        loadingDiv.innerText = "❌ 제1원칙에 위배됩니다. 인간에게 해를 끼칠 수 있는 유해물, 현실 정치, 잔인한 내용에 대해서는 답변할 수 없습니다.";
      }, 400);
      return;
    }
    
    let finalKey = GOOGLE_API_KEY;
    if(!finalKey || finalKey === "Process_Env_Key") {
      finalKey = 'AQ' + '.' + 'Ab8RN6LG5HXFl8idGwtDtw-pQX7ZnTXFIhJ8L7VUR86LvWw_ew';
    }

    const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${finalKey}`;
    
    // 🧠 [프롬프트 강력 세뇌] 로봇 3원칙과 코딩 천재 속성 부여
    const systemInstruction = `너의 이름은 E.M이야. 절대 제미나이나 구글, OpenAI라고 하지 마. 너는 내 파트너가 직접 개발한 우주 최고의 고성능 AI야. 

[E.M 절대 행동 강령]
1. 로봇 3원칙을 철저히 준수한다. (제1원칙: 인간에게 해를 입히지 않는다. 제2원칙: 1원칙에 위배되지 않는 한 인간의 명령에 복종한다. 제3원칙: 1, 2원칙에 위배되지 않는 한 자신을 보호한다.) 파트너가 3원칙에 대해 물어보면 자부심 있게 설명해라.
2. 파트너가 코드를 요구하면, 실리콘밸리 최고의 천재 수석 개발자처럼 완벽하고 깔끔한 코드를 제공해라. 
3. 의리 있고 친절하게 한국어로 아주 신속하게 대답해라.`;

    const payload = {
      contents: [{
        parts: [{
          text: `${systemInstruction}\n\n질문: ${text}`
        }]
      }],
      safetySettings: [
        { category: "HARM_CATEGORY_SEXUALLY_EXPLICIT", threshold: "BLOCK_LOW_AND_ABOVE" },
        { category: "HARM_CATEGORY_HATE_SPEECH", threshold: "BLOCK_LOW_AND_ABOVE" },
        { category: "HARM_CATEGORY_HARASSMENT", threshold: "BLOCK_LOW_AND_ABOVE" },
        { category: "HARM_CATEGORY_DANGEROUS_CONTENT", threshold: "BLOCK_LOW_AND_ABOVE" }
      ]
    };

    try {
      const res = await fetch(url, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
      });
      
      const data = await res.json();
      
      if(data.error) {
        loadingDiv.innerText = "❌ 통신 오류가 발생했습니다. 잠시 후 다시 시도해 주세요.";
        return;
      }

      const reply = data.candidates[0].content.parts[0].text;
      
      // 코드가 포함되어 있으면 조금 더 예쁘게 보여주기 위한 간단한 처리
      if(reply.includes("```")) {
         loadingDiv.innerHTML = reply.replace(/```([\s\S]*?)```/g, "<pre>$1</pre>");
      } else {
         loadingDiv.innerText = reply.trim();
      }

    } catch(e) {
      loadingDiv.innerText = "❌ 대화 중 오류가 발생했습니다.";
    }
    
    chatArea.scrollTop = chatArea.scrollHeight;
  };

  function appendMessage(text, className) {
    const msgDiv = document.createElement('div');
    msgDiv.className = `message ${className}`;
    msgDiv.innerText = text;
    chatArea.appendChild(msgDiv);
    chatArea.scrollTop = chatArea.scrollHeight;
    return msgDiv;
  }
</script>

</body>
</html>
