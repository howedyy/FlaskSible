# FlaskSible

A three-VM Ubuntu lab. The controller runs Ansible. Nginx forwards HTTP requests to Gunicorn on the web VM. Flask increments a Redis key on the database VM each time someone opens the home page.

## 1. Prepare VirtualBox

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

## 2. Prepare the controller

Open Ubuntu-DevOps through VS Code Remote SSH. Run these commands in its Linux terminal. Use a fresh key name if the file already exists and update ansible.cfg accordingly. Verify host fingerprints against the guest consoles before accepting.

```bash
sudo apt update
sudo apt install -y ansible git openssh-client
ansible --version
ssh-keygen -t ed25519 -f ~/.ssh/flasksible
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/flasksible
ssh-copy-id -i ~/.ssh/flasksible.pub ubuntu@192.168.254.21
ssh-copy-id -i ~/.ssh/flasksible.pub ubuntu@192.168.254.22
```

## 3. Deploy

From the repository root on the controller, check inventory/hosts and ansible.cfg. The roles manage the default Nginx site and Redis configuration on dedicated lab guests. Edit group_vars/all.yml to customize the page, ports and paths. The password lookup creates a random secret in ~/.ansible/flasksible-redis on the controller. Keep it private and run both deployments as the same controller user. Never commit it.

```bash
ansible all -m ping
ansible-playbook playbook.yml --syntax-check
ansible-playbook playbook.yml -K
ansible-playbook playbook.yml -K
ansible-playbook verify.yml
```

Use -K for a shared sudo password. Omit it for passwordless sudo. The second deployment should show changed=0, unreachable=0 and failed=0 for both hosts. Verify runs separately because each HTTP request increments the counter.

## 4. Capture the demonstration

Record both play recaps and open http://192.168.254.21/ from Windows. Refresh twice and show the increasing number. For troubleshooting, check `sudo journalctl -u flaskapp -u nginx -n 40` on web and `sudo systemctl status redis-server` on db. Keep passwords and private keys out of recordings.

## Verified lab run

The controller ran Ubuntu 26.04 and Ansible Core 2.20.1. Both targets ran Ubuntu Server 24.04 with one CPU, 1024 MB RAM, a 12 GiB disk and Python 3.12. The lab used cloud-init to install only the controller public key on the two guests. Their ubuntu account had passwordless sudo. The private adapter was enp0s8. When using cloud-init, skip ssh-copy-id if the key is already authorized.

The lab used HTTPS Ubuntu repositories because the HTTP mirror returned 403. Ansible Core and its controller dependencies were extracted locally from Ubuntu packages verified against apt metadata. The controller used ANSIBLE_TIMEOUT=90 and ANSIBLE_SSH_PIPELINING=True. The standard installation above is appropriate when apt works normally.

| Host | Initial changes | Repeat changes | Failed | Unreachable |
| --- | ---: | ---: | ---: | ---: |
| db | 7 | 0 | 0 | 0 |
| web | 12 | 0 | 0 | 0 |

The verification play observed visits 1 and 2. Edge returned HTTP 200 for visits 3 and 4. An unauthenticated Redis PING returned NOAUTH. The evidence directory contains the original run logs, a formatted rendering of their recaps, and two browser screenshots. The deployment was temporary. Recreate the guests before testing the URL again.
