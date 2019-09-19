# Reverse Proxy with nginx

```nginx
    location /autosubliminal {
      proxy_pass http://autosubliminal;
      auth_basic off; # this is handled by autosubliminal internally

      # Websocket
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
      proxy_read_timeout 86400;
    }
```

See https://github.com/h3llrais3r/Auto-Subliminal/issues/217

See also https://github.com/pymedusa/Medusa/wiki/Reverse-Proxy-setup