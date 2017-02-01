
Let's say that you have two services as follows:

#### Service A
```
$ cat /etc/systemd/system/a.service 
[Unit]
Description=Service A

[Service]
Type=oneshot
RemainAfterExit=true
ExecStart=/opt/a/bin/start.sh
ExecStop=/opt/a/bin/stop.sh



[Install]
WantedBy=multi-user.target
```


#### Service B
```
$ cat /etc/systemd/system/b.service 
[Unit]
Description=Service B
Requires=a.service
After=a.service

[Service]
Type=oneshot
RemainAfterExit=true
ExecStart=/opt/b/bin/start.sh
ExecStop=/opt/b/bin/stop.sh



[Install]
WantedBy=multi-user.target

```

Service B requires Service A. If you start B then A will start as well.
Also on reboot. Service B will shutdown first and Service A will shutdown second. 
A will start before B. B will shutdown before A.

#### Sample session
```
[root@localhost vagrant]# systemctl start b
[root@localhost vagrant]# reboot

Connection to 127.0.0.1 closed by remote host.
Connection to 127.0.0.1 closed.

# Log back in
$ vagrant ssh node0
Last login: Wed Feb  1 01:33:46 2017 from 10.0.2.2

# Show that B gets stopped before A
[vagrant@localhost ~]$ cat /opt/b/stop.txt
B STOPPED Wed Feb  1 01:37:18 UTC 2017
[vagrant@localhost ~]$ cat /opt/a/stop.txt
A STOPPED Wed Feb  1 01:37:20 UTC 2017

# Show that A gets started before B
[vagrant@localhost ~]$ cat /opt/a/start.txt
A STARTED Tue Jan 31 16:09:16 UTC 2017
[vagrant@localhost ~]$ cat /opt/b/start.txt
B STARTED Tue Jan 31 16:09:18 UTC 2017
```


#### Start.sh Stop.sh for A and B service 
```
[vagrant@localhost ~]$ cat /opt/a/bin/start.sh 
#!/bin/bash
sleep 1
export TS=`date`
echo "A STARTED $TS" >> /opt/a/start.txt
sleep 1

[vagrant@localhost ~]$ cat /opt/a/bin/stop.sh 
#!/bin/bash
sleep 1
export TS=`date`
echo "A STOPPED $TS" >> /opt/a/stop.txt
sleep 1

[vagrant@localhost ~]$ cat /opt/b/bin/start.sh 
#!/bin/bash
sleep 1
export TS=`date`
echo "B STARTED $TS" >> /opt/b/start.txt
sleep 1

[vagrant@localhost ~]$ cat /opt/b/bin/stop.sh 
#!/bin/bash
sleep 1
export TS=`date`
echo "B STOPPED $TS" >> /opt/b/stop.txt
sleep 1

```