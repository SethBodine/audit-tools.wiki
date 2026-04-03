# Using testssl.sh

testssl.sh is a command-line tool for testing TLS/SSL configuration and certificate quality on any port. It checks for protocol support, cipher suites, certificate validity, known vulnerabilities (BEAST, POODLE, Heartbleed, etc.), and produces a clear colour-coded report.

- Tests HTTPS, SMTP, IMAP, POP3, FTP, LDAP, and other TLS-enabled services
- Checks for known vulnerabilities: Heartbleed, POODLE, BEAST, DROWN, ROBOT, and more
- Validates certificate chain, expiry, and trust
- No external dependencies — uses the bundled OpenSSL binary

## Prepare the Environment

No setup required. Run from the shell.

```sh
cd /opt/testssl.sh/
```

> testssl.sh is updated at container image start-up.

## Gather Data

### HTTPS

```sh
./testssl.sh <hostname-or-ip>          # e.g. ./testssl.sh example.com
./testssl.sh https://example.com
./testssl.sh example.com:8443          # non-standard port
```

### SMTP (STARTTLS)

```sh
./testssl.sh --starttls smtp <mail-server-fqdn>:<port>
# e.g. ./testssl.sh --starttls smtp mail.example.com:25
```

### IMAP (STARTTLS)

```sh
./testssl.sh --starttls imap <mail-server-fqdn>:143
```

### Output to File

```sh
./testssl.sh --htmlfile /output/testssl-report.html <hostname>
./testssl.sh --jsonfile /output/testssl-report.json <hostname>
./testssl.sh --logfile /output/testssl-report.txt <hostname>
```

### Scan Only Specific Checks

```sh
./testssl.sh --vulnerabilities <hostname>    # known vulnerabilities only
./testssl.sh --certificates <hostname>       # certificate checks only
./testssl.sh --protocols <hostname>          # protocol support only
```

## Known Issues

TBC

## Additional Information

- [GitHub Repo](https://github.com/drwetter/testssl.sh)
