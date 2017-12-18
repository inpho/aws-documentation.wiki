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

# Configuring gunicorn
```
pip install gunicorn gevent czipfile
```

Create a file `sep_topics.py`:
```
from argparse import ArgumentParser

import topicexplorer.server

parser = ArgumentParser()
topicexplorer.server.populate_parser(parser)

args = parser.parse_args(['fall2016.ini', '--no-browser'])
app = topicexplorer.server.create_app(args)
```

Test server with: `gunicorn -k gevent -w 3 --bind 0.0.0.0:8000 sep_topics:app`

