var room = HBInit({
  token: "thr1.AAAAAGlr6HzDF-ADfhNP_w.2XmvETzPtpU",
  roomName: "🟣⚪🦁DEP.CONCEPCIÓN SALA PRIV🦁⚪🟣",
  maxPlayers: 20,
  password: "DEPCONCE#2026",
  public: true,
  noPlayer: true
});

room.setDefaultStadium("Big");
room.setScoreLimit(1);
room.setTimeLimit(7);

// ================= AUTO ADMIN =================
function updateAdmins() { 
  var players = room.getPlayerList();
  if (players.length == 0) return;
  if (players.some(function(p){ return p.admin; })) return;
  room.setPlayerAdmin(players[0].id, true);
}

// ================= TRACK GOLES =================
var lastPlayerTouched = null;

room.onPlayerBallKick = function(player) {
  lastPlayerTouched = player;
};

// ================= TIEMPO =================
function getGameTimeSec() {
  var scores = room.getScores();
  if (!scores) return 0;
  return Math.floor(scores.time);
}

function getGameTimeStr() {
  var t = getGameTimeSec();
  var m = Math.floor(t / 60);
  var s = t % 60;
  if (s < 10) s = "0" + s;
  return m + ":" + s;
}

// ================= MENSAJES POR MINUTO =================
var lastAnnouncedMinute = -1;

room.onGameTick = function() {
  var t = getGameTimeSec();
  var min = Math.floor(t / 60);

  if (min === lastAnnouncedMinute) return;
  lastAnnouncedMinute = min;

  if (min > 0 && min <= 10) {

    // Impares
    if (min % 2 === 1) {
      room.sendAnnouncement("🟣⚪🦁DALE LILA🦁⚪🟣", null, 0xFFFFFF, "bold", 2);
    }
    // Pares
    else {
      room.sendAnnouncement("🦁🟣QUERIDO CONCE🟣🦁", null, 0xFFFFFF, "bold", 2);
    }
  }
};

// ================= GOL =================
room.onTeamGoal = function(team) {
  if (lastPlayerTouched) {
    room.sendAnnouncement(
      "⚽ ¡GOL! de " + lastPlayerTouched.name + " al minuto " + getGameTimeStr(),
      null,
      0xFFD700,
      "bold",
      2
    );
  }
};

// ================= JOIN =================
room.onPlayerJoin = function(player) {
  room.sendAnnouncement(
    "⚪🟣🦁 Bienvenido al host de los lilas 🦁🟣⚪",
    player.id,
    0xFFFFFF,
    "bold",
    2
  );
  updateAdmins();
};

// ================= CHAT =================
room.onPlayerChat = function(player, message) {

  // ===== CLAVE ADMIN =====
  if (message === "!DEPCONCEADMIN21") {
    room.setPlayerAdmin(player.id, true);
    room.sendAnnouncement("✅ Ahora eres admin", player.id, 0x00FF00, "bold", 1);
    return false;
  }

  if (message.charAt(0) !== "!") return true;

  var args = message.substr(1).split(" ");
  var cmd = args[0].toLowerCase();

  // !bb
  if (cmd === "bb") {
    room.kickPlayer(player.id, "nos vemos ✋", false);
    return false;
  }

  // !memide
  if (cmd === "memide") {
    var cm = Math.floor(Math.random() * 23) + 1; // 1 a 23
    room.sendAnnouncement(
      "📏 A " + player.name + " le mide " + cm + "cm 🍌",
      null,
      0xFFD700,
      "bold",
      2
    );
    return false;
  }

  // !help
  if (cmd === "help") {
    room.sendAnnouncement(
      "Comandos: !help:ve todos los comandos | !bb:usando el comando sales de la sala | !memide:cuanto te mide la tula qqq",
      player.id,
      0xFFFFFF,
      "bold",
      1
    );
    return false;
  }

  return true;
};
