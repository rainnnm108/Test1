<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>OT Assistant Manpower & Time Slot Allocator</title>
<style>
  :root {
    --primary: #0f766e;
    --primary-light: #ccfbf1;
    --primary-dark: #115e59;
    --bg: #f8fafc;
    --card: #ffffff;
    --text: #1e293b;
    --muted: #64748b;
    --border: #e2e8f0;
    --accent: #0284c7;
  }
  * { box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
  body { margin: 0; padding: 16px; background: var(--bg); color: var(--text); line-height: 1.5; }
  .container { max-width: 900px; margin: 0 auto; }
  header { margin-bottom: 20px; }
  h1 { font-size: 1.4rem; margin: 0 0 4px 0; color: var(--primary-dark); }
  p.subtitle { margin: 0; font-size: 0.9rem; color: var(--muted); }
  
  .grid { display: grid; grid-template-columns: 1fr; gap: 16px; }
  @media (min-width: 768px) { .grid { grid-template-columns: 1fr 1fr; } }
  
  .card { background: var(--card); border: 1px solid var(--border); border-radius: 12px; padding: 16px; box-shadow: 0 1px 3px rgba(0,0,0,0.04); }
  .card h2 { font-size: 1.05rem; margin: 0 0 12px 0; display: flex; justify-content: space-between; align-items: center; }
  
  .row { display: flex; gap: 8px; margin-bottom: 10px; align-items: center; }
  input[type="text"], input[type="time"], input[type="number"], select {
    padding: 8px 10px; border: 1px solid var(--border); border-radius: 8px; font-size: 0.9rem; width: 100%;
  }
  input[type="time"] { width: auto; flex: 1; }
  
  button {
    cursor: pointer; border: none; border-radius: 8px; padding: 8px 14px; font-size: 0.9rem; font-weight: 600; transition: 0.15s;
  }
  .btn-primary { background: var(--primary); color: white; width: 100%; padding: 12px; font-size: 1rem; margin-top: 8px; }
  .btn-primary:hover { background: var(--primary-dark); }
  .btn-add { background: var(--primary-light); color: var(--primary-dark); padding: 6px 12px; font-size: 0.85rem; }
  .btn-del { background: #fee2e2; color: #b91c1c; padding: 6px 10px; }
  .btn-copy { background: #e0f2fe; color: #0369a1; padding: 6px 12px; font-size: 0.85rem; }

  .summary-bar {
    display: flex; flex-wrap: wrap; gap: 12px; background: var(--primary-light); color: var(--primary-dark);
    padding: 12px 16px; border-radius: 10px; margin: 16px 0; font-weight: 600; font-size: 0.95rem;
    justify-content: space-between;
  }

  .timeline-card { margin-top: 16px; }
  .asst-block { margin-bottom: 20px; border: 1px solid var(--border); border-radius: 10px; overflow: hidden; }
  .asst-header { background: #f1f5f9; padding: 10px 14px; font-weight: 700; display: flex; justify-content: space-between; }
  .slot-list { padding: 10px 14px; }
  .slot-item {
    display: flex; justify-content: space-between; align-items: center; padding: 8px 10px;
    border-left: 4px solid var(--primary); background: #f8fafc; margin-bottom: 8px; border-radius: 4px;
  }
  .slot-item.unassigned { border-left-color: #94a3b8; color: var(--muted); font-style: italic; }
  .slot-time { font-family: monospace; font-weight: 700; font-size: 0.95rem; }
  .slot-dur { font-size: 0.8rem; background: #e2e8f0; padding: 2px 6px; border-radius: 4px; margin-left: 8px; }

  .badge-list { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 10px; }
  .badge { background: #f1f5f9; border: 1px solid var(--border); padding: 4px 10px; border-radius: 99px; font-size: 0.85rem; }
</style>
</head>
<body>

<div class="container">
  <header>
    <h1>OT Assistant Manpower Allocator</h1>
    <p class="subtitle">Equally distribute OTA / HCA treatment slots across Occupational Therapists</p>
  </header>

  <div class="grid">
    <!-- Left Card: Therapists & Shift Settings -->
    <div class="card">
      <h2>
        <span>1. Occupational Therapists</span>
        <button class="btn-add" onclick="addTherapist()">+ Add OT</button>
      </h2>
      <div class="row">
        <label style="font-size:0.85rem; color:var(--muted); white-space:nowrap;">Min block (mins):</label>
        <input type="number" id="minBlock" value="15" min="5" step="5" style="width:80px;">
        <label style="font-size:0.85rem; color:var(--muted); white-space:nowrap; margin-left:8px;">Buffer (mins):</label>
        <input type="number" id="bufferMins" value="0" min="0" step="5" style="width:80px;">
      </div>
      <div id="otList"></div>
    </div>

    <!-- Right Card: Assistants -->
    <div class="card">
      <h2>
        <span>2. OT Assistants (OTA / HCA)</span>
        <button class="btn-add" onclick="addAssistant()">+ Add Assistant</button>
      </h2>
      <p style="font-size:0.8rem; color:var(--muted); margin-top:-6px;">Set each assistant's available ward window.</p>
      <div id="asstList"></div>
    </div>
  </div>

  <button class="btn-primary" onclick="calculateSchedule()">Generate Equal Time Slots</button>

  <div id="resultsArea" style="display:none;">
    <div class="summary-bar" id="summaryBar"></div>
    <div class="card timeline-card">
      <h2>
        <span>Allocated Schedule</span>
        <button class="btn-copy" onclick="copySchedule()">Copy for WhatsApp / Team Chat</button>
      </h2>
      <div id="otSummaryBadges" class="badge-list" style="margin-bottom:16px;"></div>
      <div id="scheduleOutput"></div>
    </div>
  </div>
</div>

<script>
  let ots = [
    { name: "OT 1 (Ward A)", weight: 1 },
    { name: "OT 2 (Ward B)", weight: 1 },
    { name: "OT 3 (Ward C)", weight: 1 }
  ];

  let assistants = [
    { name: "OTA 1", start: "09:15", end: "12:30" },
    { name: "OTA 2", start: "09:15", end: "12:30" }
  ];

  function timeToMins(t) {
    const [h, m] = t.split(":").map(Number);
    return h * 60 + m;
  }

  function minsToTime(m) {
    const h = Math.floor(m / 60);
    const min = m % 60;
    return `${String(h).padStart(2, '0')}:${String(min).padStart(2, '0')}`;
  }

  function renderInputs() {
    const otDiv = document.getElementById("otList");
    otDiv.innerHTML = ots.map((ot, i) => `
      <div class="row">
        <input type="text" value="${ot.name}" placeholder="OT Name / Ward" onchange="ots[${i}].name=this.value">
        <select style="width:110px;" onchange="ots[${i}].weight=parseFloat(this.value)" title="Caseload Share">
          <option value="1" ${ot.weight === 1 ? 'selected' : ''}>1.0x Share</option>
          <option value="0.5" ${ot.weight === 0.5 ? 'selected' : ''}>0.5x Half</option>
          <option value="1.5" ${ot.weight === 1.5 ? 'selected' : ''}>1.5x Heavy</option>
        </select>
        <button class="btn-del" onclick="removeOT(${i})">✕</button>
      </div>
    `).join("");

    const asstDiv = document.getElementById("asstList");
    asstDiv.innerHTML = assistants.map((a, i) => `
      <div class="row">
        <input type="text" value="${a.name}" placeholder="Assistant Name" style="flex:1.2;" onchange="assistants[${i}].name=this.value">
        <input type="time" value="${a.start}" onchange="assistants[${i}].start=this.value">
        <span>-</span>
        <input type="time" value="${a.end}" onchange="assistants[${i}].end=this.value">
        <button class="btn-del" onclick="removeAssistant(${i})">✕</button>
      </div>
    `).join("");
  }

  function addTherapist() {
    ots.push({ name: `OT ${ots.length + 1}`, weight: 1 });
    renderInputs();
  }
  function removeOT(i) {
    if (ots.length > 1) { ots.splice(i, 1); renderInputs(); }
  }
  function addAssistant() {
    assistants.push({ name: `OTA ${assistants.length + 1}`, start: "09:15", end: "12:30" });
    renderInputs();
  }
  function removeAssistant(i) {
    if (assistants.length > 1) { assistants.splice(i, 1); renderInputs(); }
  }

  let lastGeneratedText = "";

  function calculateSchedule() {
    const buffer = parseInt(document.getElementById("bufferMins").value) || 0;
    const minBlock = parseInt(document.getElementById("minBlock").value) || 15;

    // Calculate total available assistant minutes
    let validAssts = assistants.map(a => {
      const s = timeToMins(a.start);
      const e = timeToMins(a.end);
      return { ...a, startM: s, endM: e, totalM: Math.max(0, e - s), slots: [] };
    }).filter(a => a.totalM > 0);

    if (validAssts.length === 0 || ots.length === 0) {
      alert("Please ensure at least 1 OT and 1 Assistant with a valid time window.");
      return;
    }

    const totalAsstMins = validAssts.reduce((sum, a) => sum + a.totalM, 0);
    const totalWeight = ots.reduce((sum, o) => sum + o.weight, 0);

    // Target minutes per OT (rounded to nearest 5 mins)
    let targets = ots.map(o => ({
      name: o.name,
      weight: o.weight,
      targetM: Math.floor(((totalAsstMins * (o.weight / totalWeight))) / 5) * 5,
      assignedM: 0
    }));

    // Allocate slots sequentially across assistants, splitting cleanly without overlapping an OT across two assistants simultaneously if possible
    let otIndex = 0;
    let remainingForCurrentOT = targets[0].targetM;

    validAssts.forEach(asst => {
      let cursor = asst.startM;

      while (cursor < asst.endM && otIndex < targets.length) {
        let availInShift = asst.endM - cursor;
        if (availInShift < minBlock) {
          asst.slots.push({ start: cursor, end: asst.endM, ot: "Admin / Tidy up", unassigned: true });
          cursor = asst.endM;
          break;
        }

        let alloc = Math.min(remainingForCurrentOT, availInShift);
        // Round allocation to nearest 5 mins
        alloc = Math.floor(alloc / 5) * 5;

        if (alloc < minBlock && remainingForCurrentOT >= minBlock) {
          // Remainder of this assistant's shift is too small; leave as buffer/admin
          asst.slots.push({ start: cursor, end: asst.endM, ot: "Buffer / Handover", unassigned: true });
          cursor = asst.endM;
          break;
        }

        if (alloc > 0) {
          asst.slots.push({ start: cursor, end: cursor + alloc, ot: targets[otIndex].name, unassigned: false });
          targets[otIndex].assignedM += alloc;
          remainingForCurrentOT -= alloc;
          cursor += alloc;

          if (buffer > 0 && cursor + buffer < asst.endM && remainingForCurrentOT <= 0) {
            asst.slots.push({ start: cursor, end: cursor + buffer, ot: "Transition Buffer", unassigned: true });
            cursor += buffer;
          }
        }

        if (remainingForCurrentOT < minBlock) {
          otIndex++;
          if (otIndex < targets.length) {
            remainingForCurrentOT = targets[otIndex].targetM;
          }
        }
      }

      if (cursor < asst.endM) {
        asst.slots.push({ start: cursor, end: asst.endM, ot: "Flex / Discharge Prep", unassigned: true });
      }
    });

    renderResults(totalAsstMins, targets, validAssts);
  }

  function renderResults(totalMins, targets, validAssts) {
    document.getElementById("resultsArea").style.display = "block";
    
    const standardTarget = targets.find(t => t.weight === 1)?.targetM || targets[0].targetM;
    document.getElementById("summaryBar").innerHTML = `
      <span>Total Assistant Pool: ${totalMins} mins (${(totalMins/60).toFixed(1)} hrs)</span>
      <span>Standard Share (1.0x): ~${standardTarget} mins / OT</span>
    `;

    document.getElementById("otSummaryBadges").innerHTML = targets.map(t => `
      <div class="badge"><strong>${t.name}:</strong> ${t.assignedM} mins</div>
    `).join("");

    let copyLines = [`*OT Assistant Allocation*`];

    document.getElementById("scheduleOutput").innerHTML = validAssts.map(a => {
      copyLines.push(`\n*${a.name}* (${a.start} - ${a.end})`);
      const rows = a.slots.map(s => {
        const dur = s.end - s.start;
        const timeStr = `${minsToTime(s.start)} - ${minsToTime(s.end)}`;
        copyLines.push(`• ${timeStr} (${dur}m): ${s.ot}`);
        return `
          <div class="slot-item ${s.unassigned ? 'unassigned' : ''}">
            <div>
              <span class="slot-time">${timeStr}</span>
              <span class="slot-dur">${dur} mins</span>
            </div>
            <strong>${s.ot}</strong>
          </div>
        `;
      }).join("");

      return `
        <div class="asst-block">
          <div class="asst-header">
            <span>${a.name}</span>
            <span style="color:var(--muted); font-weight:normal;">${a.start} – ${a.end} (${a.totalM}m)</span>
          </div>
          <div class="slot-list">${rows}</div>
        </div>
      `;
    }).join("");

    lastGeneratedText = copyLines.join("\n");
  }

  function copySchedule() {
    navigator.clipboard.writeText(lastGeneratedText).then(() => {
      const btn = document.querySelector(".btn-copy");
      btn.textContent = "Copied!";
      setTimeout(() => btn.textContent = "Copy for WhatsApp / Team Chat", 1500);
    });
  }

  renderInputs();
</script>

</body>
</html>
