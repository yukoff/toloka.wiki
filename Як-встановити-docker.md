## Windows

1. встановіть https://git-scm.com/downloads
2. встановіть https://www.docker.com/products/docker-toolbox
3. перезавантажте
4. відкрийте Docker Quickstart Terminal

## Ubuntu 14.04 / 16.04

1. додайте репозиторій

```
sudo apt-get -y install apt-transport-https ca-certificates curl git
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```

2. встановіть docker

```
sudo apt-get update
sudo apt-get -y install docker-ce
```

3. завантажте docker-compose

```
sudo curl -o /usr/local/bin/docker-compose -L "https://github.com/docker/compose/releases/download/1.13.0/docker-compose-$(uname -s)-$(uname -m)"
sudo chmod +x /usr/local/bin/docker-compose
```

## Перевірка версії

```
docker -v
docker-compose -v
```

має бути мінімально:

```
Docker version 17.03.0-ce
docker-compose version 1.11.2
```