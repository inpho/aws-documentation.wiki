# Configure hypershelf server
Hypershelf.org will use Apache instead of nginx.

```
useradd inpho
useradd sep
useradd topics
usermod -g inpho topics
usermod -g inpho sep

yum install -y gcc gcc-c++ make redhat-lsb-core
yum install -y tmux htop

mkdir -p /var/topics
chown topics:inpho /var/topics
chmod 775 /var/topics

fallocate -l 2G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile

echo "/swapfile   none    swap    sw    0   0" >> /etc/fstab
echo "vm.swappiness = 10" >> /etc/sysctl.conf
sysctl -p
```

# Install topicexplorer
As `topics` user:
```
cd /tmp
wget https://repo.continuum.io/miniconda/Miniconda2-4.3.30-Linux-x86_64.sh
bash /tmp/Miniconda2-4.3.30-Linux-x86_64.sh -b
echo 'export PATH="/home/$USER/miniconda2/bin/:$PATH"' >> ~/.bashrc
. ~/.bashrc

conda install -y pip numpy scipy scikit-learn nltk unidecode matplotlib cython pyyaml networkx wget decorator chardet pandas
pip install topicexplorer
```

# Download models from S3:

## Configure `aws` CLI tool
1. Create new user with Programmatic Access and S3 credentials in IAM.
2. Run `aws configure`
3. Copy keys into prompts.

## Download models.
```
aws s3 cp s3://hypershelf/TJCombo.tez .
```

# Import models
```
cd /var/topics
```
1. Create a `data/NAME` dir
2. `topicexplorer import /tmp/jefferson.tez`
3. `ln -s` the config file in `data` to `config/NAME.ini`

# Configure nginx
```
sudo yum -y install nginx
```
As `topics`:
```
pip install gunicorn gevent czipfile
```

## Configure topics service
```

```

```
sudo mkdir /var/log/topics
sudo chown topics:root /var/log/topics