# TCS

Helper scripts for
[GÉANT TCS (Trusted Certificate
Service)](https://security.geant.org/trusted-certificate-services/).

## genx509.sh

```console
Usage: genx509.sh <common_name> [san_1 san_2 ... san_n]

Interactive script to generate an X.509 private key and corresponding Certificate
Signing Request (CSR), or create a self-signed certificate. For increased security,
the private key is not written to disk.

An existing PEM-formatted private key can also be reused by piping it to STDIN.

Arguments:
  <common_name>   Primary domain name or Common Name (CN).
  [san_1 ... n]   Optional list of Subject Alternative Names (SANs).

Options:
  -h, --help      Display this help message and exit.

Examples:
  # Generate a CSR and private key with multiple SANs:
  genx509.sh www.uni.edu uni.edu old_uni.edu

  # Reuse an existing private key via STDIN:
  cat privkey.pem | genx509.sh www.uni.edu uni.old other.tld

  # Extract a private key from Ansible Vault and pass via STDIN:
  ansible-vault view privkey.vault | genx509.sh www.uni.edu uni.old other.tld

  # Extract a private key from a vaulted YAML file using yq:
  ansible-vault view vault.yml | yq -r .privkey | genx509.sh www.uni.edu uni.old other.tld

  # Generate a self-signed key pair (e.g., for a SAML Service Provider):
  genx509.sh 'My Service Provider'
```

Example session:

```console
debian@forky ~$ ./genx509.sh www.uni.edu uni.edu old_uni.edu
Select signing type
1) CA-signed *
2) Self-signed
#?
Select key type
1) ECC *
2) RSA
#?
Select curve
1) prime256v1 *
2) secp384r1
#?
-----BEGIN PRIVATE KEY-----
MIGHAgEAMBMGByqGSM49AgEGCCqGSM49AwEHBG0wawIBAQQgajvTMgMxQGOzOUAI
eCqLxlfLfR0G+JqLeVIpmPtat32hRANCAAQH33l3ULu8RggqODX781UwzaL2cweB
c1lyLnhFJEEnCVcEz8+dOH5SgGgJ99//ZP3Z1NcvAMpqna/1BRyFOtGw
-----END PRIVATE KEY-----
-----
-----BEGIN CERTIFICATE REQUEST-----
MIIBAjCBqgIBADAWMRQwEgYDVQQDDAt3d3cudW5pLmVkdTBZMBMGByqGSM49AgEG
CCqGSM49AwEHA0IABAffeXdQu7xGCCo4NfvzVTDNovZzB4FzWXIueEUkQScJVwTP
z504flKAaAn33/9k/dnU1y8Aymqdr/UFHIU60bCgMjAwBgkqhkiG9w0BCQ4xIzAh
MB8GA1UdEQQYMBaCB3VuaS5lZHWCC29sZF91bmkuZWR1MAoGCCqGSM49BAMCA0cA
MEQCID6XrNmVbNbeCRVKLc86vt8OctIyhzfH0OPiGbYtLRBQAiAK2RRYJspGnYvT
8YyO+HtNDe1sNKxn4U3qhaaZtMtIyQ==
-----END CERTIFICATE REQUEST-----
```

## cert-info.sh

```console
Usage: cert-info.sh [OPTIONS] [TARGET]

Inspects X.509 certificate details (from stdin, a file, web endpoint, or mail server).
Shows the certificate's public-key algorithm and size or curve.
Optionally checks if the certificate's serial appears in its embedded CRL.

TARGET:
  -                              Read PEM-encoded certificate from stdin
  www.example.com                Bare hostname (assumes HTTPS on port 443)
  www.example.com:8443           Bare hostname with custom port
  /path/to/cert.pem              Local PEM-encoded certificate file
  https://example.com            HTTPS endpoint (defaults to port 443)
  https://example.com/cert.crt   Direct URL to a downloadable cert file
  starttls://mail.domain.com     SMTP STARTTLS endpoint (defaults to port 25)
  smtps://mail.domain.com        Implicit TLS mail endpoint (defaults to port 465)
  pop3s://mail.domain.com        POP3S implicit TLS endpoint (defaults to port 995)
  imaps://mail.domain.com        IMAPS implicit TLS endpoint (defaults to port 993)
  ldaps://directory.domain.com   LDAPS implicit TLS endpoint (defaults to port 636)
  mqtts://broker.domain.com      MQTTS implicit TLS endpoint (defaults to port 8883)
  sips://sip.domain.com          SIPS implicit TLS endpoint (defaults to port 5061)
  ircs://irc.domain.com          IRCS implicit TLS endpoint (defaults to port 6697)
  ftps://ftp.domain.com          FTPS implicit TLS endpoint (defaults to port 990)

OPTIONS:
  -c, --crl                      Enable CRL fetching and serial-number checking
  --only-sans                    Output ONLY a space-separated list of CN + SANs
  --ip <IP>                      Override the target IP address to connect to
  --timeout <SECONDS>            Timeout for individual network operations
  -4                             Force IPv4 resolution and connection
  -6                             Force IPv6 resolution and connection
  --print-crt                    Include/print the raw PEM-encoded certificate
  -j, --json                     Output structured JSON
  -h, --help                     Show this help message and exit

EXAMPLES:
  cat cert.pem | ./cert-info.sh
  cat cert.pem | ./cert-info.sh -

  ./cert-info.sh --json www.geant.org
  ./cert-info.sh -j -c www.geant.org

  ./cert-info.sh -4 www.geant.org
  ./cert-info.sh -6 www.geant.org
  ./cert-info.sh --timeout 10 www.geant.org
  ./cert-info.sh --print-crt www.geant.org

  ./cert-info.sh imaps://imap.domain.com
  ./cert-info.sh pop3s://pop.domain.com
  ./cert-info.sh ldaps://ldap.domain.com:636
  ./cert-info.sh ftps://ftp.domain.com

  ./cert-info.sh --ip 192.168.1.50 www.geant.org
  ./cert-info.sh --ip 2001:db8::1 www.geant.org

  ./cert-info.sh --only-sans www.geant.org

  ./cert-info.sh -c www.geant.org
  ./cert-info.sh --crl /etc/ssl/certs/server.pem

EXIT CODES:
  0 - Successfully inspected; serial not found in CRL if -c was specified
  1 - Error encountered
  2 - Certificate serial found in the CRL

NOTE:
  This script does not validate the certificate trust chain or hostname.
  The CRL signature and freshness are not verified.
```

Examples:

```console
debian@trixie ~$ ./cert-info.sh --crl -4 www.geant.org
[+] Fetching server certificate from https endpoint (www.geant.org:443, SNI: www.geant.org)...
[+] Connected IP: 162.159.135.42
[+] Subject: CN=www.geant.org
[+] Subject CN: www.geant.org
[+] Issuer: CN=GEANT TLS RSA 1,O=Hellenic Academic and Research Institutions CA,C=GR
[+] Issuer CN: GEANT TLS RSA 1
[+] Valid Dates: 2026-11-10T04:34:18Z to 2027-05-28T04:34:17Z
[+] Certificate Serial Number: 2279e2c5ae46e8afd677299048850201
[+] Public Key: RSA 2048
[+] CN and Subject Alt Names (Line-Separated):
    - www.geant.org
    - geant.org
    - prod.geant.org
    - intranet.africaconnect2.net
    - educonf.geant.org
    - itservices.geant.org
    - dev.geant.org
    - intranet.geant.net
    - intranet.geant.org
    - stage.geant.org
    - xn--gant-bpa.org
    - jobsboard.geant.org
[+] CN and Subject Alt Names (Space-Separated): www.geant.org geant.org prod.geant.org intranet.africaconnect2.net educonf.geant.org itservices.geant.org dev.geant.org intranet.geant.net intranet.geant.org stage.geant.org xn--gant-bpa.org jobsboard.geant.org
[+] Found CRL URL: http://crl.harica.gr/HARICA-GEANT-TLS-R1.crl
[+] Fetching CRL...
[+] Parsing CRL and searching for serial number...
[+] Total Revoked Entries in CRL: 119351
[+] Certificate with serial 2279e2c5ae46e8afd677299048850201 is not in revocation list
```

```console
debian@forky ~$ ./cert-info.sh --crl -6 --print-crt www.geant.org --json
{
  "crl": "http://crl.harica.gr/HARICA-GEANT-TLS-R1.crl",
  "crl_entries": 119351,
  "crl_file_size": 5713812,
  "crt": "-----BEGIN CERTIFICATE-----\nMIIHHjCCBYagAwIBAgIQInnixa5G6K/WdymQSIUCATANBgkqhkiG9w0BAQsFADBg\nMQswCQYDVQQGEwJHUjE3MDUGA1UECgwuSGVsbGVuaWMgQWNhZGVtaWMgYW5kIFJl\nc2VhcmNoIEluc3RpdHV0aW9ucyBDQTEYMBYGA1UEAwwPR0VBTlQgVExTIFJTQSAx\nMB4XDTI2MTExMDA0MzQxOFoXDTI3MDUyODA0MzQxN1owGDEWMBQGA1UEAwwNd3d3\nLmdlYW50Lm9yZzCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBALLeGIPv\n8P15nt6vOdHn0qOipwAa6vtUzBdh5L2SfhOf9wtx/jR/9ECkxsImTIOj3Ls/edRD\ncRvTqEBvQPXCvT8fUCK1yE8Yci7dDaNUz2jhG7AqIuFETVMlW7jcQLTyGkHlcHI7\nUjlx9W0kiDjeIhqVELqKaPa56gXTmD63Pbv9BjnLtnpFD+YIrS4G/Qp+7eXr/0SE\nYYxZjztpGnS9j3MNZM4gtdyltxapP2ZI3qT6yPOIA4sHvdaME2ps6dQSHl5tGgqw\nhk0Aqo+R/GYdyOLFfiBDd/Fa/nCOhBtWlb36HpnnpaI6QSea3b8KlGZKt7b3lWGj\nFUfxdcK+83CKcqECAwEAAaOCA5owggOWMB8GA1UdIwQYMBaAFIYBcj+MqXDiMQZT\nFs4BX1t5yDw7MEgGCCsGAQUFBwEBBDwwOjA4BggrBgEFBQcwAoYsaHR0cDovL2Ny\ndC5oYXJpY2EuZ3IvSEFSSUNBLUdFQU5ULVRMUy1SMS5jZXIwgeoGA1UdEQSB4jCB\n34INd3d3LmdlYW50Lm9yZ4IJZ2VhbnQub3Jngg5wcm9kLmdlYW50Lm9yZ4IbaW50\ncmFuZXQuYWZyaWNhY29ubmVjdDIubmV0ghFlZHVjb25mLmdlYW50Lm9yZ4IUaXRz\nZXJ2aWNlcy5nZWFudC5vcmeCDWRldi5nZWFudC5vcmeCEmludHJhbmV0LmdlYW50\nLm5ldIISaW50cmFuZXQuZ2VhbnQub3Jngg9zdGFnZS5nZWFudC5vcmeCEHhuLS1n\nYW50LWJwYS5vcmeCE2pvYnNib2FyZC5nZWFudC5vcmcwLQYDVR0gBCYwJDAIBgZn\ngQwBAgEwCAYGBACPegEGMA4GDCsGAQQBgc8RAQEBATAdBgNVHSUEFjAUBggrBgEF\nBQcDAgYIKwYBBQUHAwEwPQYDVR0fBDYwNDAyoDCgLoYsaHR0cDovL2NybC5oYXJp\nY2EuZ3IvSEFSSUNBLUdFQU5ULVRMUy1SMS5jcmwwHQYDVR0OBBYEFBpwAX5W/vto\nna9d6nTh1LxXXkGcMA4GA1UdDwEB/wQEAwIFoDCCAX4GCisGAQQB1nkCBAIEggFu\nBIIBagFoAHYARqI5Z8YNtkaHxm89+ZmUdpOmphEghFfVVefj0KHZtkYAAAGhw8V3\nJgAABAMARzBFAiB76ss8M1XtG5f40Y1xy9n9gx8fnJu3EZ4bkk2xSGwoHQIhAIfR\npmaxe9Bl463+CRgLg+/U2Id8g0pvK/WoCPMk/9cxAHcA1tWNqdAXU/NqSqDHV0kC\nr+vH3CzTjNn3ZMgMiRkenwIAAAGhw8V3IQAABAMASDBGAiEA5BleYXd5DddHwiIi\ntXU45oMmRprdyNeuhy587/mQ3KMCIQCzpERPBHgQ8Srf1gY7YgXuhy+UbihWxMKU\nnM4piB2BigB1AExj3JjlnB2riPYeij3ero+rRKM3e1+blMP7oZz8wb4mAAABocPF\nd0cAAAQDAEYwRAIgA2553WxVxJ4hhESVvm1V0uDKPzonrqC3C6RGIriJrW4CIGS/\nlYMdAaBn0W2EORzF7m+uqybcMgQU7E3V/w8T3u80MA0GCSqGSIb3DQEBCwUAA4IB\ngQAeiG5uQCOLCewLRKl/pmPRZY8FJcAnMlolC6FVUII7kA82u2UHUwr+tK4uRLj4\naMvvSVIFnGNJOGfcK9gLPVLjaUUDzqvEHuN1Koaxz0a7lpqo8pBPwD3Acjq7e37+\nmd6WXWg6bu4rrVxSGo0rWyXM5WYaJpPeqyBcLEQWGx7P98KyMUCr/DuXePCmrPiF\n9f+wOFbg6k5ZFCY+tdMxAWWMvZLPh7vfMMnj6hfQLL/TxtlsYdW0zk6qT+DtxWU3\nD0ogb96Uz4Bbl0Ps8PSef0gNFTyUewB6v0WvM7g9d6+yLLOTBkF3+499a0QcRV+l\ngD14g1atfeoKX06SV2CYfe7tpsqCFFoW0E6ycoQGQoq8/njG1eK2xcjWC8eJ1k9U\n5Iz4nd73tJ2JRNddwuGV8wAhW+xx2Sds9Ae+gHKOsx47RQf5qR+vtM2Rwi/Mqngi\nWSj0Yhpi6QsO23oB6YGeIxwswcbhUPyTreF5wEnjcotXhpqzv+ggmUibOXcTwIEa\nRbY=\n-----END CERTIFICATE-----",
  "ip": "2606:4700:7::a29f:862a",
  "issuer": "CN=GEANT TLS RSA 1,O=Hellenic Academic and Research Institutions CA,C=GR",
  "issuer_cn": "GEANT TLS RSA 1",
  "not_after": "2027-05-28T04:34:17Z",
  "not_before": "2026-11-10T04:34:18Z",
  "public_key": "RSA 2048",
  "public_key_algorithm": "rsaEncryption",
  "public_key_bits": 2048,
  "public_key_curve": "",
  "revoked": false,
  "serial": "2279e2c5ae46e8afd677299048850201",
  "subject": "CN=www.geant.org",
  "subject_alt_names": [
    "www.geant.org",
    "geant.org",
    "prod.geant.org",
    "intranet.africaconnect2.net",
    "educonf.geant.org",
    "itservices.geant.org",
    "dev.geant.org",
    "intranet.geant.net",
    "intranet.geant.org",
    "stage.geant.org",
    "xn--gant-bpa.org",
    "jobsboard.geant.org"
  ],
  "subject_cn": "www.geant.org",
  "timestamp": "2026-12-04T09:55:13Z"
}
```

```console
debian@trixie ~$ ./cert-info.sh --crl --json perun.test.eduteams.org
{
  "crl": "http://crl.harica.gr/HARICA-GEANT-TLS-E1.crl",
  "crl_entries": 92442,
  "crl_file_size": 4474167,
  "ip": "2001:718:ff05:206::147",
  "issuer": "CN=GEANT TLS ECC 1,O=Hellenic Academic and Research Institutions CA,C=GR",
  "issuer_cn": "GEANT TLS ECC 1",
  "not_after": "2027-06-17T17:46:27Z",
  "not_before": "2026-11-30T17:46:28Z",
  "public_key": "EC P-384",
  "public_key_algorithm": "id-ecPublicKey",
  "public_key_bits": 384,
  "public_key_curve": "P-384",
  "revoked": false,
  "serial": "081ba0c5fb60a52ce2a48af2abca7d86",
  "subject": "CN=*.test.eduteams.org",
  "subject_alt_names": [
    "*.test.eduteams.org"
  ],
  "subject_cn": "*.test.eduteams.org",
  "timestamp": "2026-12-04T09:55:34Z"
}
```

## Combining things

The `genx509.sh` and `cert-info.sh` script can be combined:

```console
# Fetch info on a current cert, and generate a new key and CSR using the
# existing common name/subject alt names
debian@trixie ~$ genx509.sh $(cert-info.sh --only-sans www.geant.org)
Select signing type
1) CA-signed *
2) Self-signed
#?
Select key type
1) ECC *
2) RSA
#?
Select curve
1) prime256v1 *
2) secp384r1
#?
-----BEGIN PRIVATE KEY-----
MIGHAgEAMBMGByqGSM49AgEGCCqGSM49AwEHBG0wawIBAQQghzL1aJM+dBVhyIFf
q6A+TSo7S/fzF/flN0pKrXKGQJKhRANCAAThf5trSRnLN+iqkltDQY6K3HGIiQ5J
1UQ1W7Nkzwl/aXttwI5ZCDyE8k5emITF6+fMawJNhVwvCcOZGh+wW38d
-----END PRIVATE KEY-----
-----
-----BEGIN CERTIFICATE REQUEST-----
MIIByDCCAW0CAQAwGDEWMBQGA1UEAwwNd3d3LmdlYW50Lm9yZzBZMBMGByqGSM49
AgEGCCqGSM49AwEHA0IABOF/m2tJGcs36KqSW0NBjorccYiJDknVRDVbs2TPCX9p
e23AjlkIPITyTl6YhMXr58xrAk2FXC8Jw5kaH7Bbfx2ggfIwge8GCSqGSIb3DQEJ
DjGB4TCB3jCB2wYDVR0RBIHTMIHQghB4bi0tZ2FudC1icGEub3JnghFlZHVjb25m
LmdlYW50Lm9yZ4IPc3RhZ2UuZ2VhbnQub3JnghNqb2JzYm9hcmQuZ2VhbnQub3Jn
ghRpdHNlcnZpY2VzLmdlYW50Lm9yZ4IOcHJvZC5nZWFudC5vcmeCG2ludHJhbmV0
LmFmcmljYWNvbm5lY3QyLm5ldIISaW50cmFuZXQuZ2VhbnQubmV0gg1kZXYuZ2Vh
bnQub3JngglnZWFudC5vcmeCEmludHJhbmV0LmdlYW50Lm9yZzAKBggqhkjOPQQD
AgNJADBGAiEAx19rNVbHDZZ08qcdJvGJXvDb0m1hlRm8iu+xl3T3mmsCIQDy8zzr
5na899GpI8cW4Njxrr3hjwObouDRl2V/dAMcEg==
-----END CERTIFICATE REQUEST-----
```
