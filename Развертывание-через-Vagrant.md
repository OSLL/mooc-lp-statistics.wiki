## Подготовка среды

<pre>
wget https://releases.hashicorp.com/vagrant/1.8.1/vagrant_1.8.1_x86_64.deb
sudo dpkg -i vagrant_1.8.1_x86_64.deb
vagrant plugin install vagrant-docker</pre>

Установка Docker https://docs.docker.com/engine/installation/linux/ubuntulinux/


## Развертывание

<pre>cd _repo_root_
vagrant up --provider=docker</pre>

## Использование

Поднятая виртуальная машина будет доступна на http://localhost:10000/.