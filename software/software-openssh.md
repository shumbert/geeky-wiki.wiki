# Links
- [Hardening SSH with 2fa](https://gist.github.com/lizthegrey/9c21673f33186a9cc775464afbdce820)
- [SSH Agent Forwarding considered harmful](https://heipei.io/2015/02/26/SSH-Agent-Forwarding-considered-harmful/)

# Per-user OpenSSH server configuration
For instance, allow password authentication for some users only:
```
Match User bob
    PasswordAuthentication yes
```
