
لخطوة 2: تنزيل المشروع
mkdir pentest && cd pentest
# انسخ الكود أعلاه في الملفات المطلوبة
npm init -y
npm install express multer ws archiver node-telegram-bot-api cors


الخطوة 3: إعداد Telegram Bot
# 1. اذهب إلى @BotFather في Telegram
# 2. /newbot → اختر اسم → احصل على TOKEN
# 3. أرسل /start للبوت → احصل على Chat ID:
curl "https://api.telegram.org/bot<TOKEN>/getUpdates"
# 4. ضع TOKEN و CHAT_ID في server.js


الخطوة 4: إعداد الـ Domain + SSL
# 1. أضف A record في DNS: your-domain.com → IP الخادم
# 2. nginx.conf
cat > /etc/nginx/sites-available/pentest << EOF
server {
    listen 80;
    server_name your-domain.com;
    return 301 https://\$server_name\$request_uri;
}

server {
    listen 443 ssl http2;
    server_name your-domain.com;

    ssl_certificate /etc/letsencrypt/live/your-domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your-domain.com/privkey.pem;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade \$http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host \$host;
        proxy_cache_bypass \$http_upgrade;
    }
}
EOF

# 3. تفعيل SSL
ln -s /etc/nginx/sites-available/pentest /etc/nginx/sites-enabled/
nginx -t && systemctl restart nginx
certbot --nginx -d your-domain.com

الخطوة 5: تشغيل السيرفر
cd pentest
# ضع CONFIG في server.js
node server.js
# أو PM2 للتشغيل الدائم
npm i -g pm2
pm2 start server.js --name pentest
pm2 startup
pm2 save