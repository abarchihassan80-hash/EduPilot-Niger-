            <th style="width:28%;">Activités de l'enseignant(e)</th>
            <th style="width:24%;">Activités des élèves</th>
            <th style="width:28%;">Trace écrite / Tableau</th>
          </tr>
        </thead>
        <tbody>
          ${rowsHtml}
        </tbody>
      </table>
    `;
  }

  function copyFicheText() {
    const text = document.getElementById('ficheContainer').innerText;
    navigator.clipboard.writeText(text).then(() => {
      alert("✅ La fiche pédagogique a été copiée dans le presse-papiers !");
    });
  }

  function renderGrille() {
    const type = document.getElementById('grilleType').value;
    const criteres = GRILLES[type];
    let html = `
      <table>
        <thead>
          <tr>
            <th style="width:25%;">Phases de la leçon</th>
            <th style="width:50%;">Critères et indicateurs d'observation (DRES / IESG)</th>
            <th style="width:10%;">Barème</th>
            <th style="width:15%;">Note attribuée</th>
          </tr>
        </thead>
        <tbody>
    `;

    criteres.forEach((c, idx) => {
      html += `
        <tr>
          <td><strong>${c.phase}</strong></td>
          <td>${c.details}</td>
          <td><strong>/ ${c.max}</strong></td>
          <td>
            <input type="number" class="grille-score" data-max="${c.max}" min="0" max="${c.max}" step="0.5" value="0" oninput="calcNote()" style="margin:0; font-weight:bold;" />
          </td>
        </tr>
      `;
    });

    html += `</tbody></table>`;
    document.getElementById('grilleTableContainer').innerHTML = html;
    calcNote();
  }

  function calcNote() {
    let total = 0;
    document.querySelectorAll('.grille-score').forEach(inp => {
      let val = parseFloat(inp.value) || 0;
      const max = parseFloat(inp.dataset.max);
      if (val > max) { val = max; inp.value = max; }
      if (val < 0) { val = 0; inp.value = 0; }
      total += val;
    });

    document.getElementById('noteFinale').textContent = `${total} / 20`;
    const badge = document.getElementById('statutConformite');
    if (total >= 16) {
      badge.className = "pill";
      badge.textContent = "Séance conforme & maîtrisée";
    } else if (total >= 12) {
      badge.className = "pill pill-warn";
      badge.textContent = "Satisfaisant — Ajustements ciblés";
    } else {
      badge.className = "pill pill-danger";
      badge.textContent = "Non conforme — Remédiation & suivi requis";
    }
  }

  function saveInspection() {
    const ecole = document.getElementById('inspEcole').value || "Établissement non renseigné";
    const prof = document.getElementById('inspProf').value || "Enseignant(e)";
    const note = document.getElementById('noteFinale').textContent;
    alert(`💾 Rapport enregistré avec succès !\n• Établissement : ${ecole}\n• Enseignant(e) : ${prof}\n• Note globale : ${note}`);
  }

  function updateCpAlerts() {
    const conf = parseFloat(document.getElementById('inConf').value) || 0;
    const vis = parseFloat(document.getElementById('inVis').value) || 0;
    const ecart = parseFloat(document.getElementById('inEcart').value) || 0;
    const exec = parseFloat(document.getElementById('inExec').value) || 0;

    document.getElementById('kpiConformite').textContent = conf + "%";
    document.getElementById('kpiVisites').textContent = vis + "%";
    document.getElementById('kpiEcart').textContent = ecart + " sem.";
    document.getElementById('kpiExecution').textContent = exec + "%";

    document.getElementById('alertConformite').innerHTML = conf >= 80
      ? `<span class="pill">Conforme (≥ 80%)</span>`
      : `<span class="pill pill-danger">Alerte (< 80%)</span>`;

    document.getElementById('alertVisites').innerHTML = vis >= 60
      ? `<span class="pill">Objectif atteint (≥ 60%)</span>`
      : `<span class="pill pill-warn">Retard visites (< 60%)</span>`;

    document.getElementById('alertEcart').innerHTML = ecart <= 2
      ? `<span class="pill">Sous contrôle (≤ 2 sem.)</span>`
      : `<span class="pill pill-danger">Écart critique (> 2 sem.)</span>`;

    document.getElementById('alertExecution').innerHTML = exec >= 90
      ? `<span class="pill">Optimal (≥ 90%)</span>`
      : `<span class="pill pill-warn">Rattrapage requis (< 90%)</span>`;

    let actions = [];
    if (conf < 80) actions.push("🔴 <strong>Conformité < 80 % :</strong> Programmer une animation pédagogique en Unité Pédagogique (UP) sur le canevas 55 min.");
    if (vis < 60) actions.push("🟠 <strong>Visites < 60 % :</strong> Planifier 3 visites groupées dès la semaine 2 (priorité novices et classes de 3e).");
    if (ecart > 2) actions.push("🔴 <strong>Écart > 2 semaines :</strong> Élaborer un plan écrit de rattrapage avec les enseignants concernés.");
    if (exec < 90) actions.push("🟠 <strong>Exécution < 90 % :</strong> Activer le plan de rattrapage obligatoire le mois suivant.");

    const planDiv = document.getElementById('planActionCP');
    if (actions.length === 0) {
      planDiv.innerHTML = `<div style="background:#dcfce7; color:#166534; padding:0.85rem; border-radius:6px; font-size:0.9rem;">✅ <strong>Tous les indicateurs sont au vert :</strong> Maintenir le rythme de suivi mensuel (4 semaines).</div>`;
    } else {
      planDiv.innerHTML = `<div style="background:#fef2f2; border:1px solid #fecaca; color:#991b1b; padding:0.85rem; border-radius:6px; font-size:0.9rem;"><strong>Actions correctives recommandées :</strong><ul style="margin:0.4rem 0 0 1.2rem;">${actions.map(a => `<li>${a}</li>`).join('')}</ul></div>`;
    }
  }

  // Initialisation au chargement
  window.addEventListener('DOMContentLoaded', () => {
    updateFicheList();
    renderGrille();
    updateCpAlerts();
  });
</script>
</body>
</html>

Une plateforme pour les éducateurs et par les éducateurs 
