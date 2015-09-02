### Step 1
    1. Go to home folder 
       $ cd /home/woi/Workspace/woi

### Step 2
    1. apt-get update
    2. apt-get install nginx
    3. Edit and add file 
       a. $ sudo vim /etc/nginx/nginx.conf
            Put this inside the http section, replacing the server name with
> 
```
upstream thumbor {
    server 127.0.0.1:8000;
    server 127.0.0.1:8001;
    server 127.0.0.1:8002;
    server 127.0.0.1:8003;
}
server {
    listen 80;
    server_name ec2-53-236-234-31.compute-1.amazonaws.com;
    location / {
        proxy_pass http://thumbor;
    }
}
```
>
    Note: If want use thumbor multiple lister port

