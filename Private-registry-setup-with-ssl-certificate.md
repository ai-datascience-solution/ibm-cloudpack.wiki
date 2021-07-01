
1. Generate SSL certificate using OpenSSL or CertBot. You may need a registered domain name.
```
 ./certbot-auto certonly --manual --preferred-challenges dns --server https://acme-v02.api.letsencrypt.org/directory
```

2. Make directory "/etc/docker/registry/certs" to store CA certs, copy the certs to this new directory.
3. Make Directory for Registry storage  "/data3/data"

4. Run the docker registry using podman
```
# podman pull registry:2.6

# podman run --privileged -d   --name registry   -p 443:5000 -v /data3/data:/var/lib/registry -v /etc/docker/registry/certs/fullchain.pem:/certs/fullchain.pem -v /etc/docker/registry/certs/privkey.pem:/certs/privkey.pem -e REGISTRY_HTTP_TLS_CERTIFICATE=/certs/fullchain.pem -e REGISTRY_HTTP_TLS_KEY=/certs/privkey.pem registry:2.6
```
