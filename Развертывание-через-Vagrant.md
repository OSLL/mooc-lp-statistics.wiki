## Подготовка среды

`wget https://releases.hashicorp.com/vagrant/1.8.1/vagrant_1.8.1_x86_64.deb`
`sudo dpkg -i vagrant_1.8.1_x86_64.deb`
`vagrant plugin install vagrant-docker`

Установка Docker https://docs.docker.com/engine/installation/linux/ubuntulinux/


## Развертывание

`cd <repo_root>`
`vagrant up --provider=docker`

## Использование

Поднятая виртуальная машина будет доступна на http://localhost:10000/.