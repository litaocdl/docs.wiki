1. Install brew https://brew.sh/

2. item2 and oh-my-zsh

https://ohmyz.sh/
config and theme:  
https://github.com/romkatv/powerlevel10k

3. install application using brew

brew install bash
- make sure bash is v5.0 and above

   brew install go \
   kind \
   golangci/tap/golangci-lint \
   goreleaser

   brew install jq \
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
    zlib \
    pinentry-mac \
    qemu

sign git
https://www.merikan.com/2019/05/how-to-sign-git-commits/

4. docker tools
 - docker desktop
install docker desktop 
https://www.docker.com/
https://kind.sigs.k8s.io/docs/user/quick-start/#settings-for-docker-desktop


5. k8s tools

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

 

6. installation tools

- krew  https://krew.sigs.k8s.io/
https://krew.sigs.k8s.io/docs/user-guide/setup/install/


7. python 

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
