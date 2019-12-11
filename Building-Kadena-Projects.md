# Building With Nix

Go to https://nixos.org/nix/, click the "Get Nix" link, and follow the instructions.

When this is finished, you need to add the following line to your shell startup file:

```
. $HOME/.nix-profile/etc/profile.d/nix.sh
```

If you are using macOS and don't know how to do this, you are probably using the bash shell running this command should add it properly:

```
echo ". $HOME/.nix-profile/etc/profile.d/nix.sh" >> ~/.bash_profile
```

If you are using a different shell, change `.bash_profile` to the appropriate startup script for your shell.

After you have installed nix, if the `/etc/nix` directory does not exist, create it (as root).  Then put the following lines in your `/etc/nix/nix.conf` file:

```
substituters = http://nixcache.kadena.io https://nixcache.reflex-frp.org https://cache.nixos.org/
trusted-public-keys = kadena-cache.local-1:8wj8JW8V9tmc5bgNNyPM18DYNA1ws3X/MChXh1AQy/Q= ryantrinkle.com-1:JJiAKaRv9mWgpVAz8dwewnZe0AzzEAzPkagE9SP5NWI= cache.nixos.org-1:6NCHdD59X431o0gWypbMrAURkbJ16ZPMQFGspcDShjY=
```

## Restarting the Nix Daemon

In older versions of Nix, instead of `substituters` and `trusted-public-keys`, use `binary-caches` and `binary-cache-public-keys` respectively.

If you installed Nix in multi-user mode or are running an older version, you may need to restart nix-daemon to make your `nix.conf` changes take effect.  To figure out whether Nix is running in multi-user or single-user mode run this command:

```
ps aux | grep nix-daemon
```

If you see only one line (the grep command that you just ran), then you are
using single-user mode and you don't have to do anything else. If you see a
nix-daemon line, then you are using multi-user mode and you need to restart the
nix daemon.  Do this as follows.

On Mac:

```
sudo launchctl stop org.nixos.nix-daemon
sudo launchctl start org.nixos.nix-daemon
```

On Linux:

```
sudo systemctl restart nix-daemon.service
```

## Building

Once you've done this, run the following from the project directory that you
cloned:

```
nix-build
```

If you installed everything properly, you should see a bunch of lines that say
`copying path...` which tells you that pre-built artifacts are being
successfully downloaded from the cache. This process should take no more than
10-15 minutes on a reasonably fast internet connection. If it takes
substantially longer than that, you probably made a mistake in the above Nix
setup.

