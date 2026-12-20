# Linux Server Administration & Troubleshooting

## Project Overview

A hands-on Linux system administration project focused on deploying, managing, and troubleshooting an Nginx web server hosting multiple websites on a single Ubuntu virtual machine.

The project demonstrates practical Linux administration, networking, service management, access permissions, log analysis, and configuration recovery.

## Technologies Used

- Ubuntu Linux
- Nginx
- VMware Workstation
- Systemd
- Linux CLI
- HTTP and TCP/IP
- Virtual Hosting
- HTML

## Architecture

```mermaid
flowchart TD
    A[Windows Client] --> B[Local Hosts File]
    B --> C[Ubuntu Virtual Machine]
    C --> D[Nginx - Port 80]
    D --> E[company.test]
    D --> F[shop.test]
    D --> G[hr.test]
    E --> H[/var/www/company]
    F --> I[/var/www/shop]
    G --> J[/var/www/hr]
```

## Key Features

- Hosting three independent websites on a single server.
- Name-based virtual hosting using Nginx.
- Local hostname resolution using hosts files.
- Linux service management using systemctl.
- Configuration validation before deployment.
- Website activation and deactivation using symbolic links.
- File ownership and permission management.
- Access and error log analysis.
- Configuration backup and recovery.

## Project Structure

```text
.
├── backup/
│   └── hr.conf.bak
├── documentation/
├── nginx/
│   ├── company.conf
│   ├── hr.conf
│   └── shop.conf
├── screenshots/
└── websites/
    ├── company/index.html
    ├── hr/index.html
    └── shop/index.html
```

## Troubleshooting Scenarios

| Incident | Root Cause | Resolution |
|---|---|---|
| Configuration validation failure | Missing semicolon | Corrected syntax and validated configuration |
| Permission denied | Restricted file permissions | Restored permissions to 644 |
| 404 Not Found | Missing requested file | Identified the missing file through error logs |
| Invalid configuration | Deliberate configuration corruption | Restored a valid backup |
| Unexpected default website | Disabled virtual host | Recreated the symbolic link and reloaded Nginx |
| Service unavailable | Stopped Nginx service | Restored service using systemctl |
| File editing failure | Insufficient privileges | Used appropriate sudo privileges |

## Configuration Backup and Recovery

Configuration backups were maintained separately from enabled virtual hosts to prevent unintended configuration loading.

Recovery workflow:

1. Identify the configuration failure.
2. Restore the valid configuration backup.
3. Validate the configuration using `nginx -t`.
4. Reload Nginx when required.
5. Verify website availability and response content.

## Useful Administration Commands

```bash
free -h
df -h
du -sh
lscpu
hostname -I
ss -tlnp
systemctl status nginx
sudo nginx -t
sudo systemctl reload nginx
sudo journalctl -u nginx -n 10
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
curl -I http://shop.test
```

## Screenshots

### Nginx Service Status

![Nginx Status](screenshots/01-nginx-status.png)

### Configuration Validation

![Configuration Test](screenshots/02-configuration-test.png)

### Company Website

![Company Website](screenshots/03-company-website.png)

### Shop Website

![Shop Website](screenshots/04-shop-website.png)

### HR Website

![HR Website](screenshots/05-hr-website.png)

## Key Learning Outcomes

- Linux system and resource administration.
- Web server deployment and configuration.
- Network connectivity and hostname resolution.
- Structured troubleshooting and root cause analysis.
- Safe configuration changes and service management.
- Backup and recovery procedures.

## Environment and Scope

This project was implemented in a local virtualized lab environment to simulate common Linux server administration and troubleshooting tasks.

It is intended for practical learning and technical portfolio demonstration rather than production deployment.

## Installation & Deployment

### 1. Install Nginx

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl enable --now nginx
```

### 2. Deploy Website Files

```bash
sudo cp -r websites/company websites/shop websites/hr /var/www/
```

### 3. Deploy Nginx Configuration Files

```bash
sudo cp nginx/*.conf /etc/nginx/sites-available/
```

### 4. Enable Virtual Hosts

```bash
sudo ln -s /etc/nginx/sites-available/company.conf /etc/nginx/sites-enabled/company.conf

sudo ln -s /etc/nginx/sites-available/shop.conf /etc/nginx/sites-enabled/shop.conf

sudo ln -s /etc/nginx/sites-available/hr.conf /etc/nginx/sites-enabled/hr.conf
```

### 5. Validate and Reload Nginx

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Only reload Nginx after successful configuration validation.

### 6. Configure Local Hostname Resolution

Edit the Linux hosts file:

```bash
sudo vim /etc/hosts
```

Add the following entries, replacing the example IP address with your server IP:

```text
192.168.20.133 company.test
192.168.20.133 shop.test
192.168.20.133 hr.test
```

For Windows clients, update the hosts file as Administrator:

```text
C:\Windows\System32\drivers\etc\hosts
```

### 7. Verify Website Availability

```bash
curl http://company.test
curl http://shop.test
curl http://hr.test
```

Verify that each domain returns its corresponding website content.

### Deployment Notes

- Run the deployment commands from the repository root.
- Use a clean Ubuntu lab environment.
- Review existing virtual hosts before deployment to avoid conflicts.
- The IP address is specific to the original lab environment.
- The project uses local hostname resolution rather than public DNS.
- HTTPS and production security hardening are outside the scope of this lab.

## Author

**Abdulrhman Mohammed**

Cloud & DevOps Engineer

- [LinkedIn](https://www.linkedin.com/in/abdulrhman-mohammed-b22609389/)
- [GitHub](https://github.com/abdu1rhman1)

