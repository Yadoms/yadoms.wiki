
***

Available for version >= 1.0.1 Beta

***

# HTTPS and SSL Certificates

You can activate SSL to use Yadoms using HTTPS instead of HTTP protocol

## Create Self signed certificate

This certificate can be freely generated onto your computer and used as is. 
[https://en.wikipedia.org/wiki/Self-signed_certificate](https://en.wikipedia.org/wiki/Self-signed_certificate)

The main drawback of a self signed certificate is that all browser won't let you navigate onto the website until you have made an exception to allow this site. The securisation level of your self signed certificate and an official one is the same !

### Linux

This is the procedure to create certificate under Linux. A certificate generated with Linux works onto an other system like Windows.

* Create a key file

**`$ openssl genrsa -des3 1024 > yadoms-server.key`**<br/>
`Generating RSA private key, 1024 bit long modulus`<br/>
`..++++++`<br/>
`..............++++++`<br/>
`e is 65537 (0x10001)`<br/>
`Enter pass phrase: (password)`<br/>
`Verifying - Enter pass phrase: (password)`<br/>

**Don't loose your password you can't retrieve it !**

* Create a CA (Certification Authority) certificate file

This certificate will be used to sign your local certificate.

**`$ openssl req -new -x509 -days 365 -key yadoms-server.key > yadoms-server-ca.crt`**<br/>
`Enter pass phrase for ca.key: (password)`<br/>
`You are about to be asked to enter information that will be incorporated`<br/>
`into your certificate request.`<br/>
`What you are about to enter is what is called a Distinguished Name or a DN.`<br/>
`There are quite a few fields but you can leave some blank`<br/>
`For some fields there will be a default value,`<br/>
`If you enter '.', the field will be left blank.`<br/>
`-----`<br/>
`Country Name (2 letter code) [AU]:XX`<br/>
`State or Province Name (full name) [Some-State]:XXXXXXX`<br/>
`Locality Name (eg, city) []:XXXXXXX`<br/>
`Organization Name (eg, company) [Internet Widgits Pty Ltd]:XXXXXX`<br/>
`Organizational Unit Name (eg, section) []:XXXX`<br/>
`Common Name (e.g. server FQDN or YOUR name) []:**Common Name**`<br/>
`Email Address []:`<br/>

* Create a Certificate Signing Request (CSR) using the key file

The important information you will provide is the Common name. Save this information you will need to enter it into yadoms configuration file.

**`$ openssl req -new -key yadoms-server.key > yadoms-server.key`**<br/>
`Enter pass phrase for yadoms-server.pem:`<br/>
`You are about to be asked to enter information that will be incorporated`<br/>
`into your certificate request.`<br/>
`What you are about to enter is what is called a Distinguished Name or a DN.`<br/>
`There are quite a few fields but you can leave some blank`<br/>
`For some fields there will be a default value,`<br/>
`If you enter '.', the field will be left blank.`<br/>
`-----`<br/>
`Country Name (2 letter code) [AU]:XX`<br/>
`State or Province Name (full name) [Some-State]:XXXXXXXXXX`<br/>
`Locality Name (eg, city) []:XXXXXX`<br/>
`Organization Name (eg, company) [Internet Widgits Pty Ltd]:XXX`<br/>
`Organizational Unit Name (eg, section) []:XXX`<br/>
`Common Name (e.g. server FQDN or YOUR name) []:**CommonName**`<br/>
`Email Address []:`<br/>
`Please enter the following 'extra' attributes`<br/>
`to be sent with your certificate request`<br/>
`A challenge password []:`<br/>
`An optional company name []:`<br/>

This will generate your CSR file.

* Sign your certificate request (CSR) with the CA certificate

**`$ openssl x509 -req -in yadoms-server.csr -out yadoms-server.crt -CA yadoms-server-ca.crt -CAkey yadoms-server.key -CAcreateserial -CAserial yadoms-server-ca.srl`**<br/>
`Signature ok`<br/>
`subject=/C=XX/ST=XXXXXXXXXXXXX/L=XXXXXX/O=XXXX/OU=XXX/CN=**commonName**`<br/>
`Getting CA Private Key`<br/>
`Enter pass phrase for ca.key: (password)`<br/>

This will generate your certificate under .crt extension.

Take the .crt file and the .key file and copy near yadoms executable.

### Windows

#TODO

## Configuration

All job has to be done in configuration file.
Open yadoms.ini and set **useSSL** parameter as **true**
In openSSL section uncomment all options and fill right values:
* server.certificateFile: Contains path to crt file
* server.privateKeyPassphraseHandler.name: Common Name entered during the creation of the certificate
* server.privateKeyFile: Key file used to create the certificate
* server.privateKeyPassphraseHandler.options.password: Password entrered during the creation of the certificate
* server.verificationMode: Verification mode of the client certificate if provided