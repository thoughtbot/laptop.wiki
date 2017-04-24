Put your personal customizations in `~/.laptop.local`.
Write your customizations such that they can be run safely more than once.

`brew_install_or_upgrade`, `fancy_echo` and other functions from
[`mac`][mac] are available for use in ~/.laptop.local.

[mac]: https://github.com/thoughtbot/laptop/blob/master/mac

Below are some example functions written by the community.

## Git

```bash
git_clone_or_pull() {
  local REPOSRC=$1
  local LOCALREPO=$2
  local LOCALREPO_VC_DIR=$LOCALREPO/.git
  if [[ ! -d "$LOCALREPO_VC_DIR" ]]; then
    git clone --recursive $REPOSRC $LOCALREPO
  else
    pushd $LOCALREPO
    git pull $REPOSRC && git submodule update --init --recursive
    popd
  fi
}
```