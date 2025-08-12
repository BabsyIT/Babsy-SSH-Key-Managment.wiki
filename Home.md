<html><head></head><body><h1>GitHub SSH Key Management System</h1>
<p>Automatisierte Verwaltung von SSH-Keys und Benutzern über GitHub für Debian/Ubuntu-Systeme.</p>
<h2>📋 Übersicht</h2>
<p>Dieses System bietet zwei mächtige Scripts zur SSH-Key-Verwaltung:</p>
<ol>
<li><strong><code>github-ssh-key-manager.sh</code></strong> - SSH-Keys für existierende Benutzer aktualisieren</li>
<li><strong><code>github-ssh-user-manager.sh</code></strong> - Benutzer automatisch anlegen und Keys + Sudo-Rechte verwalten</li>
</ol>
<h3>Features</h3>
<p>✅ <strong>Automatische SSH-Key-Synchronisation</strong> von GitHub<br>
✅ <strong>Zentrale Benutzerverwaltung</strong> über GitHub Repository<br>
✅ <strong>Automatische Benutzeranlage</strong> mit konfigurierbaren Rechten<br>
✅ <strong>Sudo-Rechte-Management</strong> (full/limited/none)<br>
✅ <strong>Gruppen-Management</strong> für Systemzugriff<br>
✅ <strong>Zentrale Logs</strong> in GitHub für alle Hosts<br>
✅ <strong>Alle 5 Minuten automatische Updates</strong><br>
✅ <strong>Lock-Mechanismus</strong> gegen parallele Ausführung<br>
✅ <strong>Fehlertolerante Ausführung</strong> mit Timeout-Schutz</p>
<hr>
<h2>🚀 Schnellstart</h2>
<h3>Voraussetzungen</h3>
<ul>
<li>Debian/Ubuntu System mit root-Zugriff</li>
<li>GitHub Repository für Konfiguration</li>
<li>GitHub Personal Access Token (optional, für private Repos)</li>
</ul>
<h3>1-Minuten-Setup</h3>
<pre><code class="language-bash"># 1. Repository klonen
git clone https://github.com/your-org/ssh-key-management.git
cd ssh-key-management

# 2. Scripts installieren
sudo cp scripts/github-ssh-*.sh /usr/local/bin/
sudo chmod +x /usr/local/bin/github-ssh-*.sh

# 3. Abhängigkeiten installieren
sudo apt update &amp;&amp; sudo apt install -y ssh-import-id jq curl

# 4. Konfiguration anpassen
cp config/user-mapping.json.example config/user-mapping.json
# Bearbeite die Konfiguration

# 5. Timer aktivieren
sudo systemctl enable ssh-key-manager.timer
sudo systemctl start ssh-key-manager.timer
</code></pre>
<hr>
<h2>📦 Detaillierte Installation</h2>
<h3>Schritt 1: GitHub Repository erstellen</h3>
<p>Erstelle ein neues Repository mit folgender Struktur:</p>
<pre><code>ssh-key-management/
├── README.md
├── scripts/
│   ├── github-ssh-key-manager.sh
│   └── github-ssh-user-manager.sh
├── config/
│   ├── users.txt
│   ├── user-mapping.json
│   └── user-mapping.json.example
├── systemd/
│   ├── ssh-key-manager.service
│   ├── ssh-key-manager.timer
│   ├── ssh-user-manager.service
│   └── ssh-user-manager.timer
└── logs/
    ├── .gitkeep
    └── archive/
        └── .gitkeep
</code></pre>
<h3>Schritt 2: Konfigurationsdateien erstellen</h3>
<h4><code>config/users.txt</code> (für einfache Key-Verwaltung)</h4>
<pre><code># SSH Key Management - User List
# Ein GitHub-Benutzername pro Zeile
# Kommentare beginnen mit #

stefan-ffr
alice-dev
bob-admin

# Team DevOps
maria-ops
john-contractor

# Temporäre Benutzer
# temp-user  # Auskommentiert
</code></pre>
<h4><code>config/user-mapping.json</code> (für vollständige Benutzerverwaltung)</h4>
<pre><code class="language-json">{
  "users": [
    {
      "github_user": "stefan-ffr",
      "local_user": "stefan",
      "full_name": "Stefan Friedrich",
      "sudo_access": "full",
      "groups": ["sudo", "docker", "www-data"]
    },
    {
      "github_user": "alice-dev", 
      "local_user": "alice",
      "full_name": "Alice Developer",
      "sudo_access": "limited",
      "sudo_commands": [
        "/usr/bin/systemctl restart nginx",
        "/usr/bin/systemctl reload apache2",
        "/usr/bin/docker *"
      ],
      "groups": ["docker"]
    },
    {
      "github_user": "bob-admin",
      "local_user": "bob", 
      "full_name": "Bob Administrator",
      "sudo_access": "full",
      "groups": ["sudo", "adm", "systemd-journal"]
    },
    {
      "github_user": "john-contractor",
      "local_user": "john",
      "full_name": "John Contractor (Temporary)",
      "sudo_access": "none",
      "groups": ["users"]
    }
  ],
  "config": {
    "default_shell": "/bin/bash",
    "default_group": "users", 
    "user_home_base": "/home",
    "description": "SSH User Management Configuration"
  }
}
</code></pre>
<h3>Schritt 3: GitHub Personal Access Token erstellen</h3>
<ol>
<li>Gehe zu GitHub → Settings → Developer settings → Personal access tokens</li>
<li>Erstelle einen neuen Token mit diesen Scopes:
<ul>
<li><code>repo</code> (für Repository-Zugriff)</li>
<li><code>gist</code> (optional, für Gist-Logs)</li>
</ul>
</li>
<li>Speichere den Token sicher</li>
</ol>
<h3>Schritt 4: Scripts auf Zielsystemen installieren</h3>
<pre><code class="language-bash"># Abhängigkeiten installieren
sudo apt update
sudo apt install -y ssh-import-id jq curl systemd

# Scripts herunterladen und installieren
wget https://raw.githubusercontent.com/your-org/ssh-key-management/main/scripts/github-ssh-key-manager.sh
wget https://raw.githubusercontent.com/your-org/ssh-key-management/main/scripts/github-ssh-user-manager.sh

sudo cp github-ssh-*.sh /usr/local/bin/
sudo chmod +x /usr/local/bin/github-ssh-*.sh

# Umgebungsvariablen setzen
sudo tee /etc/ssh-key-manager.env &lt;&lt;EOF
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxx
GITHUB_REPO=your-org/ssh-key-management
DEFAULT_SHELL=/bin/bash
DEFAULT_GROUP=users
USER_HOME_BASE=/home
EOF

sudo chmod 600 /etc/ssh-key-manager.env
</code></pre>
<h3>Schritt 5: Systemd Services einrichten</h3>
<h4>Einfache Key-Verwaltung</h4>
<pre><code class="language-bash"># Service-Datei erstellen
sudo tee /etc/systemd/system/ssh-key-manager.service &lt;&lt;EOF
[Unit]
Description=SSH Key Manager with GitHub Integration
After=network.target
Wants=network-online.target

[Service]
Type=oneshot
EnvironmentFile=/etc/ssh-key-manager.env
ExecStart=/usr/local/bin/github-ssh-key-manager.sh
User=root
StandardOutput=journal
StandardError=journal
TimeoutSec=120
Restart=no
EOF

# Timer-Datei erstellen
sudo tee /etc/systemd/system/ssh-key-manager.timer &lt;&lt;EOF
[Unit]
Description=Run SSH Key Manager every 5 minutes
Requires=ssh-key-manager.service

[Timer]
OnCalendar=*:0/5:00
Persistent=true
RandomizedDelaySec=30

[Install]
WantedBy=timers.target
EOF
</code></pre>
<h4>Vollständige Benutzerverwaltung</h4>
<pre><code class="language-bash"># Service-Datei erstellen
sudo tee /etc/systemd/system/ssh-user-manager.service &lt;&lt;EOF
[Unit]
Description=SSH User &amp; Key Manager with GitHub Integration
After=network.target
Wants=network-online.target

[Service]
Type=oneshot
EnvironmentFile=/etc/ssh-key-manager.env
ExecStart=/usr/local/bin/github-ssh-user-manager.sh
User=root
StandardOutput=journal
StandardError=journal
TimeoutSec=300
Restart=no
EOF

# Timer-Datei erstellen
sudo tee /etc/systemd/system/ssh-user-manager.timer &lt;&lt;EOF
[Unit]
Description=Run SSH User Manager every 5 minutes
Requires=ssh-user-manager.service

[Timer]
OnCalendar=*:0/5:00
Persistent=true
RandomizedDelaySec=30

[Install]
WantedBy=timers.target
EOF
</code></pre>
<h3>Schritt 6: Services aktivieren</h3>
<pre><code class="language-bash"># Systemd neu laden
sudo systemctl daemon-reload

# Für einfache Key-Verwaltung
sudo systemctl enable ssh-key-manager.timer
sudo systemctl start ssh-key-manager.timer

# ODER für vollständige Benutzerverwaltung
sudo systemctl enable ssh-user-manager.timer
sudo systemctl start ssh-user-manager.timer

# Status prüfen
sudo systemctl status ssh-key-manager.timer
sudo systemctl list-timers
</code></pre>
<hr>
<h2>⚙️ Konfiguration</h2>
<h3>Umgebungsvariablen</h3>

Variable | Beschreibung | Standard
-- | -- | --
GITHUB_TOKEN | GitHub Personal Access Token | -
GITHUB_REPO | Repository im Format org/repo | -
DEFAULT_SHELL | Standard-Shell für neue Benutzer | /bin/bash
DEFAULT_GROUP | Standard-Gruppe für neue Benutzer | users
USER_HOME_BASE | Basis-Pfad für Home-Verzeichnisse | /home


<h3>Sudo-Access-Level</h3>
<h4><code>"full"</code> - Vollständige sudo-Rechte</h4>
<pre><code class="language-json">{
  "sudo_access": "full"
}
</code></pre>
<p><strong>Erstellt:</strong> <code>username ALL=(ALL:ALL) NOPASSWD:ALL</code></p>
<h4><code>"limited"</code> - Spezifische Kommandos</h4>
<pre><code class="language-json">{
  "sudo_access": "limited",
  "sudo_commands": [
    "/usr/bin/systemctl restart nginx",
    "/usr/bin/docker *",
    "/usr/local/bin/deploy.sh"
  ]
}
</code></pre>
<p><strong>Erstellt:</strong> Sudoers-Einträge nur für diese Kommandos</p>
<h4><code>"none"</code> - Keine sudo-Rechte</h4>
<pre><code class="language-json">{
  "sudo_access": "none"
}
</code></pre>
<p><strong>Aktion:</strong> Entfernt vorhandene sudoers-Einträge</p>
<h3>Gruppen-Management</h3>
<p>Benutzer können automatisch zu System-Gruppen hinzugefügt werden:</p>
<pre><code class="language-json">{
  "groups": ["sudo", "docker", "www-data", "adm", "systemd-journal"]
}
</code></pre>
<p><strong>Häufige Gruppen:</strong></p>
<ul>
<li><code>sudo</code> - Sudo-Berechtigung</li>
<li><code>docker</code> - Docker-Zugriff</li>
<li><code>www-data</code> - Webserver-Zugriff</li>
<li><code>adm</code> - Log-Dateien lesen</li>
<li><code>systemd-journal</code> - Systemd-Logs</li>
</ul>
<hr>
<h2>📊 Monitoring und Logs</h2>
<h3>Lokale Logs</h3>
<pre><code class="language-bash"># Systemd Journal
sudo journalctl -u ssh-key-manager.service -f
sudo journalctl -u ssh-user-manager.service --since "1 hour ago"

# Timer Status
sudo systemctl status ssh-key-manager.timer
sudo systemctl list-timers

# Manual test run
sudo /usr/local/bin/github-ssh-key-manager.sh
</code></pre>
<h3>GitHub Logs</h3>
<p>Jeder Host erstellt automatisch eine eigene Log-Datei im Repository:</p>
<pre><code>logs/
├── server1.example.com.log
├── server2.example.com.log
├── laptop-dev.log
└── workstation-alice.log
</code></pre>
<p><strong>Log-Beispiel:</strong></p>
<pre><code>[2025-08-12T10:00:00+02:00] === SSH User &amp; Key Management Session ===
[2025-08-12T10:00:00+02:00] Host: server1
[2025-08-12T10:00:00+02:00] Running as: root
[2025-08-12T10:00:00+02:00] PID: 15432

[2025-08-12T10:00:01+02:00] Processing: stefan ← stefan-ffr
[2025-08-12T10:00:02+02:00] ✓ Successfully created user: stefan
[2025-08-12T10:00:03+02:00] ✓ Full sudo access granted to: stefan
[2025-08-12T10:00:04+02:00] ✓ Successfully imported keys for: stefan ← stefan-ffr
[2025-08-12T10:00:04+02:00]   → Total keys in authorized_keys: 2

[2025-08-12T10:00:10+02:00] === Session Summary ===
[2025-08-12T10:00:10+02:00] Total users processed: 3
[2025-08-12T10:00:10+02:00] New users created: 1
[2025-08-12T10:00:10+02:00] Sudo configurations updated: 3
[2025-08-12T10:00:10+02:00] Successful key imports: 3
</code></pre>
<hr>
<h2>🔧 Troubleshooting</h2>
<h3>Häufige Probleme</h3>
<h4>Problem: "Failed to fetch user list"</h4>
<p><strong>Lösung:</strong></p>
<pre><code class="language-bash"># Netzwerk-Konnektivität prüfen
curl -I https://github.com

# Repository-URL prüfen
curl -s "https://raw.githubusercontent.com/your-org/ssh-key-management/main/users.txt"

# GitHub Token testen (falls private Repository)
curl -H "Authorization: token $GITHUB_TOKEN" \
     "https://api.github.com/repos/your-org/ssh-key-management"
</code></pre>
<h4>Problem: "Script läuft bereits"</h4>
<p><strong>Lösung:</strong></p>
<pre><code class="language-bash"># Lock-Datei entfernen
sudo rm -f /tmp/ssh-*-manager-*.lock

# Prozess suchen und beenden
ps aux | grep ssh.*manager
sudo kill &lt;PID&gt;
</code></pre>
<h4>Problem: "Invalid sudoers content"</h4>
<p><strong>Lösung:</strong></p>
<pre><code class="language-bash"># Sudoers-Syntax prüfen
sudo visudo -c

# Fehlerhafte GitHub-managed Dateien entfernen
sudo rm -f /etc/sudoers.d/github-managed-*

# JSON-Konfiguration validieren
jq . config/user-mapping.json
</code></pre>
<h4>Problem: SSH-Keys werden nicht importiert</h4>
<p><strong>Lösung:</strong></p>
<pre><code class="language-bash"># ssh-import-id manuell testen
ssh-import-id gh:username

# GitHub Keys direkt prüfen
curl -s "https://github.com/username.keys"

# Berechtigungen prüfen
ls -la ~/.ssh/authorized_keys
</code></pre>
<h3>Debug-Modus</h3>
<pre><code class="language-bash"># Mit Debug-Output
GITHUB_TOKEN="ghp_xxx" GITHUB_REPO="your-org/ssh-key-management" \
bash -x /usr/local/bin/github-ssh-user-manager.sh

# Nur bestimmte Funktionen testen
sudo systemctl stop ssh-user-manager.timer
sudo /usr/local/bin/github-ssh-user-manager.sh
</code></pre>
<h3>Log-Analyse</h3>
<pre><code class="language-bash"># Fehler in Logs suchen
sudo journalctl -u ssh-user-manager.service | grep -i error

# Erfolgreiche Imports zählen
sudo journalctl -u ssh-user-manager.service | grep -c "Successfully imported"

# Letzte 24 Stunden
sudo journalctl -u ssh-user-manager.service --since "24 hours ago"
</code></pre>
<hr>
<h2>🔒 Sicherheit</h2>
<h3>Sicherheits-Features</h3>
<p>✅ <strong>Sichere Token-Verwaltung</strong> in <code>/etc/ssh-key-manager.env</code> (600 permissions)<br>
✅ <strong>Sudoers-Validierung</strong> mit <code>visudo -c</code> vor dem Schreiben<br>
✅ <strong>Kommando-Filterung</strong> blockiert gefährliche Zeichen<br>
✅ <strong>Separate sudoers-Dateien</strong> pro Benutzer<br>
✅ <strong>Lock-Mechanismus</strong> verhindert Race-Conditions<br>
✅ <strong>Timeout-Schutz</strong> verhindert hängende Prozesse<br>
✅ <strong>Audit-Trail</strong> durch umfassende Logs</p>
<h3>Sicherheits-Best-Practices</h3>
<h4>1. GitHub Token absichern</h4>
<pre><code class="language-bash"># Token-Datei mit restriktiven Berechtigungen
sudo chmod 600 /etc/ssh-key-manager.env
sudo chown root:root /etc/ssh-key-manager.env

# Token regelmäßig rotieren
# Minimal-Scopes verwenden (nur repo)
</code></pre>
<h4>2. Repository-Zugriff kontrollieren</h4>
<pre><code class="language-bash"># Private Repository verwenden
# Branch-Protection aktivieren
# Required Reviews einrichten
# Audit-Log aktivieren
</code></pre>
<h4>3. Sudo-Rechte minimieren</h4>
<pre><code class="language-json">{
  "sudo_access": "limited",
  "sudo_commands": [
    "/usr/bin/systemctl restart myapp",
    "/usr/bin/systemctl status myapp"
  ]
}
</code></pre>
<h4>4. Monitoring einrichten</h4>
<pre><code class="language-bash"># Log-Alerts für kritische Ereignisse
# Monitoring für fehlgeschlagene Logins
# Regelmäßige Audits der sudo-Nutzung
</code></pre>
<h3>Backup und Recovery</h3>
<h4>Backup vor Script-Ausführung</h4>
<pre><code class="language-bash"># Automatisches Backup
cp ~/.ssh/authorized_keys ~/.ssh/authorized_keys.backup.$(date +%Y%m%d_%H%M%S)
cp /etc/sudoers.d/github-managed-* /backup/sudoers/ 2&gt;/dev/null || true
</code></pre>
<h4>Notfall-Recovery</h4>
<pre><code class="language-bash"># SSH-Zugang über Console/VNC wiederherstellen
# Emergency sudo-User aktivieren
# Backup-Keys wiederherstellen

# Services temporär deaktivieren
sudo systemctl stop ssh-key-manager.timer
sudo systemctl stop ssh-user-manager.timer
</code></pre>
<hr>
<h2>📚 Anwendungsbeispiele</h2>
<h3>Szenario 1: Development Team</h3>
<p><strong>Anforderung:</strong> 3 Entwickler benötigen SSH-Zugriff auf Development-Server</p>
<p><strong>Konfiguration:</strong></p>
<pre><code class="language-json">{
  "users": [
    {
      "github_user": "dev-alice",
      "local_user": "alice",
      "full_name": "Alice Developer",
      "sudo_access": "limited",
      "sudo_commands": [
        "/usr/bin/systemctl restart nginx",
        "/usr/bin/systemctl restart myapp"
      ],
      "groups": ["docker"]
    },
    {
      "github_user": "dev-bob",
      "local_user": "bob",
      "full_name": "Bob Developer", 
      "sudo_access": "none",
      "groups": ["docker"]
    }
  ]
}
</code></pre>
<h3>Szenario 2: DevOps Team</h3>
<p><strong>Anforderung:</strong> Vollzugriff für Administratoren, limitierter Zugriff für Deployment</p>
<p><strong>Konfiguration:</strong></p>
<pre><code class="language-json">{
  "users": [
    {
      "github_user": "admin-charlie",
      "local_user": "charlie",
      "full_name": "Charlie Admin",
      "sudo_access": "full",
      "groups": ["sudo", "adm", "systemd-journal"]
    },
    {
      "github_user": "deploy-bot",
      "local_user": "deployer",
      "full_name": "Deployment Bot",
      "sudo_access": "limited", 
      "sudo_commands": [
        "/usr/bin/systemctl restart *",
        "/usr/bin/docker *",
        "/usr/local/bin/deploy-*"
      ],
      "groups": ["docker"]
    }
  ]
}
</code></pre>
<h3>Szenario 3: Contractor-Management</h3>
<p><strong>Anforderung:</strong> Temporäre Zugriffe für externe Dienstleister</p>
<p><strong>Konfiguration:</strong></p>
<pre><code class="language-json">{
  "users": [
    {
      "github_user": "contractor-dan",
      "local_user": "dan-temp",
      "full_name": "Dan Contractor (ends 2025-09-30)",
      "sudo_access": "limited",
      "sudo_commands": [
        "/usr/bin/systemctl status *",
        "/usr/bin/tail -f /var/log/myapp.log"
      ],
      "groups": ["users"]
    }
  ]
}
</code></pre>
<p><strong>Entfernung nach Projektende:</strong></p>
<pre><code class="language-bash"># Benutzer aus Konfiguration entfernen
# Automatische Bereinigung beim nächsten Lauf (optional)
# Manuelle Bereinigung:
sudo userdel -r dan-temp
sudo rm -f /etc/sudoers.d/github-managed-dan-temp
</code></pre>
<hr>
<h2>🔄 Wartung und Updates</h2>
<h3>Regelmäßige Wartung</h3>
<h4>Wöchentlich</h4>
<pre><code class="language-bash"># Log-Dateien analysieren
sudo journalctl -u ssh-*-manager.service --since "1 week ago" | grep -i error

# Disk-Space prüfen (GitHub Logs)
# Inactive Benutzer identifizieren
</code></pre>
<h4>Monatlich</h4>
<pre><code class="language-bash"># GitHub Token rotieren
# Backup-Verifikation
# Sicherheits-Audit der sudo-Rechte

# Sudo-Nutzung analysieren
sudo grep -r "COMMAND=" /var/log/auth.log | grep github-managed
</code></pre>
<h4>Bei Bedarf</h4>
<pre><code class="language-bash"># Script-Updates
wget https://raw.githubusercontent.com/your-org/ssh-key-management/main/scripts/github-ssh-user-manager.sh
sudo cp github-ssh-user-manager.sh /usr/local/bin/

# Konfiguration testen
jq . config/user-mapping.json
sudo /usr/local/bin/github-ssh-user-manager.sh --dry-run
</code></pre>
<h3>Update-Prozess</h3>
<ol>
<li>
<p><strong>Script-Updates testen</strong></p>
<pre><code class="language-bash"># In Staging-Umgebung testen
# Backup der aktuellen Version
# Rollback-Plan vorbereiten
</code></pre>
</li>
<li>
<p><strong>Konfiguration validieren</strong></p>
<pre><code class="language-bash"># JSON-Syntax prüfen
# Neue Features testen
# Breaking Changes beachten
</code></pre>
</li>
<li>
<p><strong>Rollout planen</strong></p>
<pre><code class="language-bash"># Schrittweise Einführung
# Monitoring intensivieren
# Rollback-Möglichkeit bereithalten
</code></pre>
</li>
</ol>
<hr>
<h2>🤝 Support und Beitrag</h2>
<h3>Getting Help</h3>
<ul>
<li><strong>GitHub Issues:</strong> <a href="https://github.com/your-org/ssh-key-management/issues">Repository Issues</a></li>
<li><strong>Wiki:</strong> Weitere Dokumentation im Repository Wiki</li>
<li><strong>Discussions:</strong> Community-Forum für Fragen</li>
</ul>
<h3>Contributing</h3>
<ol>
<li>Fork das Repository</li>
<li>Feature-Branch erstellen (<code>git checkout -b feature/amazing-feature</code>)</li>
<li>Änderungen committen (<code>git commit -m 'Add amazing feature'</code>)</li>
<li>Branch pushen (<code>git push origin feature/amazing-feature</code>)</li>
<li>Pull Request erstellen</li>
</ol>
<h3>Bug Reports</h3>
<p>Bei Bug-Reports bitte folgende Informationen angeben:</p>
<ul>
<li><strong>OS-Version:</strong> <code>lsb_release -a</code></li>
<li><strong>Script-Version:</strong> <code>head -5 /usr/local/bin/github-ssh-user-manager.sh</code></li>
<li><strong>Logs:</strong> Relevante Journal-Ausgaben</li>
<li><strong>Konfiguration:</strong> Anonymisierte user-mapping.json</li>
<li><strong>Reproduktion:</strong> Schritte zur Nachstellung</li>
</ul>
<hr>
<h2>📄 Lizenz</h2>
<p>MIT License - siehe <a href="https://claude.ai/chat/LICENSE">LICENSE</a> Datei für Details.</p>
<hr>
<h2>📝 Changelog</h2>
<h3>v1.2.0 (2025-08-12)</h3>
<ul>
<li>✅ Sudo-Rechte-Management hinzugefügt</li>
<li>✅ Gruppen-Management implementiert</li>
<li>✅ Erweiterte Fehlerbehandlung</li>
<li>✅ Log-Rotation vorbereitet</li>
</ul>
<h3>v1.1.0 (2025-08-10)</h3>
<ul>
<li>✅ User-Management-Script hinzugefügt</li>
<li>✅ Automatische Benutzeranlage</li>
<li>✅ GitHub-Log-Integration</li>
<li>✅ Lock-Mechanismus implementiert</li>
</ul>
<h3>v1.0.0 (2025-08-08)</h3>
<ul>
<li>✅ Grundlegende SSH-Key-Synchronisation</li>
<li>✅ Systemd-Timer-Integration</li>
<li>✅ Basis-Logging implementiert</li>
</ul></body></html># GitHub SSH Key Management System

Automatisierte Verwaltung von SSH-Keys und Benutzern über GitHub für Debian/Ubuntu-Systeme.

## 📋 Übersicht

Dieses System bietet zwei mächtige Scripts zur SSH-Key-Verwaltung:

1. **`github-ssh-key-manager.sh`** - SSH-Keys für existierende Benutzer aktualisieren
2. **`github-ssh-user-manager.sh`** - Benutzer automatisch anlegen und Keys + Sudo-Rechte verwalten

### Features

✅ **Automatische SSH-Key-Synchronisation** von GitHub  
✅ **Zentrale Benutzerverwaltung** über GitHub Repository  
✅ **Automatische Benutzeranlage** mit konfigurierbaren Rechten  
✅ **Sudo-Rechte-Management** (full/limited/none)  
✅ **Gruppen-Management** für Systemzugriff  
✅ **Zentrale Logs** in GitHub für alle Hosts  
✅ **Alle 5 Minuten automatische Updates**  
✅ **Lock-Mechanismus** gegen parallele Ausführung  
✅ **Fehlertolerante Ausführung** mit Timeout-Schutz  

---

## 🚀 Schnellstart

### Voraussetzungen

- Debian/Ubuntu System mit root-Zugriff
- GitHub Repository für Konfiguration
- GitHub Personal Access Token (optional, für private Repos)

### 1-Minuten-Setup

```bash
# 1. Repository klonen
git clone https://github.com/your-org/ssh-key-management.git
cd ssh-key-management

# 2. Scripts installieren
sudo cp scripts/github-ssh-*.sh /usr/local/bin/
sudo chmod +x /usr/local/bin/github-ssh-*.sh

# 3. Abhängigkeiten installieren
sudo apt update && sudo apt install -y ssh-import-id jq curl

# 4. Konfiguration anpassen
cp config/user-mapping.json.example config/user-mapping.json
# Bearbeite die Konfiguration

# 5. Timer aktivieren
sudo systemctl enable ssh-key-manager.timer
sudo systemctl start ssh-key-manager.timer
```

---

## 📦 Detaillierte Installation

### Schritt 1: GitHub Repository erstellen

Erstelle ein neues Repository mit folgender Struktur:

```
ssh-key-management/
├── README.md
├── scripts/
│   ├── github-ssh-key-manager.sh
│   └── github-ssh-user-manager.sh
├── config/
│   ├── users.txt
│   ├── user-mapping.json
│   └── user-mapping.json.example
├── systemd/
│   ├── ssh-key-manager.service
│   ├── ssh-key-manager.timer
│   ├── ssh-user-manager.service
│   └── ssh-user-manager.timer
└── logs/
    ├── .gitkeep
    └── archive/
        └── .gitkeep
```

### Schritt 2: Konfigurationsdateien erstellen

#### `config/users.txt` (für einfache Key-Verwaltung)
```
# SSH Key Management - User List
# Ein GitHub-Benutzername pro Zeile
# Kommentare beginnen mit #

stefan-ffr
alice-dev
bob-admin

# Team DevOps
maria-ops
john-contractor

# Temporäre Benutzer
# temp-user  # Auskommentiert
```

#### `config/user-mapping.json` (für vollständige Benutzerverwaltung)
```json
{
  "users": [
    {
      "github_user": "stefan-ffr",
      "local_user": "stefan",
      "full_name": "Stefan Friedrich",
      "sudo_access": "full",
      "groups": ["sudo", "docker", "www-data"]
    },
    {
      "github_user": "alice-dev", 
      "local_user": "alice",
      "full_name": "Alice Developer",
      "sudo_access": "limited",
      "sudo_commands": [
        "/usr/bin/systemctl restart nginx",
        "/usr/bin/systemctl reload apache2",
        "/usr/bin/docker *"
      ],
      "groups": ["docker"]
    },
    {
      "github_user": "bob-admin",
      "local_user": "bob", 
      "full_name": "Bob Administrator",
      "sudo_access": "full",
      "groups": ["sudo", "adm", "systemd-journal"]
    },
    {
      "github_user": "john-contractor",
      "local_user": "john",
      "full_name": "John Contractor (Temporary)",
      "sudo_access": "none",
      "groups": ["users"]
    }
  ],
  "config": {
    "default_shell": "/bin/bash",
    "default_group": "users", 
    "user_home_base": "/home",
    "description": "SSH User Management Configuration"
  }
}
```

### Schritt 3: GitHub Personal Access Token erstellen

1. Gehe zu GitHub → Settings → Developer settings → Personal access tokens
2. Erstelle einen neuen Token mit diesen Scopes:
   - `repo` (für Repository-Zugriff)
   - `gist` (optional, für Gist-Logs)
3. Speichere den Token sicher

### Schritt 4: Scripts auf Zielsystemen installieren

```bash
# Abhängigkeiten installieren
sudo apt update
sudo apt install -y ssh-import-id jq curl systemd

# Scripts herunterladen und installieren
wget https://raw.githubusercontent.com/your-org/ssh-key-management/main/scripts/github-ssh-key-manager.sh
wget https://raw.githubusercontent.com/your-org/ssh-key-management/main/scripts/github-ssh-user-manager.sh

sudo cp github-ssh-*.sh /usr/local/bin/
sudo chmod +x /usr/local/bin/github-ssh-*.sh

# Umgebungsvariablen setzen
sudo tee /etc/ssh-key-manager.env <<EOF
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxx
GITHUB_REPO=your-org/ssh-key-management
DEFAULT_SHELL=/bin/bash
DEFAULT_GROUP=users
USER_HOME_BASE=/home
EOF

sudo chmod 600 /etc/ssh-key-manager.env
```

### Schritt 5: Systemd Services einrichten

#### Einfache Key-Verwaltung
```bash
# Service-Datei erstellen
sudo tee /etc/systemd/system/ssh-key-manager.service <<EOF
[Unit]
Description=SSH Key Manager with GitHub Integration
After=network.target
Wants=network-online.target

[Service]
Type=oneshot
EnvironmentFile=/etc/ssh-key-manager.env
ExecStart=/usr/local/bin/github-ssh-key-manager.sh
User=root
StandardOutput=journal
StandardError=journal
TimeoutSec=120
Restart=no
EOF

# Timer-Datei erstellen
sudo tee /etc/systemd/system/ssh-key-manager.timer <<EOF
[Unit]
Description=Run SSH Key Manager every 5 minutes
Requires=ssh-key-manager.service

[Timer]
OnCalendar=*:0/5:00
Persistent=true
RandomizedDelaySec=30

[Install]
WantedBy=timers.target
EOF
```

#### Vollständige Benutzerverwaltung
```bash
# Service-Datei erstellen
sudo tee /etc/systemd/system/ssh-user-manager.service <<EOF
[Unit]
Description=SSH User & Key Manager with GitHub Integration
After=network.target
Wants=network-online.target

[Service]
Type=oneshot
EnvironmentFile=/etc/ssh-key-manager.env
ExecStart=/usr/local/bin/github-ssh-user-manager.sh
User=root
StandardOutput=journal
StandardError=journal
TimeoutSec=300
Restart=no
EOF

# Timer-Datei erstellen
sudo tee /etc/systemd/system/ssh-user-manager.timer <<EOF
[Unit]
Description=Run SSH User Manager every 5 minutes
Requires=ssh-user-manager.service

[Timer]
OnCalendar=*:0/5:00
Persistent=true
RandomizedDelaySec=30

[Install]
WantedBy=timers.target
EOF
```

### Schritt 6: Services aktivieren

```bash
# Systemd neu laden
sudo systemctl daemon-reload

# Für einfache Key-Verwaltung
sudo systemctl enable ssh-key-manager.timer
sudo systemctl start ssh-key-manager.timer

# ODER für vollständige Benutzerverwaltung
sudo systemctl enable ssh-user-manager.timer
sudo systemctl start ssh-user-manager.timer

# Status prüfen
sudo systemctl status ssh-key-manager.timer
sudo systemctl list-timers
```

---

## ⚙️ Konfiguration

### Umgebungsvariablen

| Variable | Beschreibung | Standard |
|----------|--------------|----------|
| `GITHUB_TOKEN` | GitHub Personal Access Token | - |
| `GITHUB_REPO` | Repository im Format `org/repo` | - |
| `DEFAULT_SHELL` | Standard-Shell für neue Benutzer | `/bin/bash` |
| `DEFAULT_GROUP` | Standard-Gruppe für neue Benutzer | `users` |
| `USER_HOME_BASE` | Basis-Pfad für Home-Verzeichnisse | `/home` |

### Sudo-Access-Level

#### `"full"` - Vollständige sudo-Rechte
```json
{
  "sudo_access": "full"
}
```
**Erstellt:** `username ALL=(ALL:ALL) NOPASSWD:ALL`

#### `"limited"` - Spezifische Kommandos
```json
{
  "sudo_access": "limited",
  "sudo_commands": [
    "/usr/bin/systemctl restart nginx",
    "/usr/bin/docker *",
    "/usr/local/bin/deploy.sh"
  ]
}
```
**Erstellt:** Sudoers-Einträge nur für diese Kommandos

#### `"none"` - Keine sudo-Rechte
```json
{
  "sudo_access": "none"
}
```
**Aktion:** Entfernt vorhandene sudoers-Einträge

### Gruppen-Management

Benutzer können automatisch zu System-Gruppen hinzugefügt werden:

```json
{
  "groups": ["sudo", "docker", "www-data", "adm", "systemd-journal"]
}
```

**Häufige Gruppen:**
- `sudo` - Sudo-Berechtigung
- `docker` - Docker-Zugriff
- `www-data` - Webserver-Zugriff
- `adm` - Log-Dateien lesen
- `systemd-journal` - Systemd-Logs

---

## 📊 Monitoring und Logs

### Lokale Logs

```bash
# Systemd Journal
sudo journalctl -u ssh-key-manager.service -f
sudo journalctl -u ssh-user-manager.service --since "1 hour ago"

# Timer Status
sudo systemctl status ssh-key-manager.timer
sudo systemctl list-timers

# Manual test run
sudo /usr/local/bin/github-ssh-key-manager.sh
```

### GitHub Logs

Jeder Host erstellt automatisch eine eigene Log-Datei im Repository:

```
logs/
├── server1.example.com.log
├── server2.example.com.log
├── laptop-dev.log
└── workstation-alice.log
```

**Log-Beispiel:**
```
[2025-08-12T10:00:00+02:00] === SSH User & Key Management Session ===
[2025-08-12T10:00:00+02:00] Host: server1
[2025-08-12T10:00:00+02:00] Running as: root
[2025-08-12T10:00:00+02:00] PID: 15432

[2025-08-12T10:00:01+02:00] Processing: stefan ← stefan-ffr
[2025-08-12T10:00:02+02:00] ✓ Successfully created user: stefan
[2025-08-12T10:00:03+02:00] ✓ Full sudo access granted to: stefan
[2025-08-12T10:00:04+02:00] ✓ Successfully imported keys for: stefan ← stefan-ffr
[2025-08-12T10:00:04+02:00]   → Total keys in authorized_keys: 2

[2025-08-12T10:00:10+02:00] === Session Summary ===
[2025-08-12T10:00:10+02:00] Total users processed: 3
[2025-08-12T10:00:10+02:00] New users created: 1
[2025-08-12T10:00:10+02:00] Sudo configurations updated: 3
[2025-08-12T10:00:10+02:00] Successful key imports: 3
```

---

## 🔧 Troubleshooting

### Häufige Probleme

#### Problem: "Failed to fetch user list"
**Lösung:**
```bash
# Netzwerk-Konnektivität prüfen
curl -I https://github.com

# Repository-URL prüfen
curl -s "https://raw.githubusercontent.com/your-org/ssh-key-management/main/users.txt"

# GitHub Token testen (falls private Repository)
curl -H "Authorization: token $GITHUB_TOKEN" \
     "https://api.github.com/repos/your-org/ssh-key-management"
```

#### Problem: "Script läuft bereits"
**Lösung:**
```bash
# Lock-Datei entfernen
sudo rm -f /tmp/ssh-*-manager-*.lock

# Prozess suchen und beenden
ps aux | grep ssh.*manager
sudo kill <PID>
```

#### Problem: "Invalid sudoers content"
**Lösung:**
```bash
# Sudoers-Syntax prüfen
sudo visudo -c

# Fehlerhafte GitHub-managed Dateien entfernen
sudo rm -f /etc/sudoers.d/github-managed-*

# JSON-Konfiguration validieren
jq . config/user-mapping.json
```

#### Problem: SSH-Keys werden nicht importiert
**Lösung:**
```bash
# ssh-import-id manuell testen
ssh-import-id gh:username

# GitHub Keys direkt prüfen
curl -s "https://github.com/username.keys"

# Berechtigungen prüfen
ls -la ~/.ssh/authorized_keys
```

### Debug-Modus

```bash
# Mit Debug-Output
GITHUB_TOKEN="ghp_xxx" GITHUB_REPO="your-org/ssh-key-management" \
bash -x /usr/local/bin/github-ssh-user-manager.sh

# Nur bestimmte Funktionen testen
sudo systemctl stop ssh-user-manager.timer
sudo /usr/local/bin/github-ssh-user-manager.sh
```

### Log-Analyse

```bash
# Fehler in Logs suchen
sudo journalctl -u ssh-user-manager.service | grep -i error

# Erfolgreiche Imports zählen
sudo journalctl -u ssh-user-manager.service | grep -c "Successfully imported"

# Letzte 24 Stunden
sudo journalctl -u ssh-user-manager.service --since "24 hours ago"
```

---

## 🔒 Sicherheit

### Sicherheits-Features

✅ **Sichere Token-Verwaltung** in `/etc/ssh-key-manager.env` (600 permissions)  
✅ **Sudoers-Validierung** mit `visudo -c` vor dem Schreiben  
✅ **Kommando-Filterung** blockiert gefährliche Zeichen  
✅ **Separate sudoers-Dateien** pro Benutzer  
✅ **Lock-Mechanismus** verhindert Race-Conditions  
✅ **Timeout-Schutz** verhindert hängende Prozesse  
✅ **Audit-Trail** durch umfassende Logs  

### Sicherheits-Best-Practices

#### 1. GitHub Token absichern
```bash
# Token-Datei mit restriktiven Berechtigungen
sudo chmod 600 /etc/ssh-key-manager.env
sudo chown root:root /etc/ssh-key-manager.env

# Token regelmäßig rotieren
# Minimal-Scopes verwenden (nur repo)
```

#### 2. Repository-Zugriff kontrollieren
```bash
# Private Repository verwenden
# Branch-Protection aktivieren
# Required Reviews einrichten
# Audit-Log aktivieren
```

#### 3. Sudo-Rechte minimieren
```json
{
  "sudo_access": "limited",
  "sudo_commands": [
    "/usr/bin/systemctl restart myapp",
    "/usr/bin/systemctl status myapp"
  ]
}
```

#### 4. Monitoring einrichten
```bash
# Log-Alerts für kritische Ereignisse
# Monitoring für fehlgeschlagene Logins
# Regelmäßige Audits der sudo-Nutzung
```

### Backup und Recovery

#### Backup vor Script-Ausführung
```bash
# Automatisches Backup
cp ~/.ssh/authorized_keys ~/.ssh/authorized_keys.backup.$(date +%Y%m%d_%H%M%S)
cp /etc/sudoers.d/github-managed-* /backup/sudoers/ 2>/dev/null || true
```

#### Notfall-Recovery
```bash
# SSH-Zugang über Console/VNC wiederherstellen
# Emergency sudo-User aktivieren
# Backup-Keys wiederherstellen

# Services temporär deaktivieren
sudo systemctl stop ssh-key-manager.timer
sudo systemctl stop ssh-user-manager.timer
```

---

## 📚 Anwendungsbeispiele

### Szenario 1: Development Team

**Anforderung:** 3 Entwickler benötigen SSH-Zugriff auf Development-Server

**Konfiguration:**
```json
{
  "users": [
    {
      "github_user": "dev-alice",
      "local_user": "alice",
      "full_name": "Alice Developer",
      "sudo_access": "limited",
      "sudo_commands": [
        "/usr/bin/systemctl restart nginx",
        "/usr/bin/systemctl restart myapp"
      ],
      "groups": ["docker"]
    },
    {
      "github_user": "dev-bob",
      "local_user": "bob",
      "full_name": "Bob Developer", 
      "sudo_access": "none",
      "groups": ["docker"]
    }
  ]
}
```

### Szenario 2: DevOps Team

**Anforderung:** Vollzugriff für Administratoren, limitierter Zugriff für Deployment

**Konfiguration:**
```json
{
  "users": [
    {
      "github_user": "admin-charlie",
      "local_user": "charlie",
      "full_name": "Charlie Admin",
      "sudo_access": "full",
      "groups": ["sudo", "adm", "systemd-journal"]
    },
    {
      "github_user": "deploy-bot",
      "local_user": "deployer",
      "full_name": "Deployment Bot",
      "sudo_access": "limited", 
      "sudo_commands": [
        "/usr/bin/systemctl restart *",
        "/usr/bin/docker *",
        "/usr/local/bin/deploy-*"
      ],
      "groups": ["docker"]
    }
  ]
}
```

### Szenario 3: Contractor-Management

**Anforderung:** Temporäre Zugriffe für externe Dienstleister

**Konfiguration:**
```json
{
  "users": [
    {
      "github_user": "contractor-dan",
      "local_user": "dan-temp",
      "full_name": "Dan Contractor (ends 2025-09-30)",
      "sudo_access": "limited",
      "sudo_commands": [
        "/usr/bin/systemctl status *",
        "/usr/bin/tail -f /var/log/myapp.log"
      ],
      "groups": ["users"]
    }
  ]
}
```

**Entfernung nach Projektende:**
```bash
# Benutzer aus Konfiguration entfernen
# Automatische Bereinigung beim nächsten Lauf (optional)
# Manuelle Bereinigung:
sudo userdel -r dan-temp
sudo rm -f /etc/sudoers.d/github-managed-dan-temp
```

---

## 🔄 Wartung und Updates

### Regelmäßige Wartung

#### Wöchentlich
```bash
# Log-Dateien analysieren
sudo journalctl -u ssh-*-manager.service --since "1 week ago" | grep -i error

# Disk-Space prüfen (GitHub Logs)
# Inactive Benutzer identifizieren
```

#### Monatlich
```bash
# GitHub Token rotieren
# Backup-Verifikation
# Sicherheits-Audit der sudo-Rechte

# Sudo-Nutzung analysieren
sudo grep -r "COMMAND=" /var/log/auth.log | grep github-managed
```

#### Bei Bedarf
```bash
# Script-Updates
wget https://raw.githubusercontent.com/your-org/ssh-key-management/main/scripts/github-ssh-user-manager.sh
sudo cp github-ssh-user-manager.sh /usr/local/bin/

# Konfiguration testen
jq . config/user-mapping.json
sudo /usr/local/bin/github-ssh-user-manager.sh --dry-run
```

### Update-Prozess

1. **Script-Updates testen**
   ```bash
   # In Staging-Umgebung testen
   # Backup der aktuellen Version
   # Rollback-Plan vorbereiten
   ```

2. **Konfiguration validieren**
   ```bash
   # JSON-Syntax prüfen
   # Neue Features testen
   # Breaking Changes beachten
   ```

3. **Rollout planen**
   ```bash
   # Schrittweise Einführung
   # Monitoring intensivieren
   # Rollback-Möglichkeit bereithalten
   ```

---

## 🤝 Support und Beitrag

### Getting Help

- **GitHub Issues:** [[Repository Issues](https://github.com/your-org/ssh-key-management/issues)](https://github.com/your-org/ssh-key-management/issues)
- **Wiki:** Weitere Dokumentation im Repository Wiki
- **Discussions:** Community-Forum für Fragen

### Contributing

1. Fork das Repository
2. Feature-Branch erstellen (`git checkout -b feature/amazing-feature`)
3. Änderungen committen (`git commit -m 'Add amazing feature'`)
4. Branch pushen (`git push origin feature/amazing-feature`)
5. Pull Request erstellen

### Bug Reports

Bei Bug-Reports bitte folgende Informationen angeben:

- **OS-Version:** `lsb_release -a`
- **Script-Version:** `head -5 /usr/local/bin/github-ssh-user-manager.sh`
- **Logs:** Relevante Journal-Ausgaben
- **Konfiguration:** Anonymisierte user-mapping.json
- **Reproduktion:** Schritte zur Nachstellung

---

## 📄 Lizenz

MIT License - siehe [[LICENSE](https://claude.ai/chat/LICENSE)](LICENSE) Datei für Details.

---

## 📝 Changelog

### v1.2.0 (2025-08-12)
- ✅ Sudo-Rechte-Management hinzugefügt
- ✅ Gruppen-Management implementiert
- ✅ Erweiterte Fehlerbehandlung
- ✅ Log-Rotation vorbereitet

### v1.1.0 (2025-08-10)
- ✅ User-Management-Script hinzugefügt
- ✅ Automatische Benutzeranlage
- ✅ GitHub-Log-Integration
- ✅ Lock-Mechanismus implementiert

### v1.0.0 (2025-08-08)
- ✅ Grundlegende SSH-Key-Synchronisation
- ✅ Systemd-Timer-Integration
- ✅ Basis-Logging implementiert