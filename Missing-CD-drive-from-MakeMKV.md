If makeMKV does not automatically find your CD/DVD drive, you can try the below solution:  

```
su root
Enter your Password
echo sg > /etc/modules-load.d/sg.conf
modprobe sg
Exit
```

Alternative solution
```
sudo usermod -a -G cdrom <your user name>
```