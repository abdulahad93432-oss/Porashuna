# Porashuna
<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#146c5a">
<title>Porashuna — প্রতিদিনের পড়ার হিসাব</title>
<style>
  * { box-sizing: border-box; margin: 0; }
  body {
    min-height: 100vh;
    font-family: system-ui, "Noto Sans Bengali", sans-serif;
    background: radial-gradient(circle at top left, #e1f3eb, transparent 38%), #f3f7f5;
    color: #1c2b27;
  }
  .screen { display: none; max-width: 520px; margin: 0 auto; padding: 28px 20px; min-height: 100vh; }
  .screen.active { display: block; }
  #splash.active, #login.active, #profile.active {
    display: flex; flex-direction: column; justify-content: center; text-align: center; gap: 18px;
  }
  #splash.active { background: linear-gradient(145deg, #146c5a, #238a6e); color: #fff; }
  #splash h1 { font-size: clamp(2.4rem, 10vw, 3.2rem); }
  #splash p { color: #e0f2e9; font-size: 1.1rem; }
  h1 { font-size: 2rem; letter-spacing: -.03em; }
  h2 { font-size: 1.15rem; margin: 22px 0 10px; }
  p { line-height: 1.65; }
  input, select, button { font: inherit; padding: 13px 14px; border-radius: 12px; border: 1px solid #d5e2dc; width: 100%; }
  input, select { background: #fff; color: #1c2b27; }
  input:focus, select:focus { outline: 3px solid #bde8d7; border-color: #238a6e; }
  button { background: #146c5a; color: #fff; border: 0; cursor: pointer; font-weight: 650; transition: background .18s, transform .18s, box-shadow .18s; }
  button:hover:not(:disabled) { background: #0e594a; transform: translateY(-1px); box-shadow: 0 6px 16px #146c5a30; }
  button:disabled { opacity: .5; cursor: wait; }
  header { display: flex; justify-content: space-between; align-items: center; gap: 10px; }
  header button, .del { width: auto; padding: 8px 13px; background: #e5efea; color: #1c2b27; }
  header button:hover:not(:disabled), .del:hover:not(:disabled) { background: #d7e7df; }
  form { display: grid; gap: 10px; }
  .row { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .card { background: #fff; border: 1px solid #e4ece8; border-radius: 14px; padding: 14px; margin-bottom: 9px; display: flex; justify-content: space-between; gap: 10px; box-shadow: 0 3px 12px #163c2b0a; }
  .card small { color: #5d716b; display: block; margin-top: 3px; }
  .date { margin: 16px 0 8px; font-weight: 700; color: #146c5a; }
  .error { color: #b3261e; font-size: .9rem; }
  .auth-card { width: 100%; padding: 30px 24px; background: #fff; border: 1px solid #e2ece7; border-radius: 24px; box-shadow: 0 18px 50px #173b2b14; }
  .brand-mark { display: grid; place-items: center; width: 58px; height: 58px; margin: 0 auto 8px; border-radius: 18px; background: #e8f5ef; font-size: 1.8rem; }
  .auth-card > p { color: #5d716b; margin: 8px 0 22px; }
  .google-button { display: flex; align-items: center; justify-content: center; gap: 12px; background: #fff; color: #26332e; border: 1px solid #d5e0da; box-shadow: 0 2px 6px #173b2b0c; }
  .google-button:hover:not(:disabled) { background: #f8fbf9; border-color: #b9ccc2; }
  .google-icon { width: 20px; height: 20px; flex: 0 0 20px; }
  .login-note { margin-top: 14px; color: #71817a; font-size: .82rem; }
  @media (max-width: 380px) {
    .auth-card { padding: 26px 18px; }
    .row { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<section id="splash" class="screen active">
  <h1>📚 Porashuna</h1>
  <p>প্রতিদিনের পড়ার হিসাব</p>
</section>

<section id="login" class="screen">
  <div class="auth-card">
    <div class="brand-mark" aria-hidden="true">📚</div>
    <h1>Porashuna</h1>
    <p>আপনার প্রতিদিনের পড়াশোনা গুছিয়ে রাখুন। শুরু করতে Google অ্যাকাউন্ট দিয়ে লগ ইন করুন।</p>
    <button id="googleBtn" class="google-button" type="button">
      <svg class="google-icon" viewBox="0 0 48 48" aria-hidden="true">
        <path fill="#EA4335" d="M24 9.5c3.54 0 6.71 1.22 9.21 3.6l6.85-6.85C35.9 2.38 30.47 0 24 0 14.62 0 6.51 5.38 2.56 13.22l7.98 6.19C12.43 13.72 17.74 9.5 24 9.5z"/>
        <path fill="#4285F4" d="M46.98 24.55c0-1.57-.15-3.09-.38-4.55H24v9.02h12.91c-.58 2.96-2.26 5.48-4.73 7.18l7.63 5.91c4.45-4.1 7.17-10.14 7.17-17.56z"/>
        <path fill="#FBBC05" d="M10.53 28.59A14.4 14.4 0 0 1 9.75 24c0-1.59.27-3.13.76-4.59l-7.98-6.19A23.9 23.9 0 0 0 0 24c0 3.87.93 7.53 2.56 10.78l7.97-6.19z"/>
        <path fill="#34A853" d="M24 48c6.48 0 11.93-2.13 15.9-5.8l-7.63-5.91c-2.12 1.42-4.84 2.26-8.27 2.26-6.26 0-11.57-4.22-13.47-9.91l-7.98 6.19C6.51 42.62 14.62 48 24 48z"/>
      </svg>
      <span>Log in with Google</span>
    </button>
    <p class="login-note">আপনার পড়ার নোট এই অ্যাকাউন্টের সঙ্গে সংরক্ষিত থাকবে।</p>
    <p id="loginError" class="error" role="alert"></p>
  </div>
</section>

<section id="profile" class="screen">
  <h2>আপনার নাম দিয়ে অ্যাকাউন্ট তৈরি করুন</h2>
  <form id="nameForm">
    <input id="nameInput" placeholder="আপনার নাম" maxlength="40" required>
    <button>অ্যাকাউন্ট তৈরি করুন</button>
  </form>
</section>

<section id="home" class="screen">
  <header>
    <strong id="hello"></strong>
    <button id="logoutBtn">Log out</button>
  </header>

  <h2>আজ কী পড়লেন?</h2>
  <form id="entryForm">
    <input id="subject" placeholder="বিষয় (যেমন: গণিত)" maxlength="60" required>
    <input id="source" placeholder="কোথা থেকে (বই / অধ্যায় / ভিডিও)" maxlength="120" required>
    <div class="row">
      <input id="amount" type="number" min="0.5" step="0.5" placeholder="কতটুকু" required>
      <select id="unit">
        <option>পৃষ্ঠা</option>
        <option>অধ্যায়</option>
        <option>প্রশ্ন</option>
        <option>ঘণ্টা</option>
        <option>মিনিট</option>
      </select>
    </div>
    <input id="date" type="date" required>
    <button id="saveBtn">সেভ করুন</button>
  </form>

  <h2>আমার পড়ার খাতা</h2>
  <div id="list"></div>
</section>

<script type="module">
const firebaseConfig = {
  apiKey: "AIzaSyBVcsHctgKY2TVE08e3HqUgs-YI-4w1HHM",
  authDomain: "porashuna.firebaseapp.com",
  projectId: "porashuna",
  storageBucket: "porashuna.firebasestorage.app",
  messagingSenderId: "385474113882",
  appId: "1:385474113882:web:683604bdcfde7ce3764363",
  measurementId: "G-DSDD3ZGJS5"
};

const $ = id => document.getElementById(id);
const show = id => document.querySelectorAll(".screen")
  .forEach(s => s.classList.toggle("active", s.id === id));

const today = () => {
  const d = new Date();
  d.setMinutes(d.getMinutes() - d.getTimezoneOffset());
  return d.toISOString().slice(0, 10);
};

async function firebaseBackend() {
  const base = "https://www.gstatic.com/firebasejs/10.12.2/";
  const [{ initializeApp }, A, F] = await Promise.all([
    import(base + "firebase-app.js"),
    import(base + "firebase-auth.js"),
    import(base + "firebase-firestore.js")
  ]);
  const app = initializeApp(firebaseConfig);
  const auth = A.getAuth(app);
  const db = F.getFirestore(app);
  const entries = uid => F.collection(db, "users", uid, "entries");

  return {
    start(cb) { A.onAuthStateChanged(auth, cb); },
    login: () => A.signInWithPopup(auth, new A.GoogleAuthProvider()),
    logout: () => A.signOut(auth),
    async getName(uid) {
      return (await F.getDoc(F.doc(db, "users", uid))).data()?.name ?? "";
    },
    setName: (uid, name) => F.setDoc(F.doc(db, "users", uid), { name }),
    async list(uid) {
      return (await F.getDocs(entries(uid))).docs.map(d => ({ ...d.data(), id: d.id }));
    },
    add: (uid, entry) => F.addDoc(entries(uid), entry),
    remove: (uid, id) => F.deleteDoc(F.doc(db, "users", uid, "entries", id))
  };
}

let api;
let user;

function el(tag, text, cls) {
  const node = document.createElement(tag);
  if (text) node.textContent = text;
  if (cls) node.className = cls;
  return node;
}

async function render() {
  const items = (await api.list(user.uid))
    .sort((a, b) => b.date.localeCompare(a.date) || b.created - a.created);
  const list = $("list");
  list.replaceChildren();

  if (!items.length) {
    list.append(el("p", "এখনো কিছু লেখা হয়নি।"));
    return;
  }

  let lastDate = "";
  for (const entry of items) {
    if (entry.date !== lastDate) {
      lastDate = entry.date;
      const label = new Date(entry.date + "T00:00").toLocaleDateString("bn-BD", {
        day: "numeric", month: "long", year: "numeric"
      });
      list.append(el("div", label, "date"));
    }

    const card = el("div", "", "card");
    const info = el("div");
    info.append(
      el("strong", entry.subject),
      el("small", entry.source),
      el("small", `${entry.amount} ${entry.unit}`)
    );

    const del = el("button", "মুছুন", "del");
    del.onclick = async () => {
      if (!confirm("এটা মুছে ফেলবেন?")) return;
      try {
        await api.remove(user.uid, entry.id);
        await render();
      } catch (err) {
        alert("মুছতে সমস্যা হয়েছে: " + err.message);
      }
    };

    card.append(info, del);
    list.append(card);
  }
}

async function openHome(name) {
  $("hello").textContent = "স্বাগতম, " + name + " 👋";
  $("date").value = today();
  show("home");
  await render();
}

async function handleUser(currentUser) {
  user = currentUser;
  if (!currentUser) {
    show("login");
    return;
  }

  try {
    const name = await api.getName(currentUser.uid);
    if (name) await openHome(name);
    else show("profile");
  } catch (err) {
    show("login");
    $("loginError").textContent = "ডেটা আনা যায়নি: " + err.message;
  }
}

$("googleBtn").onclick = async () => {
  $("loginError").textContent = "";
  $("googleBtn").disabled = true;
  try {
    await api.login();
  } catch (err) {
    $("loginError").textContent = "Log in হয়নি: " + err.message;
  } finally {
    $("googleBtn").disabled = false;
  }
};

$("logoutBtn").onclick = async () => {
  try {
    await api.logout();
  } catch (err) {
    alert("Log out হয়নি: " + err.message);
  }
};

$("nameForm").onsubmit = async event => {
  event.preventDefault();
  const name = $("nameInput").value.trim();
  if (!name) return;

  try {
    await api.setName(user.uid, name);
    await openHome(name);
  } catch (err) {
    alert("সেভ হয়নি: " + err.message);
  }
};

$("entryForm").onsubmit = async event => {
  event.preventDefault();
  $("saveBtn").disabled = true;

  try {
    await api.add(user.uid, {
      subject: $("subject").value.trim(),
      source: $("source").value.trim(),
      amount: Number($("amount").value),
      unit: $("unit").value,
      date: $("date").value,
      created: Date.now()
    });

    ["subject", "source", "amount"].forEach(id => $(id).value = "");
    await render();
  } catch (err) {
    alert("সেভ হয়নি: " + err.message);
  } finally {
    $("saveBtn").disabled = false;
  }
};

async function startApp() {
  try {
    api = await firebaseBackend();
    api.start(handleUser);
  } catch (err) {
    show("login");
    $("loginError").textContent = "Firebase লোড হয়নি: " + err.message;
  }
}

setTimeout(startApp, 1000);
</script>
</body>
</html>
