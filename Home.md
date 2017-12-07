Welcome to the aws-documentation wiki!

# Configuration

## SEP mirror
*User:* `ec2-user`

`~/bin/do_mirror`

## inpho
*User:* `inphosite`

*Python Environment:* Miniconda 2

```
wget https://repo.continuum.io/miniconda/Miniconda2-4.3.30-Linux-x86_64.sh
bash Miniconda2-4.3.30-Linux-x86_64.sh
conda install mysql-python sphinx

cd /var/inpho
git clone https://github.com/inpho/inpho.git
cd inpho
python setup.py develop

cd ..
git clone https://github.com/inpho/inphosite.git
cd inphosite
python setup.py develop
```
### Amazon RDS
Configure database on Amazon RDS. I migrated us from MySQL to MariaDB, which is the pure open-source fork of MySQL.

Security policy has to allow access on port 3306 to your machine.

I uploaded database from my own machine using a database connetion:

`mysql -h inpho.c1qnbhebkxsc.us-east-2.rds.amazonaws.com -P 3306 -u inpho -p seponto`


## hypershelf
*User:* `hypershelf`

*Python Environment:* Miniconda 3
