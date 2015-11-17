# Prerequisites:
You require a certificate bundle to verify remote server certificates for authenticity. Most computers will already have these in the /etc/ssl/certs/ folder.  
You can download pre-made bundles or find instructions to create your own bundle here: http://curl.haxx.se/docs/caextract.html

On linux you can put this bundle in the /etc/ssl/certs/ folder, make sure it's readable by all users.

An example of fetching a cert bundle file on linux and giving it rwxr--r-- permissions:

`sudo wget -P /etc/ssl/certs/ http://curl.haxx.se/ca/cacert.pem`  
`sudo chmod 744 /etc/ssl/certs/cacert.pem`

If the bundle does not contain the certificate used by your NNTP provider, you will need to manually download it into your certs folder.

When installing nZEDb, on step 3 you will be asked for information on your SSL certificates.