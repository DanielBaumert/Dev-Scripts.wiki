## Generation
```bash
> ssh-keygen -t ed25519 -C "your_email@example.com" 
```
> If system not support 
> ```bash
> > ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
> ```

- ``-C`` stands for comments

## regist

Copy the content from the ``[name].pub`` to your clipboard.

## config
```
Host [website.domain with sub]
  HostName [website.domain with sub]
  User git
  PreferredAuthentications publickey
  IdentityFile ~/.ssh/[key-file]
```