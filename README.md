
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mahallu | Management Portal</title>

<style>
:root {
  --green:#075b3d;
  --green2:#0c7650;
  --bg:#f5f7f6;
  --text:#202d27;
  --muted:#829087;
  --border:#e9eeeb;
  --white:#fff;
}
*{box-sizing:border-box;margin:0;padding:0}
body{
  font-family:Arial, sans-serif;
  background:var(--bg);
  color:var(--text);
}
.layout{display:flex;min-height:100vh}
.sidebar{
  width:245px;background:#06432f;color:white;
  padding:25px 16px;flex-shrink:0;
}
.brand{padding:5px 10px 30px;border-bottom:1px solid #ffffff20}
.brand h2{font-size:20px;letter-spacing:.3px}
.brand p{font-size:11px;color:#c3d9ce;margin-top:7px}
.menu-title{
  font-size:10px;color:#a4c5b4;
  margin:28px 10px 12px;letter-spacing:1.3px
}
.nav a{
  display:block;text-decoration:none;color:#d6e6de;
  padding:13px 12px;margin:4px 0;border-radius:7px;
  font-size:13px;cursor:pointer
}
.nav a.active,.nav a:hover{background:#ffffff20;color:white}
.main{flex:1;min-width:0}
.topbar{
  background:white;padding:17px 30px;
  display:flex;align-items:center;justify-content:space-between;
  border-bottom:1px solid var(--border)
}
.topbar h3{font-size:16px}
.topbar p{font-size:11px;color:var(--muted);margin-top:4px}
.profile{display:flex;align-items:center;gap:10px;font-size:12px}
.avatar{
  width:36px;height:36px;border-radius:50%;
  background:#e1f0e8;color:var(--green);
  display:grid;place-items:center;font-weight:bold
}
.content{padding:28px 30px;max-width:1400px;margin:auto}
.heading{
  display:flex;justify-content:space-between;
  align-items:center;gap:15px;margin-bottom:25px
}
.heading h1{font-size:24px}
.heading p{font-size:13px;color:var(--muted);margin-top:7px}
.date{font-size:12px;color:var(--muted)}
.stats{
  display:grid;grid-template-columns:repeat(4,1fr);
  gap:16px;margin-bottom:22px
}
.card{
  background:white;border:1px solid var(--border);
  border-radius:10px;padding:20px
}
.card-top{display:flex;justify-content:space-between;align-items:center}
.card-label{font-size:12px;color:#718078}
.card-icon{
  width:37px;height:37px;border-radius:9px;
  background:#eaf5ef;color:var(--green);
  display:grid;place-items:center;font-size:17px
}
.number{font-size:27px;font-weight:700;margin:17px 0 8px}
.note{font-size:11px;color:#849087}
.positive{color:#168253;font-weight:600}
.grid{
  display:grid;grid-template-columns:1.5fr 1fr;
  gap:18px;margin-bottom:20px
}
.panel{
  background:white;border:1px solid var(--border);
  border-radius:10px;padding:21px;min-width:0
}
.panel-head{
  display:flex;justify-content:space-between;
  align-items:center;margin-bottom:20px;gap:10px
}
.panel h3{font-size:15px}
.panel-sub{font-size:11px;color:var(--muted);margin-top:5px}
select{
  border:1px solid var(--border);padding:8px;
  border-radius:6px;color:#53635a;background:white
}
.chart{
  height:180px;display:flex;align-items:end;
  justify-content:space-around;gap:12px;
  border-bottom:1px solid var(--border);
  padding:0 8px
}
.bar-wrap{height:100%;display:flex;flex:1;align-items:center;justify-content:end;flex-direction:column;gap:8px}
.bar{
  width:65%;max-width:42px;border-radius:5px 5px 0 0;
  background:#0c7650;min-height:5px
}
.bar-label{font-size:10px;color:var(--muted);padding-bottom:8px}
.quick-actions{display:grid;grid-template-columns:1fr 1fr;gap:11px}
.action{
  padding:16px 10px;border:1px solid var(--border);
  border-radius:8px;background:#fff;text-align:left;
  color:var(--text);font-size:12px;cursor:pointer
}
.action:hover{border-color:var(--green);background:#f5faf7}
.action span{display:block;color:var(--green);font-size:19px;margin-bottom:9px}
table{width:100%;border-collapse:collapse;min-width:510px}
th{text-align:left;font-size:10px;color:#859188;font-weight:600}
td{font-size:12px;padding:15px 8px;border-top:1px solid var(--border)}
.status{padding:5px 9px;border-radius:20px;font-size:10px}
.paid{background:#e8f5ed;color:#168253}
.pending{background:#fff3df;color:#a76a12}
.table-wrap{overflow-x:auto}
.footer{padding:22px;text-align:center;font-size:11px;color:#9aa49e}
.mobile-menu{display:none}
@media(max-width:950px){
 .stats{grid-template-columns:repeat(2,1fr)}
 .grid{grid-template-columns:1fr}
}
@media(max-width:650px){
 .sidebar{width:65px;padding:20px 7px}
 .brand{padding:5px 3px 25px}
 .brand h2{font-size:11px}
 .brand p,.menu-title,.nav .nav-text{display:none}
 .nav a{text-align:center;padding:14px 3px;font-size:18px}
 .topbar{padding:14px}
 .content{padding:20px 13px}
 .heading{align-items:flex-start;flex-direction:column}
 .heading h1{font-size:21px}
 .stats{gap:10px}
 .card{padding:14px}
 .number{font-size:22px}
 .card-label{font-size:11px}
 .profile .profile-name{display:none}
}
</style>
</head>

<body>
<div class="layout">

<aside class="sidebar">
  <div class="brand">
    <h2>MAHALLU</h2>
    <p>DIGITAL MANAGEMENT PORTAL</p>
  </div>

  <div class="menu-title">MAIN MENU</div>
  <nav class="nav">
    <a class="active">▦ <span class="nav-text"> Dashboard</span></a>
    <a>⌂ <span class="nav-text"> Households</span></a>
    <a>♙ <span class="nav-text"> Members</span></a>
    <a>₹ <span class="nav-text"> Fee Collection</span></a>
    <a>▤ <span class="nav-text"> Payment History</span></a>
  </nav>

  <div class="menu-title">MANAGEMENT</div>
  <nav class="nav">
    <a>◉ <span class="nav-text"> Announcements</span></a>
    <a>▥ <span class="nav-text"> Reports</span></a>
    <a>⚙ <span class="nav-text"> Settings</span></a>
  </nav>
</aside>

<div class="main">
  <header class="topbar">
    <div>
      <h3>Administration Portal</h3>
      <p>Mahallu Management System</p>
    </div>
    <div class="profile">
      <div class="avatar">A</div>
      <div class="profile-name">
        <strong>Administrator</strong>
        <p>Management</p>
      </div>
    </div>
  </header>

  <main class="content">
    <div class="heading">
      <div>
        <h1>Dashboard Overview</h1>
        <p>Monitor your Mahallu activities and administration.</p>
      </div>
      <div class="date" id="today"></div>
    </div>

    <section class="stats">
      <div class="card">
        <div class="card-top">
          <span class="card-label">Total Households</span>
          <div class="card-icon">⌂</div>
        </div>
        <div class="number">250</div>
        <div class="note"><span class="positive">Registered</span> households</div>
      </div>

      <div class="card">
        <div class="card-top">
          <span class="card-label">Total Members</span>
          <div class="card-icon">♙</div>
        </div>
        <div class="number">1,250</div>
        <div class="note">Across all households</div>
      </div>

      <div class="card">
        <div class="card-top">
          <span class="card-label">Monthly Collection</span>
          <div class="card-icon">₹</div>
        </div>
        <div class="number">₹45,000</div>
        <div class="note">Sample collection amount</div>
      </div>

      <div class="card">
        <div class="card-top">
          <span class="card-label">Pending Dues</span>
          <div class="card-icon">◷</div>
        </div>
        <div class="number">₹8,500</div>
        <div class="note">Sample outstanding amount</div>
      </div>
    </section>

    <section class="grid">
      <div class="panel">
        <div class="panel-head">
          <div>
            <h3>Collection Overview</h3>
            <p class="panel-sub">Illustrative monthly collection data</p>
          </div>
          <select><option>Last 6 months</option></select>
        </div>
        <div class="chart">
          <div class="bar-wrap"><div class="bar" style="height:40%"></div><span class="bar-label">Jul</span></div>
          <div class="bar-wrap"><div class="bar" style="height:60%"></div><span class="bar-label">Aug</span></div>
          <div class="bar-wrap"><div class="bar" style="height:48%"></div><span class="bar-label">Sep</span></div>
          <div class="bar-wrap"><div class="bar" style="height:75%"></div><span class="bar-label">Oct</span></div>
          <div class="bar-wrap"><div class="bar" style="height:65%"></div><span class="bar-label">Nov</span></div>
          <div class="bar-wrap"><div class="bar" style="height:90%"></div><span class="bar-label">Dec</span></div>
        </div>
      </div>

      <div class="panel">
        <div class="panel-head">
          <div>
            <h3>Quick Actions</h3>
            <p class="panel-sub">Frequently used operations</p>
          </div>
        </div>
        <div class="quick-actions">
          <button class="action" onclick="alert('Household module will be developed next.')"><span>＋</span>Add Household</button>
          <button class="action" onclick="alert('Member module will be developed next.')"><span>♙</span>Add Member</button>
          <button class="action" onclick="alert('Collection module will be developed next.')"><span>₹</span>Record Payment</button>
          <button class="action" onclick="alert('Announcement module will be developed next.')"><span>◉</span>Announcement</button>
        </div>
      </div>
    </section>

    <section class="panel">
      <div class="panel-head">
        <div>
          <h3>Recent Transactions</h3>
          <p class="panel-sub">Illustrative payment records</p>
        </div>
        <span class="panel-sub">Demo data</span>
      </div>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>HOUSEHOLD</th>
              <th>REFERENCE</th>
              <th>AMOUNT</th>
              <th>DATE</th>
              <th>STATUS</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>Household 001</td>
              <td>PAY-001</td>
              <td>₹500</td>
              <td>10 Dec 2026</td>
              <td><span class="status paid">Paid</span></td>
            </tr>
            <tr>
              <td>Household 002</td>
              <td>PAY-002</td>
              <td>₹500</td>
              <td>09 Dec 2026</td>
              <td><span class="status paid">Paid</span></td>
            </tr>
            <tr>
              <td>Household 003</td>
              <td>PAY-003</td>
              <td>₹500</td>
              <td>08 Dec 2026</td>
              <td><span class="status pending">Pending</span></td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>
  </main>

  <footer>Mahallu Digital Management System · Prototype v1.0</footer>
</div>
</div>

<script>
document.getElementById("today").textContent =
  new Date().toLocaleDateString("en-IN", {
    day:"numeric", month:"long", year:"numeric"
  });
</script>
</body>
</html>
