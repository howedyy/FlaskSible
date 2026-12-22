# FlaskSible

[![Ansible Core](https://img.shields.io/badge/Ansible_Core-2.20.1-252525?logo=ansible)](evidence/deploy.log)
![Ubuntu](https://img.shields.io/badge/Ubuntu_Server-24.04-E95420?logo=ubuntu&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Gunicorn-13645B?logo=flask)
![Nginx](https://img.shields.io/badge/Nginx-HTTP-009639?logo=nginx)
![Redis](https://img.shields.io/badge/Redis-INCR-AD3025?logo=redis)

Deploy a Python web app across two Ubuntu servers from a third VM running Ansible. Each request to `/` increments a Redis key and displays the new value. Refreshes count as visits, even from the same browser.

**Verified on three VMs.** The first deployment made 19 changes. The second made zero. Both runs completed with no failed or unreachable hosts. The temporary lab has been removed. The IPs below are private lab addresses.

[Setup](#reproduce-the-lab) · [Deployment log](evidence/deploy.log) · [Repeat log](evidence/repeat.log) · [HTTP check](evidence/verify.log)

## What the browser saw

| First page load in Edge | After refresh |
| --- | --- |
| ![Page showing 3 visits](evidence/visit-1.png) | ![Page showing 4 visits](evidence/visit-2.png) |

The [verification play](verify.yml) made the first two requests and observed **1 → 2**. Edge then returned HTTP 200 on both **3 → 4** requests.

## Architecture

```mermaid
flowchart LR
  C["Controller VM · .20"] -. "SSH" .-> W
  C -. "SSH" .-> D
  B["Browser"] -->|"HTTP :80"| W
  subgraph web["Web VM · 192.168.254.21"]
    W["Nginx"] -->|"127.0.0.1:8000"| A["Gunicorn + Flask"]
  end
  A -->|"Authenticated INCR :6379"| D["Redis VM · 192.168.254.22"]
```

Ansible connects over SSH during deployment. Once the services start, browser traffic goes directly to Nginx. The controller can disconnect without interrupting the website.

## What the playbook manages

[playbook.yml](playbook.yml) runs these roles in order. [group_vars/all.yml](group_vars/all.yml) controls addresses, ports, paths, credentials and page text.

| Role | Target | Responsibility |
| --- | --- | --- |
| [common](roles/common/tasks/main.yml) | Both hosts | Refresh apt metadata, install tools, create the service account and protect its SSH directory. |
| [database](roles/database/tasks/main.yml) | db | Install Redis, configure authentication and persistence, restart when configuration changes. |
| [webserver](roles/webserver/tasks/main.yml) | web | Deploy Flask, manage Gunicorn with systemd and configure the Nginx reverse proxy. |

## Reproduce the lab

Use dedicated lab guests. The roles replace the default Nginx site and Redis configuration. Keep the network private. HTTP and Redis traffic are unencrypted. The generated Redis password is stored on the controller and in restricted files on the guests. Do not commit those files.

### 1. Prepare VirtualBox

Keep Ubuntu-DevOps as the controller. Create two separate Ubuntu Server 24.04 VMs with OpenSSH Server, Python 3 and a sudo-capable ubuntu user. Use a NAT adapter for package downloads and a second host-only adapter on all three machines. Power off the guests before adding adapters. Keep Redis isolated from public networks.

Example host-only addresses for the Windows adapter at 192.168.254.254/24

| Guest | Address |
| --- | --- |
| Controller | 192.168.254.20/24 |
| Web | 192.168.254.21/24 |
| Database | 192.168.254.22/24 |

Check for address conflicts first. Use `ip -br link` on each guest to identify its second interface. Configure it in /etc/netplan/90-lab.yaml using the corresponding address and interface. Leave the NAT configuration intact.

```yaml
network:
  version: 2
  ethernets:
    enp0s8:
      addresses: [192.168.254.20/24]
```

Run `sudo chmod 600 /etc/netplan/90-lab.yaml`, then `sudo netplan try` from the VM console and confirm connectivity. Check `ip -br address`. Allow SSH from the controller, HTTP from the lab network and Redis only from the web VM if using guest firewalls.

### 2. Prepare the controller

Open Ubuntu-DevOps through VS Code Remote SSH. Run these commands in its Linux terminal. Use a fresh key name if the file already exists and update ansible.cfg accordingly. Verify host fingerprints against the guest consoles before accepting.

```bash
sudo apt update
sudo apt install -y ansible-core git openssh-client
ansible --version
ssh-keygen -t ed25519 -f ~/.ssh/flasksible
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/flasksible
ssh-copy-id -i ~/.ssh/flasksible.pub ubuntu@192.168.254.21
ssh-copy-id -i ~/.ssh/flasksible.pub ubuntu@192.168.254.22
```

### 3. Deploy

Clone on the controller. Before running the first Ansible command, check `inventory/hosts` and `ansible.cfg` against your addresses, user and SSH key. The roles manage the default Nginx site and Redis configuration on dedicated lab guests. Edit group_vars/all.yml to customize the page, ports and paths. The password lookup creates a random secret in ~/.ansible/flasksible-redis on the controller. Keep it private and run both deployments as the same controller user. Never commit it.

```bash
git clone https://github.com/howedyy/FlaskSible.git
cd FlaskSible
ansible all -m ping
ansible-playbook playbook.yml --syntax-check
ansible-playbook playbook.yml -K
ansible-playbook playbook.yml -K
ansible-playbook verify.yml
```

Use -K for a shared sudo password. Omit it for passwordless sudo. The second deployment should show changed=0, unreachable=0 and failed=0 for both hosts. Verify runs separately because each HTTP request increments the counter.

Open **http://192.168.254.21/** from the host while the guests are running. Refresh and check that the count increases.

## Deployment evidence

| Host | First run changes | Second run changes | Failures across both runs |
| --- | ---: | ---: | ---: |
| Database | 7 | 0 | 0 |
| Web | 12 | 0 | 0 |

![Formatted summary of the recorded Ansible logs](evidence/recaps.png)

The image above summarizes the [original logs](evidence/). The controller ran Ubuntu 26.04 with Ansible Core 2.20.1. Each Ubuntu 24.04 guest had Python 3.12, 1 vCPU, 1 GiB RAM and a 12 GiB disk. Cloud-init installed the controller public key, so the lab skipped ssh-copy-id and used passwordless sudo. SSH pipelining was enabled with a 90-second timeout.

The HTTP mirror returned 403 in this environment. We used Ubuntu HTTPS repositories on the guests and extracted verified Ubuntu packages for Ansible on the controller. The Redis service rejected an unauthenticated PING with NOAUTH.

## Troubleshooting

| Symptom | First check |
| --- | --- |
| Ansible reports UNREACHABLE | Run `ssh -i ~/.ssh/flasksible ubuntu@192.168.254.21` from the controller. Verify the address, user, fingerprint and key. Repeat for .22. |
| apt returns 403 | Check the mirror and HTTPS connectivity on the affected VM. Run `sudo apt update` before retrying. |
| Browser returns 502 | On web, run `sudo nginx -t` and `sudo journalctl -u flaskapp -n 40`. Check the Gunicorn port. |
| Browser returns 500 | Check the Flask journal, then `sudo systemctl status redis-server` on db. Confirm the private address and use the same controller account for both roles. |
| Second run changes files | Identify the changed task in the recap and task output. Check for edited variables or a missing controller password file. Avoid printing secrets. |
