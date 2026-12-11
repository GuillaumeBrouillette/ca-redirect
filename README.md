# ca-redirect

GitHub Pages site for `guillaumebrouillette.ca`. Every page redirects to the same path on `https://guillaumebrouillette.com`.

- `index.html` handles the root of the domain.
- `404.html` handles every other path, so `guillaumebrouillette.ca/a/b` goes to `guillaumebrouillette.com/a/b`.
- `CNAME` sets the custom domain.

DNS for `guillaumebrouillette.ca` (Namecheap, Advanced DNS):

| Type | Host | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | guillaumebrouillette.github.io. |
