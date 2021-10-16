## Packages

Useful Homebrew packages:

- checkbashisms
- get-woke/tap/woke
- hadolint
- prettier
- shellcheck

Useful NPM packages:

- cspell
- dockerfilelint
- editorconfig
- markdown-link-check

## Dockerfile examples

```Dockerfile
COPY brew.txt .
RUN cat brew.txt | \
    xargs brew install
```


```Dockerfile
COPY npm.txt .
RUN npm install -g npm && \
    cat npm.txt | \
    xargs npm install -g --verbose --prefer-dedupe
```