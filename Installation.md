How to install beehive with mininet on a new machine (or VM)
	
Run this list of command:
```
sudo apt-get install git
git clone git://github.com/mininet/mininet
cd mininet
git tag 
git checkout -b 2.2.1 2.2.1 
cd ..
mininet/util/install.sh -a
wget https://storage.googleapis.com/golang/go1.5.3.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.5.3.linux-amd64.tar.gz
echo "export PATH=$PATH:/usr/local/go/bin" >> ~/.bashrc
echo "export GOPATH=$HOME/work" >> ~/.bashrc
source ~/.bashrc
mkdir ~/work
go get github.com/kandoo/beehive
cd ~/work/src/github.com/kandoo/beehive
git clone https://github.com/g2minhle/bee-reallocation-beehive-2016
```

The script to run cluster of the beehive is at:
``` 
~/work/src/github.com/kandoo/beehive/bee-reallocation-beehive-2016/beehive.py
```

Beehive project will be at:
```
~/work/src/github.com/kandoo/beehive
```
	
Mininet will be at the current folder of installation	