
# README – TP Supervision Prometheus / Alertmanager / Grafana

## 📌 Objectif

Mettre en place une supervision complète avec **Prometheus**, **Node Exporter**, **Alertmanager**, **Postfix (relay Gmail)** et **Grafana**, sur deux machines virtuelles Debian.

* **monitor** : Prometheus + Alertmanager + Grafana + Postfix
* **node1** : Node Exporter (serveur supervisé)

---

## 🖥️ 1. Création des machines virtuelles

### 1.1. VMs utilisées

* **Debian monitor**

  * Adaptateur 1 : **NAT** (accès Internet + SSH depuis l’hôte)
  * Adaptateur 2 : **Host-Only** (réseau interne supervision)
* **Debian node1**

  * Adaptateur 1 : **NAT**
  * Adaptateur 2 : **Host-Only**

### 1.2. Attribution des IP fixes (NIC 2 – enp0s8)

Sur **monitor** (`/etc/network/interfaces`) :

```ini
auto enp0s8
iface enp0s8 inet static
  address 192.168.100.10
  netmask 255.255.255.0
```

Sur **node1** :

```ini
auto enp0s8
iface enp0s8 inet static
  address 192.168.100.11
  netmask 255.255.255.0
```

Redémarrer le service réseau :

```bash
sudo systemctl restart networking
```

### 1.3. Configuration du fichier hosts

Sur **les deux VMs** (`/etc/hosts`) :

```plaintext
192.168.100.10   monitor.mediaschool.local monitor
192.168.100.11   node1.mediaschool.local node1
```

---

## 🔌 2. Redirection des ports (NAT)

Avec VirtualBox :

```bash
# VM monitor
VBoxManage modifyvm "Debian monitor" --natpf1 "ssh,tcp,,2223,,22"
VBoxManage modifyvm "Debian monitor" --natpf1 "grafana,tcp,,2300,,3000"

# VM node1
VBoxManage modifyvm "Debian node1" --natpf1 "ssh,tcp,,2224,,22"
```

👉 Résultats :

* SSH monitor : `ssh -p 2223 user@192.168.56.1`
* SSH node1 : `ssh -p 2224 user@192.168.56.1`
* Grafana monitor : `http://192.168.56.1:2300`

---

## 📦 3. Installation des paquets de base

Sur **les deux VMs** :

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget tar ufw net-tools jq mailutils
```

---

## 📊 4. Installation de Node Exporter

Sur **monitor et node1** :

```bash
cd /tmp
wget https://github.com/prometheus/node_exporter/releases/download/v1.8.1/node_exporter-1.8.1.linux-amd64.tar.gz
tar xvf node_exporter-1.8.1.linux-amd64.tar.gz
sudo cp node_exporter-1.8.1.linux-amd64/node_exporter /usr/local/bin/
```

Créer un utilisateur dédié :

```bash
sudo useradd -rs /bin/false nodeusr
```

Créer le service `/etc/systemd/system/node_exporter.service` :

```ini
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=nodeusr
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=default.target
```

Activer :

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now node_exporter
```

Vérifier :

```bash
curl http://localhost:9100/metrics
```

---

## 📈 5. Installation de Prometheus (monitor)

Télécharger + installer :

```bash
cd /tmp
wget https://github.com/prometheus/prometheus/releases/download/v2.54.1/prometheus-2.54.1.linux-amd64.tar.gz
tar xvf prometheus-2.54.1.linux-amd64.tar.gz
sudo cp prometheus-2.54.1.linux-amd64/prometheus /usr/local/bin/
sudo cp prometheus-2.54.1.linux-amd64/promtool /usr/local/bin/
```

Créer dossiers :

```bash
sudo mkdir /etc/prometheus /var/lib/prometheus
```

Fichier `/etc/prometheus/prometheus.yml` :

```yaml
global:
  scrape_interval: 15s

rule_files:
  - /etc/prometheus/alerts.yml

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'nodes'
    static_configs:
      - targets: ['192.168.100.10:9100', '192.168.100.11:9100']
```

Service `/etc/systemd/system/prometheus.service` :

```ini
[Unit]
Description=Prometheus
After=network.target

[Service]
ExecStart=/usr/local/bin/prometheus --config.file=/etc/prometheus/prometheus.yml --storage.tsdb.path=/var/lib/prometheus
Restart=always

[Install]
WantedBy=multi-user.target
```

Activer :

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now prometheus
```

Accès : `http://192.168.100.10:9090`

---

## 🚨 6. Alertmanager (monitor)

Télécharger + installer :

```bash
cd /tmp
wget https://github.com/prometheus/alertmanager/releases/download/v0.27.0/alertmanager-0.27.0.linux-amd64.tar.gz
tar xvf alertmanager-0.27.0.linux-amd64.tar.gz
sudo cp alertmanager-0.27.0.linux-amd64/alertmanager /usr/local/bin/
```

Config `/etc/alertmanager/alertmanager.yml` :

```yaml
global:
  smtp_smarthost: 'localhost:25'
  smtp_from: 'naturface.fr@gmail.com'
  smtp_require_tls: false

route:
  receiver: 'mail-team'
  group_wait: 10s
  group_interval: 30s
  repeat_interval: 2m

receivers:
  - name: 'mail-team'
    email_configs:
      - to: 'naturface.fr@gmail.com'
```

Fichier `/etc/prometheus/alerts.yml` :

```yaml
groups:
- name: basic.rules
  rules:
  - alert: InstanceDown
    expr: up == 0
    for: 1m
    labels:
      severity: critical
    annotations:
      summary: "Instance {{ $labels.instance }} down"
      description: "Target {{ $labels.instance }} is not reachable for 1 minute."

  - alert: HighCPUUsage
    expr: 100 - (avg by (instance)(rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100) > 80
    for: 2m
    labels:
      severity: warning
    annotations:
      summary: "High CPU usage on {{ $labels.instance }}"
      description: "CPU usage > 80% for 2 minutes"
```

---

## 📧 7. Postfix (relay Gmail)

Installer :

```bash
sudo apt install -y postfix libsasl2-modules
```

Configurer :

```bash
sudo postconf -e 'relayhost = [smtp.gmail.com]:587'
sudo postconf -e 'smtp_sasl_auth_enable = yes'
sudo postconf -e 'smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd'
sudo postconf -e 'smtp_sasl_security_options = noanonymous'
sudo postconf -e 'smtp_use_tls = yes'
sudo postconf -e 'smtp_tls_security_level = may'
sudo postconf -e 'smtp_generic_maps = hash:/etc/postfix/generic'
```

Identifiants `/etc/postfix/sasl_passwd` :

```
[smtp.gmail.com]:587 naturface.fr@gmail.com:kdaamkekzeyhqyqz
```

```bash
sudo postmap /etc/postfix/sasl_passwd
sudo chmod 600 /etc/postfix/sasl_passwd*
```

Réécriture `/etc/postfix/generic` :

```
alertes@mediaschool.local       naturface.fr@gmail.com
root@monitor.mediaschool.local  naturface.fr@gmail.com
```

```bash
sudo postmap /etc/postfix/generic
```

Redémarrage :

```bash
sudo systemctl restart postfix
```

Test :

```bash
echo "Test Gmail relay" | mail -s "Postfix Gmail OK" naturface.fr@gmail.com
```

---

## 📊 8. Grafana (monitor)

Installer :

```bash
wget -q -O - https://packages.grafana.com/gpg.key | sudo gpg --dearmor -o /usr/share/keyrings/grafana.gpg
echo "deb [signed-by=/usr/share/keyrings/grafana.gpg] https://packages.grafana.com/oss/deb stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt update && sudo apt install -y grafana
sudo systemctl enable --now grafana-server
```

Accès :
`http://192.168.56.1:2300` (login: `admin` / `admin`)

---

## ✅ 9. Tests finaux

1. **InstanceDown**

   * Arrêter Node Exporter → Alerte firing → Mail reçu.
2. **HighCPUUsage**

   * `stress-ng --cpu 4 --timeout 180` → Mail d’alerte.
3. **Grafana**

   * Dashboard avec panels CPU %, RAM %, Disque, Réseau.

---

## 📄 10. Résumé

* **Monitor (192.168.100.10)** : Prometheus, Alertmanager, Postfix, Grafana
* **Node1 (192.168.100.11)** : Node Exporter
* Alertes envoyées par **Gmail relay SMTP**.
* Visualisation via **Grafana** (port NAT 2300).

---
