# <!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>진해뉴스타피싱 실시간예약</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 10px; background: #f8f9fa; }
    h1 { color: #1b365d; text-align: center; }

    .container { display: flex; flex-direction: column; gap: 20px; }

    .form-container, .board-container, .admin-container {
      border-radius: 10px;
      padding: 20px;
      background: #fff;
      border-left: 5px solid #1b365d;
      border-right: 5px solid #d9534f;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }

    .reservation-note { margin-top: 10px; font-size: 14px; color: red; }
    .admin-info { margin-top: 10px; font-size: 14px; color: #555; }

    .date-box { border: 1px solid #ddd; padding: 10px; border-radius: 8px; margin-bottom: 10px; }
    .full { color: red; font-weight: bold; }
    .reservation-list { display: flex; gap: 10px; flex-wrap: wrap; margin-top: 10px; }
    .reservation-item { padding: 5px 10px; border: 1px solid #bbb; border-radius: 5px; text-align: center; }

    button { padding: 8px 12px; cursor: pointer; margin-top: 5px; border: none; border-radius: 5px; background: #1b365d; color: white; }
    button:hover { background: #162a46; }
    input[type="text"], input[type="date"], input[type="number"], input[type="password"] { width: 100%; padding: 10px; margin: 8px 0; border-radius: 5px; border: 1px solid #ccc; }

    @media (min-width: 768px) {
      .container { flex-direction: row; }
      .form-container { flex: 1; }
      .board-container { flex: 2; }
    }
  </style>
</head>
<body>
  <h1>진해뉴스타피싱 예약 시스템</h1>
  <div class="container">
    <div class="form-container">
      <h2>예약 신청</h2>
      <form id="reservationForm">
        <label>이름: <input type="text" id="name" required></label><br>
        <label>전화번호: <input type="text" id="phone" required></label><br>
        <label>날짜: <input type="date" id="date" required></label><br>
        <label>인원수: <input type="number" id="seats" min="1" max="8" required></label><br>
        <button type="submit">예약하기</button>
        <div class="reservation-note">
          취소는 유선으로 취소가능합니다.<br>
          당일 예약취소 환불처리불가.<br>
          예약문의 010 7472 1141
        </div>
      </form>

      <div class="admin-container">
        <h2>관리자 모드</h2>
        <label>비밀번호: <input type="password" id="adminPassword"></label><br>
        <button onclick="checkAdmin()">로그인</button>
      </div>
    </div>

    <div class="board-container">
      <h2>예약 현황판</h2>
      <div id="reservationBoard"></div>
    </div>
  </div>

  <script>
    const MAX_SEATS = 16;
    const ADMIN_PASSWORD = "9517";

    let reservations = JSON.parse(localStorage.getItem("reservations")) || {};
    let adminMode = false;

    document.getElementById("reservationForm").addEventListener("submit", function(e) {
      e.preventDefault();
      const name = document.getElementById("name").value.trim();
      const phone = document.getElementById("phone").value.trim();
      const date = document.getElementById("date").value;
      const seats = parseInt(document.getElementById("seats").value);

      if (!date || !name || !phone) return;
      const today = new Date().toISOString().split("T")[0];
      if (date < today) { alert("지난 날짜는 예약할 수 없습니다."); return; }

      if (!reservations[date]) reservations[date] = [];
      const reservedSeats = reservations[date].reduce((sum, r) => sum + r.seats, 0);
      if (reservedSeats + seats > MAX_SEATS) { alert("해당 날짜는 예약 마감되었습니다."); return; }

      reservations[date].push({ name, phone, seats });
      localStorage.setItem("reservations", JSON.stringify(reservations));
      renderBoard();
      this.reset();
    });

    function checkAdmin() {
      const pw = document.getElementById("adminPassword").value;
      if (pw === ADMIN_PASSWORD) {
        adminMode = true;
        alert("관리자 모드 활성화됨");
        renderBoard();
      } else {
        alert("비밀번호가 틀렸습니다.");
      }
    }

    function renderBoard() {
      cleanOldReservations();
      const board = document.getElementById("reservationBoard");
      board.innerHTML = "";

      const sortedDates = Object.keys(reservations).sort();
      sortedDates.forEach(date => {
        const reservedSeats = reservations[date].reduce((sum, r) => sum + r.seats, 0);
        const remaining = MAX_SEATS - reservedSeats;
        const dateBox = document.createElement("div");
        dateBox.className = "date-box";
        dateBox.innerHTML = `<strong>${date}</strong> - 남은좌석: ${remaining <= 0 ? '<span class="full">예약마감</span>' : remaining}`;

        const listDiv = document.createElement("div");
        listDiv.className = "reservation-list";

        reservations[date].forEach((r, index) => {
          const item = document.createElement("div");
          item.className = "reservation-item";

          let displayName = r.name;
          if (!adminMode && r.name.length === 3) {
            displayName = displayName[0] + '*' + displayName[2];
          } else if (!adminMode) {
            displayName = '*'.repeat(displayName.length);
          }

          item.textContent = adminMode ? `${r.name} (${r.seats}명) | ${r.phone}` : `${displayName} (${r.seats}명)`;

          if (adminMode) {
            const editBtn = document.createElement("button");
            editBtn.textContent = "수정";
            editBtn.onclick = () => {
              if (prompt("관리자 비밀번호를 입력하세요") === ADMIN_PASSWORD) {
                document.getElementById("name").value = r.name;
                document.getElementById("phone").value = r.phone;
                document.getElementById("date").value = date;
                document.getElementById("seats").value = r.seats;
                reservations[date].splice(index, 1);
                if (reservations[date].length === 0) delete reservations[date];
                localStorage.setItem("reservations", JSON.stringify(reservations));
                renderBoard();
              } else alert("비밀번호가 틀렸습니다.");
            };

            const delBtn = document.createElement("button");
            delBtn.textContent = "삭제";
            delBtn.onclick = () => {
              if (prompt("관리자 비밀번호를 입력하세요") === ADMIN_PASSWORD) {
                reservations[date].splice(index, 1);
                if (reservations[date].length === 0) delete reservations[date];
                localStorage.setItem("reservations", JSON.stringify(reservations));
                renderBoard();
              } else alert("비밀번호가 틀렸습니다.");
            };

            item.appendChild(editBtn);
            item.appendChild(delBtn);
          }
          listDiv.appendChild(item);
        });
        dateBox.appendChild(listDiv);
        board.appendChild(dateBox);
      });
    }

    function cleanOldReservations() {
      const today = new Date().toISOString().split("T")[0];
      Object.keys(reservations).forEach(date => { if (date < today) delete reservations[date]; });
      localStorage.setItem("reservations", JSON.stringify(reservations));
    }

    window.onload = () => renderBoard();
  </script>
</body>
</html>
