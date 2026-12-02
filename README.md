# Descritpion

This role deploys certificates from the team password store (`community.general.passwordstore`) to `/certs` directory.

# Configuration

```yaml
deploy_certs_domains: ['example.org']
```

This would read the following entries from `certs/<provider>/example.org`:
```
cert.crt
cert.ca-bundle
cert.key
```
The provider is `cheapsslsecurity` for `status.im` and `ssl2buy` for every other domain.

`cert.crt` holds only the leaf certificate and `cert.ca-bundle` holds the intermediates.
Each entry is copied as is, nothing is split.

And would deploy those under `/certs/example.org`:
```
 > find /certs/example.org
/certs/example.org
/certs/example.org/bundle.crt
/certs/example.org/cert.ca-bundle
/certs/example.org/cert.crt
/certs/example.org/cert.key
```
The `cert.crt` file contains only the leaf certificate.
The `bundle.crt` is created by combining `cert.crt` and `cert.ca-bundle`, so it is the full chain again.
