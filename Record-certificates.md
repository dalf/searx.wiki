package ```requests_certificates.py``` to import :
```python
# monkey patch of the monkey patch to records certificates                                                                                                                                                         
# important : import requests which guarantie that pyopenssl hook has been done                                                                                                                                    
import requests
import requests.packages.urllib3.contrib.pyopenssl
import requests.packages.urllib3.connection as	connection

certificates = {}

orig_connection_ssl_wrap_socket = connection.ssl_wrap_socket

def ssl_wrap_socket(*args, **kwargs):
    s = orig_connection_ssl_wrap_socket(*args, **kwargs)
    if type(s) is requests.packages.urllib3.contrib.pyopenssl.WrappedSocket:
        print s.connection.get_cipher_version()
        print s.connection.get_cipher_name()
        certi = s.connection.get_peer_certificate()
        print certi.get_issuer()
        print certi.get_subject()
        print certi.digest("sha256")
        certificates[kwargs['server_hostname']] = s.getpeercert(binary_form=False)
        print certificates[kwargs['server_hostname']]
    return s

connection.ssl_wrap_socket = ssl_wrap_socket
```

See : 
 * https://github.com/pyca/pyopenssl/blob/master/OpenSSL/SSL.py#L1676
 * https://github.com/kennethreitz/requests/blob/3880cf1255c70e7a13a491cd07d282d41d871649/requests/packages/urllib3/contrib/pyopenssl.py#L252

How to check : 
 * something like [RFC 7469](http://www.rfc-editor.org/rfc/rfc7469.txt) ?
 * http://www.bortzmeyer.org/7469.html (French article that RFC) 