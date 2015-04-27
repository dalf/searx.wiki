Not tested : 
```python
# make sure that urllib3.contrib.pyopenssl.inject_into_urllib3() has been call before
import requests
import urllib3.connection

certificates = {}

orig_connection_ssl_wrap_socket = connection.ssl_wrap_socket

def ssl_wrap_socket(sock, keyfile=None, certfile=None, cert_reqs=None,
                    ca_certs=None, server_hostname=None,
                    ssl_version=None):
     s = orig_connection_ssl_wrap_socket(sock, ...)
     if s instanceof urllib3.contrib.pyopenssl.WrappedSocket:
          certificates[server_hostname] = s.getpeercert()
     return s

# Monkey-patch urllib3 with hook to records certificates
connection.ssl_wrap_socket = ssl_wrap_socket
```

See : 
 * https://github.com/pyca/pyopenssl/blob/master/OpenSSL/SSL.py#L1676
 * https://github.com/kennethreitz/requests/blob/3880cf1255c70e7a13a491cd07d282d41d871649/requests/packages/urllib3/contrib/pyopenssl.py#L252
