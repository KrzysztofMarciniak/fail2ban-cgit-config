# fail2ban-cgit-config

fail2ban rules for a cgit-only nginx host.

## Install

    sudo cp filter.d/*.conf /etc/fail2ban/filter.d/
    sudo cp jail.d/cgit.conf /etc/fail2ban/jail.d/

Add your IP to `ignoreip` in `/etc/fail2ban/jail.d/cgit.conf`, then:

    sudo fail2ban-client -t && sudo systemctl restart fail2ban

## Notes

- Assumes cgit is served from `/` and logs use nginx's default `combined` format.
- `cgit-bots` also bans Googlebot and Bingbot.
- `nginx-limit-req` needs `limit_req` enabled in nginx.
- Behind a proxy or CDN, these firewall bans will not block the real client.
