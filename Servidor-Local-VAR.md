## Configurações por unidade

### Jandira
* IP: 192.168.0.176
* Nome do Servidor: servervar
* Usuario: Desenvolvedor06
* senha: desenvti

### Sobre a Aplicação
* Aplicação: app.py (Python com Flask)
* Local da aplicação: c:\python\my-vev\
* Comando para executar a aplicação: Dentro da pasta do projeto executar python app.py
* Tipo de Execução: Bat inicia com o Windows

### Exposição da API
* Servidor Nginx (Com SSL)
* Local de instalação: c:\nginx


### Sobre o Certificado
* Local: c:\certificados
* Tipo: AutoAssinado

#### Procedimento para geração
* Abra o CMD 
 > * openssl genpkey -algorithm RSA -out localhost.key
 > * openssl req -new -key localhost.key -out localhost.csr (Nesta etapa será necessário preencher alguns campos utilizando o nome do servidor como servervar)
 > * openssl x509 -req -days 365 -in localhost.csr -signkey localhost.key -out localhost.crt

### API C#

Temos uma API rodando no IIS do servidor local.
[Link do Repositorio da API Local](https://github.com/varsolutions/apilocalVar)



--- A API em python foi desativada
### API Python
```python
from flask import Flask,jsonify
from flask_cors import CORS

app = Flask(__name__)
CORS(app)

@app.route('/')
def presenca():
    data = { 'unidade' : 'Jandira' }
    return jsonify(data)

if __name__ == '__main__':
    app.run()
```



### Nginx 
Arquivo de Configuração
```
worker_processes  1;
events {
    worker_connections  1024;
}
http {
    include       mime.types;
    default_type  application/octet-stream;
    sendfile        on;
    keepalive_timeout  65;

    server {
        listen       80;
        server_name  servervar;

        location /app {
	    proxy_pass http://127.0.0.1:5000;
	    proxy_set_header Host $host;
	    proxy_set_header X-Real-IP ip_address;
        }

        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }
    }
   
    server {
        listen       443 ssl;
        server_name  servervar;
	
        ssl_certificate      /nginx/certificados/localhost.crt;
        ssl_certificate_key  /nginx/certificados/localhost.key;
	
        ssl_session_cache    shared:SSL:1m;
        ssl_session_timeout  5m;
	
        ssl_ciphers  HIGH:!aNULL:!MD5;
        ssl_prefer_server_ciphers  on;
	
        location / {
	    proxy_pass https://127.0.0.1:5000;
	    proxy_set_header Host $host;
	    proxy_set_header X-Real-IP $ip_address;
        }
    }

}
```


