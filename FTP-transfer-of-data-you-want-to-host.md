## Temporarily change Permission of /var/www to 777

```
pi@unvtportable:/var/www $ sudo chmod 777 -R .
pi@unvtportable:/var/www $ ls -al
total 12
drwxrwxrwx  3 root root 4096 Jan 15 10:16 .
drwxr-xr-x 12 root root 4096 Jan 15 10:16 ..
drwxrwxrwx  2 root root 4096 Jan 15 10:16 html
```

## SFTP data transfer with Cyberduck

Connect to unvtportable.local via SFTP (port 22) using Cyberduck

* Connect to unvtportable.local
* Account: pi
* Password: unvt

![image](https://user-images.githubusercontent.com/51436920/198647305-6ec5691c-0811-4bc0-b3f7-d44ab1cb77b4.png)

