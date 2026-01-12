# 📌 Networking Module - Progression Update — Networking Assignment   

## 📖 Overview  
In this stage of my DevOps journey, I set up and deployed a **personal portfolio website** accessible through my own domain. This project demonstrates skills in **cloud hosting, DNS configuration, and web server management**.  

---

## 🛠 Steps Taken  
- 🌍 **Domain Setup:** Registered a custom domain name (`fazops.com`) using **Cloudflare**.  
- ☁️ **Server Deployment:** Launched an **AWS EC2 instance (Ubuntu)** to host the website.  
- ⚙️ **Web Server Installation:** Installed and configured **NGINX** to serve my HTML portfolio files.  
- 🌐 **DNS Configuration:** Pointed Cloudflare DNS **A record** to the EC2 Elastic IP.  
- 🖥 **Website Deployment:** Designed and deployed a portfolio website in **HTML & CSS**, featuring project cards and navigation buttons (CV, GitHub, LinkedIn).  
- 🔒 **SSL/HTTPS Prep:** Set up Cloudflare integration and prepared Let’s Encrypt SSL certificates to enforce **HTTPS auto-redirect**.  
# --- Connect to EC2 ---
```bash
ssh -i /home/faz/fazopskey.pem ubuntu@<EC2-Public-IP>
```
# --- Update server & install Nginx ---

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install nginx -y
```
# --- (optional) Allow HTTP traffic ---
```bash
sudo ufw allow 'Nginx HTTP'
sudo ufw enable
```
# --- Deploy website files ---
```bash
scp -i /home/faz/fazopskey.pem "index.html" ubuntu@<EC2-Public-IP>:/var/www/html/
scp -i /home/faz/fazopskey.pem -r css/ ubuntu@<EC2-Public-IP>:/var/www/html/
scp -i /home/faz/fazopskey.pem -r img/ ubuntu@<EC2-Public-IP>:/var/www/html/
scp -i /home/faz/fazopskey.pem "Faizal Miah CV.pdf" ubuntu@<EC2-Public-IP>:/var/www/html/cv.pdf
```
# --- Permissions for Nginx ---
```bash
sudo chown -R www-data:www-data /var/www/html
```
# --- Check DNS (Cloudflare A record) ---
```bash
dig fazops.com
nslookup fazops.com
```
# --- Install Certbot for SSL ---
```bash

sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d fazops.com -d www.fazops.com
sudo certbot renew --dry-run
```
# --- Reload Nginx after changes ---
```bash
sudo nginx -t
sudo systemctl reload nginx
```




---

## ✅ Outcome  
- Website successfully deployed and accessible at:  
  👉 [fazops.com](http://fazops.com)  

- Portfolio highlights completed projects:  

  - 📂 **Project 1:** Linux Fundamentals  
  - ⚡ **Project 2:** Bash Scripting  
  - 🐳 **Project 3:** Docker & Containers  
  - 🌍 **Project 4:** Personal Website Deployment  

---

# --- Upload CV PDF to EC2 ---
```bash
scp -i /home/faz/fazopskey.pem "Faizal Miah CV.pdf" ubuntu@<EC2-Public-IP>:/var/www/html/cv.pdf
```
# --- SSH into EC2 ---
```bash
ssh -i /home/faz/fazopskey.pem ubuntu@<EC2-Public-IP>
```
# --- Fix permissions (if needed) ---
```bash
sudo chown www-data:www-data /var/www/html/cv.pdf
```
# --- Edit portfolio HTML to update CV button ---
```bash
sudo nano /var/www/html/index.html
```
# Replace the link with:
```bash
# <a href="https://fazops.com/cv.pdf" target="_blank">📄 CV</a>
```
# --- Reload Nginx (just in case) ---


```bash
sudo nginx -t
sudo systemctl reload nginx
```

# --- Test CV link directly ---
```bash
curl -I https://fazops.com/cv.pdf
```


## 💡 Why This Matters  
This project demonstrates **end-to-end deployment skills**:  
- Buying and configuring a domain name.  
- Hosting services on AWS EC2.  
- Configuring NGINX for static web serving.  
- Linking DNS records to infrastructure.  

It also lays the foundation for **future CI/CD pipelines** and production-ready hosting. 🚀  

