Here’s a **professional README.md** you can use for your static website project:

```markdown
# Static Website Deployment on AWS EC2 with Nginx, Apache, and HTTPS

This repository contains the source code for a static website hosted on **AWS EC2**. The deployment uses **Apache** to serve content, **Nginx** as a reverse proxy, a **custom domain**, and **HTTPS** via **AWS ACM** (Application Load Balancer).

---

## 🌐 Live Website

You can access the website here: [http://www.code4tmrw.xyz](http://www.code4tmrw.xyz)

> ⚠️ Note: HTTPS will be enabled automatically once the ACM certificate validation is complete.

---

## 🛠 Tech Stack

- **OS:** Ubuntu 22.04 LTS  
- **Web Servers:** Apache2, Nginx  
- **Cloud Hosting:** AWS EC2, AWS ACM, AWS ALB  
- **SSL:** ACM certificate for HTTPS  
- **Domain:** `code4tmrw.xyz`  
- **Version Control:** GitHub  

---

## 📦 Project Structure

```

/var/www/html
│
├── index.html
├── css/
├── js/
└── images/

````

- Place your static HTML, CSS, JS, and image files in `/var/www/html`.

---

## 🚀 Deployment Steps

1. **Launch EC2 Instance**
   - Ubuntu 22.04 LTS
   - Open ports: 22 (SSH), 80 (HTTP), 443 (HTTPS)

2. **Install Software**
   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install apache2 nginx -y
````

3. **Upload Static Files**

   ```bash
   scp -i your-key.pem -r /path/to/website/* ubuntu@<EC2-PUBLIC-IP>:/tmp/
   sudo cp -r /tmp/* /var/www/html/
   sudo chown -R www-data:www-data /var/www/html
   ```

4. **Configure Apache**

   * Run on port 8080
   * VirtualHost configured for `/var/www/html`

5. **Configure Nginx Reverse Proxy**

   * Listen on port 80
   * Proxy pass to Apache (127.0.0.1:8080)

6. **Configure Domain**

   * Update DNS:

     * `www` CNAME → ALB DNS
     * Optional: Redirect apex domain `@` → `www`

7. **Attach SSL with ACM**

   * Create **Application Load Balancer**
   * Attach ACM certificate
   * Ensure HTTPS listener is active
   * Redirect HTTP → HTTPS via ALB

8. **Test Website**

   * Access via `https://www.code4tmrw.xyz` after DNS propagation and ACM validation.

---

## ✅ Status

| Task                          | Status                    |
| ----------------------------- | ------------------------- |
| EC2 Instance Running          | ✅                         |
| Apache Serving Static Content | ✅                         |
| Nginx Reverse Proxy           | ✅                         |
| Custom Domain DNS Configured  | ✅                         |
| SSL Certificate Issued (ACM)  | ✅                         |
| HTTPS Enabled                 | ⚠️ Pending ACM validation |

---

## 🔗 GitHub Repository

[https://github.com/AmanDeol063/Static-Website-host](https://github.com/AmanDeol063/Static-Website-host)

---

## 📸 Screenshots

* Include screenshots showing the website running on EC2 and the Nginx configuration.
* Demonstrate the domain pointing correctly (optional if HTTP → HTTPS not yet active).

---

## ⚡ Notes

* Once ACM validation is complete, HTTPS will be fully functional.
* Redirect from `code4tmrw.xyz` → `www.code4tmrw.xyz` can be configured via Nginx or ALB rules.

---

