Topic bars are configured as a server socket on the same EC2 instance as `inphosite`. This socket is then bound to the `/topics/sep/` location on nginx.

# User configuration
```
sudo useradd topics
sudo usermod -g inpho topics

sudo yum install tmux gcc gcc-c++ make
```

# Installing topic explorer
```
cd /tmp
wget https://repo.continuum.io/miniconda/Miniconda2-4.3.30-Linux-x86_64.sh
bash /tmp/Miniconda2-4.3.30-Linux-x86_64.sh -b
echo 'export PATH="/home/$USER/miniconda2/bin/:$PATH"' >> ~/.bashrc
. ~/.bashrc

conda install -y pip numpy scipy scikit-learn nltk unidecode matplotlib cython pyyaml networkx wget decorator chardet pandas
pip install topicexplorer

```
*TODO:* update `conda install` to use an `environment.yml` file

# Enabling Swap
```
sudo /bin/dd if=/dev/zero of=/var/swap.1 bs=1M count=2048
sudo /sbin/mkswap /var/swap.1
sudo /sbin/swapon /var/swap.1
sudo chmod 600 /var/swap.1
```

https://stackoverflow.com/a/20890162