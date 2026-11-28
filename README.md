<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#0f172a" />
  <title>دومنة الرهن</title>
  <style>
    :root {
      --bg: #0f172a;
      --panel: #1e293b;
      --card: #f8fafc;
      --ink: #0f172a;
      --muted: #94a3b8;
      --accent: #10b981;
      --accent-dark: #059669;
      --border: #334155;
    }

    * {
      box-sizing: border-box;
      user-select: none;
    }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif;
      background: radial-gradient(circle at top, #1e293b, var(--bg));
      color: #f8fafc;
      min-height: 100dvh;
      display: flex;
      flex-direction: column;
    }

    header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 14px 18px;
      background: rgba(15, 23, 42, 0.85);
      border-bottom: 1px solid var(--border);
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 800;
      font-size: 1.15rem;
    }

    .badge {
      font-size: 0.75rem;
      padding: 3px 9px;
      border-radius: 999px;
      background: rgba(16, 185, 129, 0.16);
      color: #6ee7b7;
      border: 1px solid rgba(16, 185, 129, 0.35);
    }

    .hud {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
      font-size: 0.9rem;
    }

    .stat {
      background: var(--panel);
      border: 1px solid var(--border);
      padding: 6px 12px;
      border-radius: 10px;
    }

    .stat strong {
      color: #34d399;
    }

    button {
      font-family: inherit;
      cursor: pointer;
      border: none;
      border-radius: 10px;
      padding: 8px 14px;
      font-weight: 700;
      transition: transform 0.12s ease, opacity 0.15s ease, background 0.15s ease;
    }

    button:active {
      transform: scale(0.97);
    }

    button:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    .btn-primary {
      background: var(--accent);
      color: #06281e;
    }

    .btn-primary:hover:not(:disabled) {
      background: var(--accent-dark);
      color: #ffffff;
    }

    .btn-secondary {
      background: var(--panel);
      color: #f8fafc;
      border: 1px solid var(--border);
    }

    main {
      flex: 1;
      display: grid;
      grid-template-rows: auto 1fr auto;
      gap: 14px;
      padding: 16px;
      max-width: 1040px;
      width: 100%;
      margin: 0 auto;
    }

    .opponent-area {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: rgba(30, 41, 59, 0.7);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 10px 16px;
    }

    .board-area {
      background: rgba(6, 78, 59, 0.28);
      border: 1px solid rgba(16, 185, 129, 0.25);
      border-radius: 18px;
      padding: 18px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 16px;
      min-height: 260px;
    }

    .ends-bar {
      display: flex;
      justify-content: center;
      gap: 16px;
      flex-wrap: wrap;
      font-size: 0.9rem;
      color: #cbd5e1;
    }

    .end-pill {
      background: rgba(15, 23, 42, 0.7);
      border: 1px solid var(--border);
      padding: 6px 14px;
      border-radius: 999px;
    }

    .chain {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: center;
      gap: 8px;
      min-height: 110px;
      padding: 8px;
    }

    .empty-board {
      color: var(--muted);
      font-size: 0.95rem;
      text-align: center;
    }

    .tile {
      background: var(--card);
      color: var(--ink);
      border-radius: 10px;
      box-shadow: 0 6px 14px rgba(0, 0, 0, 0.35);
      border: 2px solid #cbd5e1;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 800;
      font-size: 1.05rem;
      transition: transform 0.14s ease, border-color 0.14s ease, box-shadow 0.14s ease;
    }

    .tile.horizontal {
      width: 68px;
      height: 36px;
      gap: 8px;
    }

    .tile.horizontal .divider {
      width: 2px;
      height: 22px;
      background: #94a3b8;
    }

    .tile.vertical {
      width: 44px;
      height: 78px;
      flex-direction: column;
      gap: 6px;
    }

    .tile.vertical .divider {
      height: 2px;
      width: 26px;
      background: #94a3b8;
    }

    .hand-tile {
      cursor: pointer;
    }

    .hand-tile:hover {
      transform: translateY(-5px);
      border-color: var(--accent);
      box-shadow: 0 10px 20px rgba(16, 185, 129, 0.25);
    }

    .hand-tile.selected {
      transform: translateY(-8px);
      border-color: #f59e0b;
      box-shadow: 0 0 0 3px rgba(245, 158, 11, 0.45);
    }

    .player-area {
      background: rgba(30, 41, 59, 0.85);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 14px 16px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .player-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .hand {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
      min-height: 82px;
    }

    .status-log {
      text-align: center;
      font-size: 0.92rem;
      color: #e2e8f0;
      min-height: 22px;
    }

    @media (max-width: 600px) {
      .tile.horizontal {
        width: 58px;
        height: 32px;
        font-size: 0.95rem;
      }

      .tile.vertical {
        width: 38px;
        height: 68px;
        font-size: 0.95rem;
      }
    }
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <span>دومنة الرهن</span>
      <span class="badge">PWA</span>
    </div>
    <div class="hud">
      <div class="stat">الرهن: <strong id="stakeDisplay">10</strong></div>
      <div class="stat">رصيدك: <strong id="balanceDisplay">100</strong></div>
      <div class="stat">المزامنة: <strong id="syncStatus">جاهز</strong></div>
      <button class="btn-secondary" id="newRoundBtn" type="button">جولة جديدة</button>
    </div>
  </header>

  <main>
    <section class="opponent-area">
      <div>الخصم: <strong id="opponentLabel">الذكاء الاصطناعي</strong></div>
      <div>أحجار الخصم: <strong id="botCount">7</strong></div>
    </section>

    <section class="board-area">
      <div class="ends-bar">
        <span class="end-pill">الطرف الأيسر: <strong id="leftEnd">-</strong></span>
        <span class="end-pill">الطرف الأيمن: <strong id="rightEnd">-</strong></span>
        <span class="end-pill">السحب المتبقي: <strong id="boneyardCount">14</strong></span>
      </div>

      <div class="chain" id="boardChain">
        <div class="empty-board">اختر حجراً من يدك لبدء اللعب على الطاولة</div>
      </div>

      <div class="status-log" id="statusLog">دورك الآن — اختر حجراً مناسباً أو اسحب من الكومة.</div>
    </section>

    <section class="player-area">
      <div class="player-header">
        <div>يدك (<span id="playerCount">7</span> أحجار)</div>
        <div style="display:flex; gap:8px; flex-wrap:wrap;">
          <button class="btn-secondary" id="drawBtn" type="button">سحب حجر</button>
          <button class="btn-primary" id="playLeftBtn" type="button" disabled>وضع يسار</button>
          <button class="btn-primary" id="playRightBtn" type="button" disabled>وضع يمين</button>
        </div>
      </div>
      <div class="hand" id="playerHand"></div>
    </section>
  </main>

  <script>
    // إعدادات مشروع Supabase
    const SUPABASE_URL = "https://zjoiyngvxtbmtcseoftx.supabase.co";
    const SUPABASE_ANON_KEY = "Sb_publishable_c0qRHBf8VwPlTyhzcMyWCQ_6gFzjCkq";

    const STAKE_AMOUNT = 10;
    const INITIAL_BALANCE = 100;

    let state = {
      balance: Number(localStorage.getItem("domino_rahn_balance") ?? INITIAL_BALANCE),
      stake: STAKE_AMOUNT,
      playerHand: [],
      botHand: [],
      boneyard: [],
      board: [],
      leftEnd: null,
      rightEnd: null,
      selectedIndex: null,
      turn: "player",
      gameOver: false,
      passesInRow: 0
    };

    const el = {
      stakeDisplay: document.getElementById("stakeDisplay"),
      balanceDisplay: document.getElementById("balanceDisplay"),
      syncStatus: document.getElementById("syncStatus"),
      opponentLabel: document.getElementById("opponentLabel"),
      botCount: document.getElementById("botCount"),
      playerCount: document.getElementById("playerCount"),
      boneyardCount: document.getElementById("boneyardCount"),
      leftEnd: document.getElementById("leftEnd"),
      rightEnd: document.getElementById("rightEnd"),
      boardChain: document.getElementById("boardChain"),
      playerHand: document.getElementById("playerHand"),
      statusLog: document.getElementById("statusLog"),
      drawBtn: document.getElementById("drawBtn"),
      playLeftBtn: document.getElementById("playLeftBtn"),
      playRightBtn: document.getElementById("playRightBtn"),
      newRoundBtn: document.getElementById("newRoundBtn")
    };

    function createSet() {
      const tiles = [];
      for (let a = 0; a <= 6; a++) {
        for (let b = a; b <= 6; b++) {
          tiles.push({ a, b });
        }
      }
      for (let i = tiles.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [tiles[i], tiles[j]] = [tiles[j], tiles[i]];
      }
      return tiles;
    }

    function saveBalance() {
      localStorage.setItem("domino_rahn_balance", String(state.balance));
    }

    async function syncScoreToSupabase(outcome) {
      if (!SUPABASE_ANON_KEY || SUPABASE_ANON_KEY === "ضع_مفتاح_ANON_هنا") {
        el.syncStatus.textContent = "محلي";
        return;
      }
      try {
        el.syncStatus.textContent = "جاري الحفظ...";
        const res = await fetch(`${SUPABASE_URL}/rest/v1/matches`, {
          method: "POST",
          headers: {
            "Content-Type": "application/json",
            "apikey": SUPABASE_ANON_KEY,
            "Authorization": `Bearer ${SUPABASE_ANON_KEY}`,
            "Prefer": "return=minimal"
          },
          body: JSON.stringify({
            outcome,
            stake: state.stake,
            balance: state.balance,
            played_at: new Date().toISOString()
          })
        });
        el.syncStatus.textContent = res.ok ? "متزامن" : "تنبيه";
      } catch {
        el.syncStatus.textContent = "بلا اتصال";
      }
    }

    function startRound() {
      if (state.balance < state.stake) {
        state.balance = INITIAL_BALANCE;
        saveBalance();
      }
      const deck = createSet();
      state.playerHand = deck.splice(0, 7);
      state.botHand = deck.splice(0, 7);
      state.boneyard = deck;
      state.board = [];
      state.leftEnd = null;
      state.rightEnd = null;
      state.selectedIndex = null;
      state.turn = "player";
      state.gameOver = false;
      state.passesInRow = 0;

      setLog(`بدأت الجولة برهن (${state.stake}). اختر حجراً لوضعه على الطاولة.`);
      render();
    }

    function setLog(msg) {
      el.statusLog.textContent = msg;
    }

    function canPlayOnSide(tile, side) {
      if (state.board.length === 0) return true;
      if (side === "left") return tile.a === state.leftEnd || tile.b === state.leftEnd;
      if (side === "right") return tile.a === state.rightEnd || tile.b === state.rightEnd;
      return false;
    }

    function placeTile(hand, index, side) {
      const tile = hand[index];
      if (!tile) return false;

      if (state.board.length === 0) {
        state.board.push({ a: tile.a, b: tile.b });
        state.leftEnd = tile.a;
        state.rightEnd = tile.b;
        hand.splice(index, 1);
        state.passesInRow = 0;
        return true;
      }

      if (side === "left") {
        if (tile.b === state.leftEnd) {
          state.board.unshift({ a: tile.a, b: tile.b });
          state.leftEnd = tile.a;
        } else if (tile.a === state.leftEnd) {
          state.board.unshift({ a: tile.b, b: tile.a });
          state.leftEnd = tile.b;
        } else {
          return false;
        }
        hand.splice(index, 1);
        state.passesInRow = 0;
        return true;
      }

      if (side === "right") {
        if (tile.a === state.rightEnd) {
          state.board.push({ a: tile.a, b: tile.b });
          state.rightEnd = tile.b;
        } else if (tile.b === state.rightEnd) {
          state.board.push({ a: tile.b, b: tile.a });
          state.rightEnd = tile.a;
        } else {
          return false;
        }
        hand.splice(index, 1);
        state.passesInRow = 0;
        return true;
      }

      return false;
    }

    function handPips(hand) {
      return hand.reduce((sum, t) => sum + t.a + t.b, 0);
    }

    function finishGame(winner, reason) {
      state.gameOver = true;
      state.selectedIndex = null;
      if (winner === "player") {
        state.balance += state.stake;
        saveBalance();
        setLog(`${reason} — ربحت الرهن (+${state.stake})!`);
        syncScoreToSupabase("win");
      } else if (winner === "bot") {
        state.balance = Math.max(0, state.balance - state.stake);
        saveBalance();
        setLog(`${reason} — خسر الخصم أو كسب الرهن (-${state.stake}).`);
        syncScoreToSupabase("loss");
      } else {
        setLog(`${reason} — تعادل، لم يتغير الرصيد.`);
        syncScoreToSupabase("draw");
      }
      render();
    }

    function checkRoundEnd() {
      if (state.playerHand.length === 0) {
        finishGame("player", "أنهيت جميع أحجارك");
        return true;
      }
      if (state.botHand.length === 0) {
        finishGame("bot", "الخصم أنهى جميع أحجاره");
        return true;
      }
      if (state.passesInRow >= 2 && state.boneyard.length === 0) {
        const pSum = handPips(state.playerHand);
        const bSum = handPips(state.botHand);
        if (pSum < bSum) {
          finishGame("player", `الطاولة مغلقة ومجموع نقاطك (${pSum}) أقل من الخصم (${bSum})`);
        } else if (bSum < pSum) {
          finishGame("bot", `الطاولة مغلقة ومجموع نقاط الخصم (${bSum}) أقل من نقاطك (${pSum})`);
        } else {
          finishGame("draw", `الطاولة مغلقة وتعادل المجموع (${pSum})`);
        }
        return true;
      }
      return false;
    }

    function botTurn() {
      if (state.gameOver) return;
      render();

      setTimeout(() => {
        if (state.gameOver) return;

        let moved = false;
        for (let i = 0; i < state.botHand.length; i++) {
          const tile = state.botHand[i];
          if (canPlayOnSide(tile, "right")) {
            placeTile(state.botHand, i, "right");
            moved = true;
            setLog(`الخصم وضع [${tile.a}|${tile.b}] على اليمين.`);
            break;
          }
          if (canPlayOnSide(tile, "left")) {
            placeTile(state.botHand, i, "left");
            moved = true;
            setLog(`الخصم وضع [${tile.a}|${tile.b}] على اليسار.`);
            break;
          }
        }

        while (!moved && state.boneyard.length > 0) {
          const drawn = state.boneyard.pop();
          state.botHand.push(drawn);
          if (canPlayOnSide(drawn, "right")) {
            placeTile(state.botHand, state.botHand.length - 1, "right");
            moved = true;
            setLog(`الخصم سحب ولعب [${drawn.a}|${drawn.b}] على اليمين.`);
            break;
          }
          if (canPlayOnSide(drawn, "left")) {
            placeTile(state.botHand, state.botHand.length - 1, "left");
            moved = true;
            setLog(`الخصم سحب ولعب [${drawn.a}|${drawn.b}] على اليسار.`);
            break;
          }
        }

        if (!moved) {
          state.passesInRow += 1;
          setLog("الخصم مرّر الدور.");
        }

        if (checkRoundEnd()) return;

        state.turn = "player";
        render();
      }, 550);
    }

    function renderTileElement(tile, orientation = "horizontal", extraClasses = "") {
      const div = document.createElement("div");
      div.className = `tile ${orientation} ${extraClasses}`.trim();
      const s1 = document.createElement("span");
      s1.textContent = tile.a;
      const line = document.createElement("div");
      line.className = "divider";
      const s2 = document.createElement("span");
      s2.textContent = tile.b;
      div.append(s1, line, s2);
      return div;
    }

    function render() {
      el.stakeDisplay.textContent = state.stake;
      el.balanceDisplay.textContent = state.balance;
      el.botCount.textContent = state.botHand.length;
      el.playerCount.textContent = state.playerHand.length;
      el.boneyardCount.textContent = state.boneyard.length;
      el.leftEnd.textContent = state.leftEnd === null ? "-" : state.leftEnd;
      el.rightEnd.textContent = state.rightEnd === null ? "-" : state.rightEnd;

      el.boardChain.innerHTML = "";
      if (state.board.length === 0) {
        const empty = document.createElement("div");
        empty.className = "empty-board";
        empty.textContent = "اختر حجراً من يدك لبدء اللعب على الطاولة";
        el.boardChain.appendChild(empty);
      } else {
        state.board.forEach((t) => {
          el.boardChain.appendChild(renderTileElement(t, "horizontal"));
        });
      }

      el.playerHand.innerHTML = "";
      state.playerHand.forEach((tile, idx) => {
        const isSelected = state.selectedIndex === idx;
        const card = renderTileElement(tile, "vertical", `hand-tile ${isSelected ? "selected" : ""}`);
        card.addEventListener("click", () => {
          if (state.turn !== "player" || state.gameOver) return;
          state.selectedIndex = state.selectedIndex === idx ? null : idx;
          render();
        });
        el.playerHand.appendChild(card);
      });

      const isPlayerTurn = state.turn === "player" && !state.gameOver;
      const selectedTile = state.selectedIndex !== null ? state.playerHand[state.selectedIndex] : null;

      el.playLeftBtn.disabled = !isPlayerTurn || !selectedTile || !canPlayOnSide(selectedTile, "left");
      el.playRightBtn.disabled = !isPlayerTurn || !selectedTile || !canPlayOnSide(selectedTile, "right");
      el.drawBtn.disabled = !isPlayerTurn;
      el.drawBtn.textContent = state.boneyard.length > 0 ? "سحب حجر" : "تمرير الدور";
    }

    el.playLeftBtn.addEventListener("click", () => {
      if (state.selectedIndex === null) return;
      const tile = state.playerHand[state.selectedIndex];
      if (!placeTile(state.playerHand, state.selectedIndex, "left")) return;
      state.selectedIndex = null;
      setLog(`وضعت [${tile.a}|${tile.b}] على الطرف الأيسر.`);
      if (checkRoundEnd()) return;
      state.turn = "bot";
      botTurn();
    });

    el.playRightBtn.addEventListener("click", () => {
      if (state.selectedIndex === null) return;
      const tile = state.playerHand[state.selectedIndex];
      if (!placeTile(state.playerHand, state.selectedIndex, "right")) return;
      state.selectedIndex = null;
      setLog(`وضعت [${tile.a}|${tile.b}] على الطرف الأيمن.`);
      if (checkRoundEnd()) return;
      state.turn = "bot";
      botTurn();
    });

    el.drawBtn.addEventListener("click", () => {
      if (state.turn !== "player" || state.gameOver) return;
      if (state.boneyard.length > 0) {
        const drawn = state.boneyard.pop();
        state.playerHand.push(drawn);
        setLog(`سحبت الحجر [${drawn.a}|${drawn.b}].`);
        render();
      } else {
        state.passesInRow += 1;
        setLog("مرّرت الدور لعدم وجود أحجار في الكومة.");
        if (checkRoundEnd()) return;
        state.turn = "bot";
        botTurn();
      }
    });

    el.newRoundBtn.addEventListener("click", startRound);

    startRound();
  </script>
</body>
</html>
