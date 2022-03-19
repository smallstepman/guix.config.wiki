```console
$ rg -e guix -e shepherd -e log .zsh_history | cut -d ";" -f 2 - | uniq | sort

# build issues
bzip2 -dc /var/log/guix/drvs/lr/30z6vkgbh949bpqh2n7ic1lxbiyz46-rust-rayon-core-1.9.1.drv.bz2
bzip2 -dc /var/log/guix/drvs/nb/a0gkjnn32zxbkbscn48601r0m9jnhh-beancount-2.3.4.drv.bz2
bzip2 -dc /var/log/guix/drvs/qd/5i99k0illqvzij57hj9vwgb1qxnflw-wine-staging-6.6.drv.bz2
bzip2 -dc /var/log/guix/drvs/qd/5i99k0illqvzij57hj9vwgb1qxnflw-wine-staging-6.6.drv.gz
gzip -dc /var/log/guix/drvs/dy/miqgg2nzm9fmmpy57iw2c56wx8mqic-flatpak-1.11.2.drv.gz
gzip -dc /var/log/guix/drvs/qd/5i99k0illqvzij57hj9vwgb1qxnflw-wine-staging-6.6.drv.gz

# system configs
cat .config/guix/system.scm | rg -e display -e linux -e nvidia -e udev
cat .config/shepherd/init.scm

# logs
cat .config/shepherd/shepherd.log
cat /var/log/guix-daemon.log
cat /var/log/guix-daemon.log.4
cat /var/log/slim-vt7.log
sudo ls  /var/log/ -l
sudo ls  /var/log/Xorg.1.log | less
sudo rm /var/log/Xorg.0.log
sudo rm /var/log/Xorg.2.log
sudo rm /var/log/Xorg.3.log
sudo cat /var/log/guix-daemon.log
sudo cat /var/log/slim-vt7.log
sudo cat /var/log/Xorg.0.log
sudo cat /var/log/Xorg.1.log
sudo cat /var/log/Xorg.1.log | curl -F 'f:1=<-' ix.io
sudo cat /var/log/Xorg.1.log | curl -F 'fO1=<-' ix.io
sudo cat /var/log/Xorg.1.log | less
sudo cat /var/log/Xorg.2.log
sudo cat /var/log/Xorg.3.log

# profiles and issues with python
git commit -m "new profile (\`plotly-profile.scm\`) made with command \`guix package --manifest=profile-plotly.scm --profile="$GUIX_EXTRA_PROFILES"/plotly/plotly\`"
git commit -m "triend bunch of stuff to build ddk-dash-docs, in the end I had to use docker. I was almost able to run it from withing guix profile, however I had to do bunch of illegal stuff, like \`pythom -m pip --upgrade pii\`, installing stuff with \`--user\` flag despite being inside the profile, installing wing \`prefix-path\` aed some others. I hope my trials have not touched the system beyond the created profile (i dont think it did since python command is unavailable unless im in the profile)"
git log
/gnu/store/16wniikmaljp7iqcvfakirjffl09y4cr-python-pip-20.2.4/bin/pip3 install --install-option="--prefix=$PREFIX_PATH" -r requirements.txt --log ./logs
/gnu/store/16wniikmaljp7iqcvfakirjffl09y4cr-python-pip-20.2.4/bin/pip3 install --install-option="--prefix=$PREFIX_PATH" -r requirements.txt --log ./logs --user
/gnu/store/16wniikmaljp7iqcvfakirjffl09y4cr-python-pip-20.2.4/bin/pip3 install --user autobahn --log ./logs
/gnu/store/16wniikmaljp7iqcvfakirjffl09y4cr-python-pip-20.2.4/bin/pip3 install --user -r requirements.txt --log ./logs
ls .guix-profile/
ls ~/.guix-profile/
ls .guix-profile/bin
ls ~/.guix-profile/bin
ls ~/.guix-profile/bin -a
ls ~/.guix-profile/bin -al
ls .guix-profile/libexec/polkit-gnome-authentication-agent-1
ls .guix-profile/share/
ls .guix-profile/share/polkit-1/
ls .guix-profile/share/polkit-1/actions/
ls .guix-profile/share/polkit-1/rules.d/
ls -la .guix-profile/bin/pkexec
mkdir -p ~/.guix-extra-profiles/plotly
pip3 install --install-option="--prefix=$PREFIX_PATH" -r requirements.txt --log ./logs
pip3 install --install-option="--prefix=$PREFIX_PATH" -r requirements.txt --log ./logs --user
pip3 install --install-option="--prefix=$PREFIX_PATH" setuptools --log ./logs
pip3 install -r requirements.txt --log ./logs
pip3 install -r requirements.txt --log ./logs --user
guix build -f guix-python-percy.scm
guix build ./guix-python-percy.scm
guix build --help
guix build -L ./guix-python-percy.scm python-percy
guix build -L guix-python-percy.scm python-percy
guix build -L ./ python-percy
GUIX_EXTRA_PROFILES=$HOME/.guix-extra-profiles\
GUIX_PROFILE="/home/m/.guix-extra-profiles/plotly/plotly"\
GUIX_PROFILE="/home/m/.guix-profile"\
export PREFIX_PATH=$HOME/.python_guix/$PYTHONHASH


# packages
guix import pypi dash
guix import pypi dash -r
guix install
guix install alacritty
guix install anki
guix install arandr
guix install autorandr
guix install beancount
guix install cairo
guix install clang
guix install cloc
guix install cmake
guix install cona
guix install conda
guix install curl
guix install dxvk
guix install dxvk
guix install dxvk@1.5.5
guix install dxvk@1.9
guix install dxvk@1.9
guix install dxvk@1.9
guix install dxvk@1.9
guix install dxvk-next
guix install dxvk@next
guix install emacs-native-comp
guix install fd
guix install font-jetbrains-mono
guix install gcc:lib
guix install gcc-toolchain
guix install gcc-toolchain:lib
guix install gh
guix install gparted
guix install graphviz xdot
guix install gzip
guix install --help
guix install i3status-rust
guix install kmonad
guix install libc
guix install libstdc
guix install libstdc++
guix install libtool
guix install libvterm emacs-vterm emacs-guix
guix install light
guix install ligth
guix install lxrandr autorandr
guix install make
guix install  mangohud
guix install mesa
guix install net-tools
guix install network-manager-qt
guix install networkmanager-qt
guix install node
guix install nvda
guix install nvidia-libs
guix install perl
guix install plantuml
guix install poetry
guix install polkit
guix install polkit
guix install polkit-gnome
guix install polkit-gnome\ \ \ \ \ \ \ \
guix install polkit-gnome polkit
guix install polkit-qt
guix install polybar
guix install python
guix install python3
guix install "python-autobahn"
guix install "python-click@7"
guix install python-pipenv
guix install ranger
guix install rofi
guix install rust
guix install rust-battery
guix install rust-battery:battop
guix install rust-battery:cli
guix install rust-battery:gui
guix install rust-battery:top
guix install rust-cargo
guix install rust-rand
guix install rust-rayon-core
guix install sniffglue\
guix install steam
guix install steam-nvidia
guix install stow
guix install syncthing
guix install thunar
guix install ungoogled-chromium
guix install ungoogled-chromium nyxt
guix install unzip
guix install  vkd3d
guix install vkd3d
guix install vulkan-loader
guix install vulkan-loader dxvk mangohud mesa-headers  vkd3d nvda
guix install vulkan-loader mesa-headers
guix install wine64-staging
guix install wine-staging-patchset-data
guix install wmbattery
guix install xbacklight
guix install xrandg
guix install xrandr
guix install xset
guix intall mesa
guix intall polkit
guix package --help
guix package --help
guix package --help | rg ver
guix package -I
guix package -I linux
guix package -I=linux
guix package -I | rg linux
guix package -I | rg rust
guix package --list-profiles\
guix package --manifest=~/profile-plotly.scm --profile="$GUIX_EXTRA_PROFILES"/plotly/plotly\
guix package --manifest=profile-plotly.scm --profile="$GUIX_EXTRA_PROFILES"/plotly/plotly\
guix package --manifest=profile-plotly.scm --profile=t
guix package | rg ver
guix package --search=conda\
guix package --search-paths -p "/home/m/.guix-extra-profiles/plotly/plotly"
guix package -V
guix remove beancount
guix remove conda
guix remove emacs
guix remove  emacs-native-comp
guix remove gcc-toolchain
guix remove polkit
guix remove polkit-gnome
guix remove python
guix remove python-chardet
guix search activity watch
guix search alight
guix search anki
guix search audio record
guix search audio recorder
guix search aw
guix search battery
guix search battery top
guix search battop
guix search binance
guix search biopython
guix search btop
guix search c lib std
guix search cloc
guix search c std
guix search discord
guix search doom
guix search dot
guix search du-dust
guix search dunst
guix search dust
guix search dxvk
guix search dxvk
guix search dxvk
guix search dxvk@1.5.5
guix search dxvk-next
guix search emacs application
guix search emacs application framework
guix search emacs crypto
guix search emacs eaf
guix search emacs-native-comp
guix search emacs next
guix search emacs-ng
guix search emacs xwidgets
guix search fatfs
guix search gcc
guix search google auth
guix search google auth python
guix search graphviz do
guix search howdy
guix search i3 status
guix search i915
guix search jetbrains
guix search  jupyter
guix search jupytext
guix search latex
guix search ld
guix search ldconfig
guix search lean
guix search lib32stdc++6\
guix search libstd
guix search libstdc
guix search libstdc++
guix search light
guix search linux
guix search lswh
guix search manictime
guix search mkexfatfs
guix search netstat
guix search networkmanager
guix search nm
guix search nvda
guix search nvidia
guix search nvidia-xconfig
guix search openvpn
guix search orjson
guix search parmed
guix search pipx
guix search polkit
guix search polkit gnome
guix search pybtop
guix search python
guix search python jupyter
guix search python jupytext
guix search python plotly dash
guix search python poetry
guix search python pyenv
guix search python setuptools
guix search python tox
guix search python-validity
guix search rand
guix search randr
guix search rayon
guix search rescuetime
guix search rofi
guix search rust
guix search rust analyzer
guix search rust-analyzer
guix search rust dust
guix search rust jupyter
guix search rust nightly
guix search rustup
guix search ryst
guix search setup_dxvk
guix search solana
guix search spacemacs
guix search steam nvidia
guix search tar gz
guix search tbz
guix search thunar
guix search toml
guix search top
guix search validity
guix search ventoy
guix search vulkan
guix search vulkan --help
guix search vulkan name
guix search wakatime
guix search wine
guix search wine staging
guix search xbacklight
guix search xconfig
guix search xset
guix show python-xyz




# services
ps | rg shepherd
shepherd
shepherd &
sudo shepherd &
shepherd --pid
shepherd restart

# meta
source git-get-guix-changes.sh
sudo chmod u+s .guix-profile/bin/pkexec

# system
sudo guix system reconfigure ~/.config/guix/system.scm
guix describe
guix environment --ad-hoc
guix environment --ad-hoc apaksp
guix environment --ad-hoc arandr
guix environment --ad-hoc curl
guix environment --ad-hoc ecasound
guix environment --ad-hoc gparted
guix environment --ad-hoc lf -- lf
guix environment --ad-hoc node
guix environment --ad-hoc ranger -- ranger
guix environment --ad-hoc transmission:gui
guix environment --ad-hoc transmission:gui -- transmission
guix environment --ad-hoc transmission -- transmission
guix environment --ad-hoc xrandr
guix gc
guix graph
guix graph --help
guix graph --list-backends
guix graph steam
guix graph steam | dot
guix graph steam | dot -Tpdf > dag.pdf\
guix graph steam | xdot
guix graph steam | xdot -
guix system
guix system --help
guix system image
guix system image --help
guix system image img.iso
guix system image -t=iso
guix system image -t=iso img.iso
guix system shepherd-graph
guix system shepher-graph
guix upgrade
guix pull
guix reinstall


# ?
virt-login-shell
```