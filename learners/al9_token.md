### Interactive file access

Make certain you have [al9 set up](al9_setup.md)

Then use `htgettoken` to get a token so you can read the files you find. 

```bash
htgettoken -i dune --vaultserver htvaultprod.fnal.gov -r interactive #:8200
export BEARER_TOKEN_FILE=/run/user/`id -u`/bt_u`id -u`
export X509_CERT_DIR=/cvmfs/oasis.opensciencegrid.org/mis/certificates
```

The first time you do it it will ask you to authenticate using a web browser.

<!-- 
```output
Please use your internet browser, go to:

    https://dune-rucio.fnal.gov/auth/oidc_redirect?uXGMjOvvdH7pV9hSf6qF9bq    

and authenticate with your Identity Provider.
Copy paste the code from the browser to the terminal and press enter:
```

I entered the string from the website

```bash
YgZTGDqHQg6NOO77NsCY5J88uyIkkoZ1tRb6iTXK0j5RsX0AjA
```
-->

You should be able to read files at remote sites now. 
You may need to repeat the `htgettoken` as the interactive tokens are pretty short-lived.  Batch jobs do their own tokens. 

### Accessing rucio and justIn resources requires a bit more

You should already be set up above.  Now you can use `justIn` to get you a token.  

1. First tell `justIn` knows about you

```bash
justin time
```

The first time you do this you will get asked (after the `justin time` command)

```output
To authorize this computer to run the justin command, visit this page with your
usual web browser and follow the instructions within the next 10 minutes:
https://dunejustin.fnal.gov/authorize/XXXXX

Check that the Session ID displayed on that page is BfhVBmQ

Once you've followed the instructions on that web page, please run the command
you tried again. You won't need to authorize this computer again for 7 days.
```

Once again go to the website that appears and authenticate.  

2. After the first authentication to justIn you need to do a second justin call

```bash
justin get-token
```

You will need to do this sequence weekly as your justin access expires. 

:::::::::::::::::::: callout

## Note: 

Despite the name of this command it gets you both a token and a special X.509 proxy and it is the latter you are actually 
using to talk to rucio in these SL7 examples

:::::::::::::::::::::::::::::
