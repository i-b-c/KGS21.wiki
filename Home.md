`vi ~/.ssh/config`

```
Host github-KGS21
    HostName github.com
    User mitselek
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

`git remote add mitselek git@github-KGS21:i-b-c/KGS21.git`
`git push mitselek`