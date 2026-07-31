<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Samiti Transaction Ledger</title>
  <style>
    :root {
      --primary: #1a5f7a;
      --secondary: #57c5b6;
      --bg: #f8f9fa;
      --card-bg: #ffffff;
      --text: #2b2b2b;
      --green: #2e7d32;
      --red: #c62828;
    }

    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      margin: 0;
      padding: 20px;
    }

    .container {
      max-width: 800px;
      margin: 0 auto;
    }

    header {
      text-align: center;
      margin-bottom: 20px;
    }

    h1 {
      color: var(--primary);
      margin-bottom: 5px;
    }

    .subtitle {
      color: #666;
      font-size: 0.9em;
    }

    .summary-cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 15px;
      margin-bottom: 25px;
    }

    .card {
      background: var(--card-bg);
      padding: 15px 20px;
      border-radius: 10px;
      box-shadow: 0 4px 6px rgba(0,0,0,0.05);
      text-align: center;
    }

    .card h3 {
      margin: 0;
      font-size: 0.9em;
      color: #555;
    }

    .card p {
      margin: 10px 0 0 0;
      font-size: 1.5em;
      font-weight: bold;
    }

    .card.income p { color: var(--green); }
    .card.expense p { color: var(--red); }
    .card.balance p { color: var(--primary); }

    .admin-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #e9ecef;
      padding: 10px 15px;
      border-radius: 8px;
      margin-bottom: 20px;
    }

    .btn {
      background: var(--primary);
      color: white;
      border: none;
      padding: 8px 16px;
      border-radius: 5px;
      cursor: pointer;
      font-weight: bold;
    }

    .btn:hover {
      opacity: 0.9;
    }

    .btn-danger {
      background: var(--red);
      padding: 4px 8px;
      font-size: 0.8em;
    }

    .form-container {
      background: var(--card-bg);
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 4px 6px rgba(0,0,0,0.05);
      margin-bottom: 25px;
      display: none; /* Hidden by default for non-admins */
    }

    .form-group {
      margin-bottom: 15px;
    }

    label {
      display: block;
      margin-bottom: 5px;
      font-weight: 500;
    }

    input, select {
      width: 100%;
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 5px;
      box-sizing: border-box;
    }

    .table-container {
      background: var(--card-bg);
      border-radius: 10px;
      box-shadow: 0 4px 6px rgba(0,0,0,0.05);
      overflow-x: auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      text-align: left;
    }

    th, td {
      padding: 12px 15px;
      border-bottom: 1px solid #eee;
    }

    th {
      background-color: #f1f3f5;
      color: var(--primary);
    }

    .badge {
      padding: 4px 8px;
      border-radius: 12px;
      font-size: 0.8em;
      font-weight: bold;
    }

    .badge-income { background: #e8f5e9; color: var(--green); }
    .badge-expense { background: #ffebee; color: var(--red); }
  </style>
</head>
<body>

<div class="container">
  <header>
    <h1>Samiti Ledger</h1>
    <p class="subtitle">Transparent Financial Records</p>
  </header>

  <div class="admin-bar">
    <span id="admin-status">View-Only Mode</span>
    <button class="btn" id="admin-toggle-btn" onclick="toggleAdmin()">Admin Login</button>
  </div>

  <div class="summary-cards">
    <div class="card income">
      <h3>Total Income</h3>
      <p id="total-income">₹0</p>
    </div>
    <div class="card expense">
      <h3>Total Expenses</h3>
      <p id="total-expense">₹0</p>
    </div>
    <div class="card balance">
      <h3>Net Balance</h3>
      <p id="net-balance">₹0</p>
    </div>
  </div>

  <!-- Entry Form (Admin Only) -->
  <div class="form-container" id="transaction-form">
    <h3>Add New Transaction</h3>
    <form onsubmit="addTransaction(event)">
      <div class="form-group">
        <label for="desc">Description / Particulars</label>
        <input type="text" id="desc" placeholder="e.g., Member Contribution, Event Expense" required>
      </div>
      <div class="form-group">
        <label for="amount">Amount (₹)</label>
        <input type="number" id="amount" placeholder="0" required min="1">
      </div>
      <div class="form-group">
        <label for="type">Type</label>
        <select id="type">
          <option value="income">Income (+)</option>
          <option value="expense">Expense (-)</option>
        </select>
      </div>
      <button type="submit" class="btn">Add Entry</button>
    </form>
  </div>

  <!-- Ledger Table -->
  <div class="table-container">
    <table>
      <thead>
        <tr>
          <th>Date</th>
          <th>Description</th>
          <th>Type</th>
          <th>Amount</th>
          <th class="admin-col" style="display: none;">Action</th>
        </tr>
      </thead>
      <tbody id="ledger-body">
        <!-- Rows dynamically added -->
      </tbody>
    </table>
  </div>
</div>

<script>
  // DEFAULT PIN FOR ADMIN LOGIN (Change this to your preferred PIN)
  const ADMIN_PIN = "1234"; 
  let isAdmin = false;

  let transactions = JSON.parse(localStorage.getItem('samiti_transactions')) || [];

  function toggleAdmin() {
    if (!isAdmin) {
      const pin = prompt("Enter Admin PIN to Edit:");
      if (pin === ADMIN_PIN) {
        isAdmin = true;
        document.getElementById('admin-status').innerText = "Admin Mode (Unlocked)";
        document.getElementById('admin-toggle-btn').innerText = "Logout";
        document.getElementById('transaction-form').style.display = 'block';
        updateUI();
      } else if (pin !== null) {
        alert("Incorrect PIN!");
      }
    } else {
      isAdmin = false;
      document.getElementById('admin-status').innerText = "View-Only Mode";
      document.getElementById('admin-toggle-btn').innerText = "Admin Login";
      document.getElementById('transaction-form').style.display = 'none';
      updateUI();
    }
  }

  function addTransaction(e) {
    e.preventDefault();
    if (!isAdmin) return;

    const desc = document.getElementById('desc').value;
    const amount = parseFloat(document.getElementById('amount').value);
    const type = document.getElementById('type').value;
    const date = new Date().toLocaleDateString();

    const newTx = { id: Date.now(), date, desc, amount, type };
    transactions.push(newTx);
    
    saveAndUpdate();

    document.getElementById('desc').value = '';
    document.getElementById('amount').value = '';
  }

  function deleteTransaction(id) {
    if (!isAdmin) return;
    if (confirm("Are you sure you want to delete this record?")) {
      transactions = transactions.filter(tx => tx.id !== id);
      saveAndUpdate();
    }
  }

  function saveAndUpdate() {
    localStorage.setItem('samiti_transactions', JSON.stringify(transactions));
    updateUI();
  }

  function updateUI() {
    const tbody = document.getElementById('ledger-body');
    tbody.innerHTML = '';

    let income = 0;
    let expense = 0;

    // Show/Hide Admin column
    const adminCols = document.querySelectorAll('.admin-col');
    adminCols.forEach(col => col.style.display = isAdmin ? 'table-cell' : 'none');

    transactions.forEach(tx => {
      if (tx.type === 'income') income += tx.amount;
      if (tx.type === 'expense') expense += tx.amount;

      const row = document.createElement('tr');
      row.innerHTML = `
        <td>${tx.date}</td>
        <td>${tx.desc}</td>
        <td><span class="badge ${tx.type === 'income' ? 'badge-income' : 'badge-expense'}">${tx.type.toUpperCase()}</span></td>
        <td style="font-weight: bold; color: ${tx.type === 'income' ? 'var(--green)' : 'var(--red)'};">
          ₹${tx.amount.toLocaleString('en-IN')}
        </td>
        ${isAdmin ? `<td class="admin-col"><button class="btn btn-danger" onclick="deleteTransaction(${tx.id})">Delete</button></td>` : ''}
      `;
      tbody.appendChild(row);
    });

    document.getElementById('total-income').innerText = `₹${income.toLocaleString('en-IN')}`;
    document.getElementById('total-expense').innerText = `₹${expense.toLocaleString('en-IN')}`;
    document.getElementById('net-balance').innerText = `₹${(income - expense).toLocaleString('en-IN')}`;
  }

  // Initial Render
  updateUI();
</script>
</body>
</html>
