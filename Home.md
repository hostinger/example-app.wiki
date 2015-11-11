# web server
server_tokens   off;

# headers   
X-XSS-Protection "1; mode=block"  
X-Frame-Options SAMEORIGIN always  
X-Content-Type-Options nosniff   
Strict-Transport-Security "max-age=604800; includeSubDomains;"   

# php.ini
expose_php = Off