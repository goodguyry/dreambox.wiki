# Trust SSL Certificates (MacOS)

After running `vagrant up`, you'll need to trust the cert:

```shell
sudo security add-trusted-cert -d -r trustRoot -k "$HOME/Library/Keychains/login.keychain" .dreambox/dreambox.crt
```

## Firefox

Firefox doesn't use the system keychain, so it's necessary to import the CA Chain file into Firefox.

The CA Chain file is copied to your project `.dreambox` directory upon creation.

Import the CA chain certificate into Firefox:

1. Open Firefox and navigate to the Preferences screen
2. Use the search field to search for "certificates"
3. Click _View Certificates_
4. Select the _Authorities_ tab
5. Click the _Import..._ button and select the `.dreambox/ca-chain.cert.pem` file
6. When presented options for permissions for this certificate, select "Trust this CA to identify websites"
