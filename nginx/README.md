# nginx Docker Image for Intershop Progressive Web App

Please refer to the [documentation](../docs/guides/nginx-startup.md) for configuration options.

The image serves robots files directly from NGINX. Overrides are resolved in this order:

1. Theme-specific: `robots/<theme>_robots.txt`, for example `robots/b2c_robots.txt`.
2. Channel-specific: `robots/<channel>_robots.txt`, for example
   `robots/inSPIRED-inTRONICS-Site_robots.txt`.
3. Default: `robots/default_robots.txt`.

The first existing file is used. Theme-specific files therefore take precedence over channel-specific files.

For multi-channel configurations using context paths, request
`<baseHref>/robots.txt` to receive the file for that channel. `/robots.txt` uses
the configuration assigned to `/`, or the first configured channel when `/` is
not configured explicitly.

## Example

1. Edit the file [`nginx/multi-channel.yaml`](multi-channel.yaml):
   ```yaml
   .+\.net:
     channel: inSPIRED-inTRONICS-Site
     lang: en_US
     theme: 'b2c'
   .+\.de:
     channel: inSPIRED-inTRONICS-Site
     lang: de_DE
     theme: 'b2c'
   .+\.com:
     channel: inSPIRED-inTRONICS_Business-Site
     features: quoting,businessCustomerRegistration
   .+\.fr:
     channel: inSPIRED-inTRONICS-Site
     lang: fr_FR
     application: smb-responsive
     features: quoting
   ```
2. Run the following from the project root:

   ```
   docker build -t my_awesome_nginx nginx
   docker run -d --name "my-awesome-nginx" \
           --restart always \
           -p 4199:80 \
           -e UPSTREAM_PWA=http://192.168.0.10:4200 \
           -e CACHE=off \
           my_awesome_nginx
   ```

3. Access the PWA with `http://<your-fully-qualified-machine-name>:4199`

If your DNS is not set up correctly, you have to use something like _dnsmasq_ (Linux) or _Acrylic DNS Proxy_ (Windows), or just ask your local network administrator.
