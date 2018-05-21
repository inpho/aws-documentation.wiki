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

mkdir /var/sep
chown sep:inpho /var/sep
echo "fs-2c877655.efs.us-east-2.amazonaws.com:/    /var/sep    nfs4 nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2 0 0" >> /etc/fstab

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
### BEGIN INIT INFO
# Provides:          topics
# Required-Stop:
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: The main topic explorer process
# Description:       The gunicorn process that receives HTTP requests
#                    from nginx
#
### END INIT INFO
#
# Author:       Jaimie Murdock <jammurdo@indiana.edu>
#
APPNAME=topics
USER=topics
PATH=/bin:/usr/bin:/sbin:/usr/sbin:/home/topics/miniconda2/bin
CHROOT=/var/topics
DAEMON=gunicorn
BIND=unix:/var/topics/topics.sock
PIDFILE=/var/run/topics.pid
LOGFILE=/var/log/topics/topics.log
ERRORLOGFILE=/var/log/topics/topics.err
WORKERS=2


. /lib/lsb/init-functions


if [ -e "/etc/default/$APPNAME" ]
then
    . /etc/default/$APPNAME
fi

case "$1" in
  start)
        #log_daemon_msg "Starting deferred execution scheduler" "$APPNAME"
        cd $CHROOT
        $DAEMON --daemon --timeout 120 --bind=$BIND --pid=$PIDFILE --workers=$WORKERS --user=$USER --log-file=$LOGFILE --chdir $CHROOT -k gevent topics:application
        #log_end_msg $?
    ;;
  stop)
        #log_daemon_msg "Stopping deferred execution scheduler" "APPNAME"
        killproc -p $PIDFILE $DAEMON
        #log_end_msg $?
    ;;
  force-reload|restart)
    $0 stop
    $0 start
    ;;
  status)
    #status_of_proc -p $PIDFILE $DAEMON && exit 0 || exit $?
    killall -0 $DAEMON && echo "Running $APPNAME" && exit 0 || exit $?
    ;;
  *)
    echo "Usage: /etc/init.d/$APPNAME {start|stop|restart|force-reload|status}"
    exit 1
    ;;
esac

exit 0

```

```
sudo mkdir /var/log/topics
sudo chown topics:root /var/log/topics
```

Run `sudo service topics start`.

# Configure nginx
Add `topics.conf`:


# Add Startup Services
The equivalent of `update-rc.d` on Amazon Linux is `chkconfig`.

```
chkconfig --add nginx
chkconfig nginx on

chkconfig --add topics
chkconfig topics on
```