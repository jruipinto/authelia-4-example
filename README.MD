# Authelia example

## Requirements
- podman
- podman compose
- justfile
- secretspec


## Quick start

Create a `.env` file with all variables described in `secretspec.toml` and populate dumb values (to be safe).

Import those variables to your keychain, running:
```sh
secretspec import dotenv://.env
```
Now you can delete the `.env` file, go to your keychain and replace the dumb values with the actual secret values, there.

If you're running a linux distro, you may have to edit `/etc/hosts` file to add the hostnames used, like this example:
```txt
127.0.0.1 example.local auth.example.local app.example.local
```

Double check `./settings/configuration.yml` and `./settings/users.yml` to ensure the cookie domain is correct and to generate new user password hash.

Next, start the authelia example (with following command) and go to your browser to verify (you may be requested to accept insecure SSL certificates)
```sh
just start
```

Open in browser eg: `https://app.example.local`

This was tested in Fedora 43