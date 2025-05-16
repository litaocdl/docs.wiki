1. Install brew https://brew.sh/

2. item2 and oh-my-zsh

https://ohmyz.sh/

3. brew install bash
- make sure bash is v5.0 and above

4. brew install go \
   kind \
   golangci/tap/golangci-lint \
   goreleaser

5. brew install jq \
    yq \ 
    make \
    coreutils \
    diffutils \
    findutils \
    git \
    gpg \
    gnu-getopt \
    gnu-sed \
    gnu-tar \
    pandoc \
    zlib 

6. docker tools
 - docker desktop
install docker desktop 
https://www.docker.com/
https://kind.sigs.k8s.io/docs/user/quick-start/#settings-for-docker-desktop


7. k8s tools

 - kubectl 
https://kubernetes.io/docs/tasks/tools/install-kubectl-macos/ 

 - kustomize 
 - sterm
 - kubectx https://github.com/ahmetb/kubectx
 - edit-status https://github.com/ulucinar/kubectl-edit-status
   
   ```
     kubectl krew update
     kubectl krew install edit-status
   ```

 

8. installation tools

- krew  https://krew.sigs.k8s.io/
https://krew.sigs.k8s.io/docs/user-guide/setup/install/


9. python 

- install pyenv
https://medium.com/marvelous-mlops/the-rightway-to-install-python-on-a-mac-f3146d9d9a32

brew install pyenv pyenv-virtualenv

```
eval "$(pyenv init -)"
if which pyenv-virtualenv-init > /dev/null; then eval "$(pyenv virtualenv-init -)"; fi
```

- check support python and install one 

pyenv install -l
pyenv install 3.12.0

- check installed version 
pyenv versions

- create the virsual env and use
pyenv virtualenv 3.12.0 py312
pyenv local py312

- delete the python env
pyenv virtualenv-delete py312
