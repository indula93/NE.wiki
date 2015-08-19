Welcome to the NE wiki!

level 0 > 1

ssh bandit0@bandit.labs.overthewire.org
cat readme
boJ9jbbUNNfktd78OOpsqOltutMc3MY1


level 1 > 2

ssh bandit1@bandit.labs.overthewire.org
ls (we have to specify, cant put like cat -)
cat ./-
CV1DtqXWVFXTvM2F0k09SHz0YwRINYA9


level 2 > 3

ssh bandit2@bandit.labs.overthewire.org
ls
spaces in this filename
cat spaces\ in\ this\ filename
UmHadQclWmgdLOKQ3YNgjWxGoRMb5luK


level 3 > 4

bandit3@bandit.labs.overthewire.org
ls(contain inhere)
cd inhere/
ls -al
cat .hidden
pIwrPrtPN36QITSp3EQaw936yaFoFgAB


level 4 > 5

bandit4@bandit.labs.overthewire.org
pIwrPrtPN36QITSp3EQaw936yaFoFgAB
ls (contain inhere)
cd inhere/
ls -al
cat ./-file07
koReBOKuIDDepwhWk7jZC0RTdopnAYKh

level 5 > 6

bandit5@bandit.labs.overthewire.org
ls (contain inhere)
cd inhere/
ls
(maybehere00  maybehere03  maybehere06  maybehere09  maybehere12
maybehere15  maybehere18
maybehere01  maybehere04  maybehere07  maybehere10  maybehere13
maybehere16  maybehere19
maybehere02  maybehere05  maybehere08  maybehere11  maybehere14  maybehere17)

----->file is 1033bytes as given
so we can find it

find ./ -type f -size 1033c gives us output as ./maybehere07/.file2
cat ./maybehere07/.file2
DXjZPULLxYr17uwoI01bNLQbtFemEgo7


level 6 > 7

bandit6@bandit.labs.overthewire.org
given than 33 bytes and in the server so we can find it
ls (doesnt have anything)
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
gives us /var/lib/dpkg/info/bandit7.password
cat /var/lib/dpkg/info/bandit7.password
HKBPTKQnIay4Fw76bEy8PVxKEDQRKTzs

level 7 > 8

bandit7@bandit.labs.overthewire.org
given that data.txt and word millionth
ls (consist of data.txt)
cat data.txt  | grep millionth
gives us
millionth       cvX2JJa4CFALtqS87jk27qwqGhBM9plV


level 8 > 9

bandit8@bandit.labs.overthewire.org
ls
sort data.txt | uniq -u
UsvVyFSfZZWbi6wgC7dAFyFuR6jQQUhR


levle 9 >10

bandit9@bandit.labs.overthewire.org
strings data.txt | grep =
epr~F=K
7?YD=
?M=HqAH
/(Ne=
C=_"
I========== the6
z5Y=
`h(8=`
n\H=;
========== password
========== ism
N$=&
l/a=L)
f=C(
========== truKLdjsbJ5g7yyJ2X2R0o3a5HQJFuLk
ie)=5e
password - truKLdjsbJ5g7yyJ2X2R0o3a5HQJFuLk


level 10 > 11

bandit10@bandit.labs.overthewire.org
ls
base64 -d data.txt
The password is IFukwKGsFW8MOq3IRFqrxE1hxTNEbUPR


Level 11 > 12
bandit3@bandit.labs.overthewire.org
ls
cat data.txt | tr '[A-Za-z]' '[N-ZA-Mn-za-m]'
The password is 5Te8Y4drgCRfCx8ugdwuEX8KFC6k2EUu


Level 12 > 13

bandit12@bandit.labs.overthewire.org
ls
mkdir /tmp/chamath
cd /tmp/chamath
cat ~/data.txt | xxd -r > ./data
file data
"data: gzip compressed data, was "data2.bin", from Unix, last
modified: Fri Nov 14 10:32:20 2014, max compression"
mv data{,.gz}
gunzip data.gz
file data
"data: bzip2 compressed data, block size = 900k"
mv data{,.bz2}
bzip2 -d data.bz2
"data: gzip compressed data, was "data4.bin", from Unix, last
modified: Fri Nov 14 10:32:20 2014, max compression"
mv data{,.gz}
gunzip data.gz
"data: POSIX tar archive (GNU)"
tar xvf data data5.bin
file data5.bin
"data5.bin: POSIX tar archive (GNU)"
tar xvf data5.bin data6.bin
file data6.bin
"data6.bin: bzip2 compressed data, block size = 900k"
mv data6{.bin,.bz2}
bzip2 -d data6.bz2
ls
data5.bin  data6
file data6
data6: POSIX tar archive (GNU)
tar xvf data6 data8.bin
file data8.bin
"data8.bin: gzip compressed data, was "data9.bin", from Unix, last
modified: Fri Nov 14 10:32:20 2014, max compression"
mv data8{.bin,.gz}
gunzip data8.gz
ls
file data8
cat dat8
"The password is 8ZjyCRiBWFYkneahHwxCv3wb2a1ORpYL"


13 > 14

bandit13@bandit.labs.overthewire.org
ls
cat sshkey.private
ssh -i ./sshkey.private bandit14@localhost
"Could not create directory '/home/bandit13/.ssh'.
The authenticity of host 'localhost (127.0.0.1)' can't be established.
ECDSA key fingerprint is 05:3a:1c:25:35:0a:ed:2f:cd:87:1c:f6:fe:69:e4:f6.
Are you sure you want to continue connecting (yes/no)? "
yes
cat /etc/bandit_pass/bandit14
4wcYUJFw0k0XLShlDzztnTBHiqxU3b3e

14>15

bandit3@bandit.labs.overthewire.org
echo `cat /etc/bandit_pass/bandit14` | nc localhost 30000
Correct!
BfMYroe26WYalil77FoDi9qh59eK5xNr

15 > 16

bandit15@bandit.labs.overthewire.org
echo `cat /etc/bandit_pass/bandit15` | openssl s_client -connect localhost:30001
echo `cat /etc/bandit_pass/bandit15` | openssl s_client -connect
localhost:30001 -quiet
depth=0 CN = localhost
"verify error:num=18:self signed certificate
verify return:1
depth=0 CN = li190-250.members.linode.com
verify return:1
Correct!
cluFn7wTiGryunymYOu4RcffSxQluehd"

15 > 16

bandit15@bandit.labs.overthewire.org
nmap -p31000-32000 localhost -sV
31518 or 31790 might be correct
echo `cat /etc/bandit_pass/bandit16` | openssl s_client -connect
localhost:31518 -quiet
depth=0 CN = localhost
"verify error:num=18:self signed certificate
verify return:1
depth=0 CN = localhost
verify return:1
cluFn7wTiGryunymYOu4RcffSxQluehd" so its 31790

echo `cat /etc/bandit_pass/bandit16` | openssl s_client -connect
localhost:31790 -quiet
mkdir -p /tmp/key/
cd /tmp/key/
touch sshkey.private
vim sshkey.private

16 > 17

ssh -i ./sshkey.private bandit17@localhost
"Could not create directory '/home/bandit16/.ssh'.
The authenticity of host 'localhost (127.0.0.1)' can't be established.
ECDSA key fingerprint is 05:3a:1c:25:35:0a:ed:2f:cd:87:1c:f6:fe:69:e4:f6.
Are you sure you want to continue connecting (yes/no)? "
yes
ls
diff passwords.new passwords.old
42c42
< kfBf3eYk5BPBRzwjqutbbfE887SVc5Yd
---
> BS8bqB1kqkinKJjuxL6k072Qq9NRwQpR


17 > 18

bandit17@bandit.labs.overthewire.org
ssh -t bandit18@bandit.labs.overthewire.org /bin/sh
pwd - kfBf3eYk5BPBRzwjqutbbfE887SVc5Yd
ls
cat readme
IueksS7Ubh8G3DCwVzrTd8rAVOwq3M5x


18 > 19

bandit18@bandit.labs.overthewire.org
ls
./bandit20-do
./bandit20-do 0
./bandit20-do cat /etc/bandit_pass/bandit2
cat: /etc/bandit_pass/bandit2: Permission denied
./bandit20-do cat /etc/bandit_pass/bandit20
GbKksEFF4yrVs6il55v6gwY5aVje5f0j


20 > 21

bandit20@bandit.labs.overthewire.org
echo "GbKksEFF4yrVs6il55v6gwY5aVje5f0j" |nc -l 1337 &
./suconnect 1337 another terminal
"Read: GbKksEFF4yrVs6il55v6gwY5aVje5f0j
Password matches, sending next password"
gE269g2h3mw3pwgrj0Ha9Uoqen1c9DGr


21 > 22

bandit21@bandit.labs.overthewire.org
cd /etc/cron.d
ll
cat /usr/bin/cronjob_bandit22.sh
"#!/bin/bash
chmod 644 /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
cat /etc/bandit_pass/bandit22 > /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv"
cat /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
Yk7owGAcWjwMVRwrTesJEwB7WVOiILLI


22 > 23

bandit22@bandit.labs.overthewire.org
cat /etc/cron.d/cronjob_bandit23
"* * * * * bandit23 /usr/bin/cronjob_bandit23.sh  &> /dev/null"
cat /usr/bin/cronjob_bandit23.sh
"#!/bin/bash

myname=$(whoami)
mytarget=$(echo I am user $myname | md5sum | cut -d ' ' -f 1)

echo "Copying passwordfile /etc/bandit_pass/$myname to /tmp/$mytarget"

cat /etc/bandit_pass/$myname > /tmp/$mytarget
"
echo I am user bandit23 | md5sum | cut -d ' ' -f 1
8ca319486bfbbc3663ea0fbe81326349
cat /tmp/8ca319486bfbbc3663ea0fbe81326349
jc1udXuA1tiHqjIsL8yaapX5XIAI6i0n


23 > 24

bandit23@bandit.labs.overthewire.org
cd /etc/cron.d
cat cronjob_bandit24
cat /usr/bin/cronjob_bandit24.sh
mkdir -p /tmp/level24
cd /tmp/level24
vim sp.sh
"#!/bin/sh
cat /etc/bandit_pass/bandit24 >> /tmp/level24/bandit24
touch /tmp/level24/ok"
chmod 777 sp.sh
cp sp.sh /var/spool/bandit24/
ls
"bandit24  ok  sp.sh"
UoMYTrfrBFHyQXmg6gzctqAwOmw1IohZ

24 > 25

bandit24@bandit.labs.overthewire.org
nc localhost 30002
vim new.sh
"#!/bin/bash
 
BANDIT24_PASSWORD=UoMYTrfrBFHyQXmg6gzctqAwOmw1IohZ
LAST_NUM_FILE="/tmp/cm/last"
LAST_NUM=`cat /tmp/cm/last`
RESULTS_FILE="/tmp/cm/results"
MAX_PIN=9999
SERVICE_HOST="localhost"
SERVICE_PORT=30002
 
for i in `seq $LAST_NUM $MAX_PIN`;
do
        echo $i > $LAST_NUM_FILE
        echo "Attempting login with PIN $i..."
        printf "$BANDIT24_PASSWORD %04d\n" $i | nc $SERVICE_HOST $SERVICE_PORT >> $RESULTS_FILE
        RESULTS=`sort $RESULTS_FILE | uniq -u`
        if [ ${#RESULTS} -gt 2 ] && [ $i != "1" ]; then
                echo "PIN is $i"
                echo $RESULTS
                exit
        fi
done"
Attempting login with PIN 5667...
Attempting login with PIN 5668...
Attempting login with PIN 5669...
PIN is 5669
Correct! The password of user bandit25 is uNG9O58gUE7snukf3bvZ0rxhtnjzSGzG

25 > 26

ssh -i ~/ bandit26@localhost
grep bandit26 /etc/passwd
"bandit26:x:11026:11026:bandit level 26:/home/bandit26:/usr/bin/showtext"
cat /usr/bin/showtext
"#!/bin/sh
more ~/text.txt
exit 0"
checked "man" manual with code man more
ssh -i ~/ bandit26@localhost 
:r /etc/bandit_pass/bandit26
5czgV9L3Xx8JPOyRbXh6lQbmIOWvPT6Z



