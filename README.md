# fail2ban-cgit-config

Tired of bots and crawlers spamming your `/var/log/nginx/access.log`? These fail2ban rules ban them on a cgit-only nginx host.

## Before you start

You need:

- nginx serving cgit from `/`, using the default log format
- fail2ban installed
- a running firewall (nftables, iptables, ipfw or pf)

## 1. Get your public IP

Run this on your **home computer**, not the server:

    curl https://ifconfig.me

Write it down. You'll need it so you don't ban yourself.

## 2. Copy the files

On the server, inside this repo:

    sudo cp filter.d/*.conf /etc/fail2ban/filter.d/
    sudo cp jail.d/cgit.conf /etc/fail2ban/jail.d/

Some systems use `/usr/local/etc/fail2ban/` instead.

## 3. Set your IP and firewall

Open `jail.d/cgit.conf` in the fail2ban directory. Edit the existing `[DEFAULT]` section (don't add a second one).

Replace `999.999.999.999` with your IP and keep **one** `banaction` pair uncommented:

```ini
ignoreip = 127.0.0.1/8 ::1 999.999.999.999

# nftables
banaction = nftables-multiport
banaction_allports = nftables-allports

# iptables
# banaction = iptables-multiport
# banaction_allports = iptables-allports

# ipfw
# banaction = bsd-ipfw
# banaction_allports = bsd-ipfw

# pf (also needs: anchor "f2b/*" in pf.conf)
# banaction = pf
# banaction_allports = pf[actiontype=<allports>]
```

No SSH server? Set `enabled = false` under `[sshd]`.

## 4. Turn on rate limiting

The `nginx-limit-req` jail needs this in your nginx config:

```nginx
# inside http {}
limit_req_zone $binary_remote_addr zone=perip:10m rate=10r/s;

# inside server {}
limit_req zone=perip burst=20 nodelay;
limit_req_status 429;
```

## 5. Test and restart

    sudo nginx -t && sudo nginx -s reload
    sudo fail2ban-client -t
    sudo systemctl restart fail2ban

Not using systemd? Use `sudo service fail2ban restart`.

## 6. Check that it works

    sudo fail2ban-client status              # list jails
    sudo fail2ban-client status cgit-bots    # banned IPs in one jail
    sudo tail -f /var/log/fail2ban.log       # watch bans live

## Banned by mistake?

    sudo fail2ban-client unban 203.0.113.10

## Warning

`cgit-bots` also bans Googlebot and Bingbot, so your site will drop out of search results.
