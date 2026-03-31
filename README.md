README - XMR Miner (Mahoraga-style)
Description
Ce script Python est un mineur XMR (Monero) semi-automatique.

Il se charge de :

télécharger et installer XMRig (v6.22.2)
gérer config.json (protégé par hash + read-only)
démarrer XMRig en mode silencieux
surveiller si le process est arrêté et demander relance via popup
collecter le solde via supportxmr.com + conversion EUR via CoinGecko
afficher un message d’état wallet
fournir retry/backoff résilient sur les appels réseau
logger toutes les actions (niveau INFO/ERROR) dans miner.log

Pré-requis :
Python 3.8+
Modules :
requests
tqdm
psutil
tkinter (standard Windows)
Accès Internet (pour télécharger XMRig, config et balance/prix API)
Fonctionnement
Lancement python xmr_legit.py
Popup prénom -> consentement
Téléchargement config GitHub si absent
Boot XMRig, config locked
Affichage wallet + solde XMR/EUR (ou “indisponible” en erreur)

Supervision :
si XMRig tué -> popup relance / arrêt

Maintenance :
restore config si modifié
log fin de journée dans miner.log
Points clés d’implémentation
download_config(): 3 tentatives, backoff.
get_balance(wallet): 5 tentatives avec jitter.
get_xmr_price(): 5 tentatives x backoff.
protect_config: write-protect + hash.
restore_config_if_modified: autodéfense config.
launch_xmrig_silently: subprocess.Popen(..., stdout=DEVNULL, stderr=DEVNULL)
is_xmrig_running: psutil.process_iter(['name']).
show_wallet_info: fallback “indisponible”.
main: orchestration + supervision.
Usage
Exécuter:
Windows PowerShell / CMD :
python c:\...\xmr_legit.py
Arrêt : fermer fenêtre popup + demander “non” au message de relance.
Voir logs: miner.log.

Éthique / AVERTISSEMENT
Use uniquement sur machine autorisée : minage non désiré est malveillant.
Ne tente pas d’invisibiliser dans Task Manager : comportement rootkit non autorisé.
Responsabilité utilisateur.
