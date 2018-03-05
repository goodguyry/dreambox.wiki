# Trust SSL Certificates (MacOS)

After running `vagrant up`, you'll need to trust the cert:

`sudo security add-trusted-cert -d -r trustRoot -k "$HOME/Library/Keychains/login.keychain" certs/dreambox.crt`

## Firefox

Firefox doesn't use the system keychain, so it's necessary to import the CA Chain file into Firefox.

Copy the CA Chain file out to your project root:

```shell
vagrant ssh
cp /usr/local/dreambox/ca-chain.cert.pem /vagrant/
```

Import the CA chain certificate into Firefox:

1. Open Firefox and navigate to the Preferences screen
2. Use the search field to search for "certificates"
3. Click _View Certificates_
4. Select the _Authorities_ tab
5. Click the _Import..._ button and select the `ca-chain.cert.pem` file
6. When presented options for permissions for this certificate, select "Trust this CA to identify websites"
