## Задание 1

Устанавлеваем lynis и проводим аудит:

```
┌──(deathpod㉿kali)-[~]
└─$ sudo apt install -y lynis

┌──(deathpod㉿kali)-[~]
└─$ sudo lynis audit system

 - Software:
    - apt-listbugs                                            [ Not Installed ]
    - apt-listchanges                                         [ Not Installed ]
    - needrestart                                             [ Not Installed ]
    - fail2ban                                                [ Not Installed ]
```

Исправляем рекомендацию и повторно проводим аудит:

```
┌──(deathpod㉿kali)-[~]
└─$ sudo apt install -y apt-listbugs apt-listchanges needrestart fail2ban

┌──(deathpod㉿kali)-[~]
└─$ sudo lynis audit system
- Software:
    - apt-listbugs                                            [ Installed and enabled for apt ]
    - apt-listchanges                                         [ Installed and enabled for apt ]
    - needrestart                                             [ Installed ]
    - fail2ban                                                [ Installed with jail.conf ]
```

## Задание 2

```
┌──(deathpod㉿kali)-[~]
└─$ sudo lynis audit system --test-from-group kernel

- Authentication:
    - PAM (Pluggable Authentication Modules):
      - libpam-tmpdir                                         [ Not Installed ]

- Checking default runlevel                                 [ runlevel 5 ]
  - Checking CPU support (NX/PAE)
    CPU support: PAE and/or NoeXecute supported               [ FOUND ]
  - Checking kernel version and release                       [ DONE ]
  - Checking kernel type                                      [ DONE ]
  - Checking loaded kernel modules                            [ DONE ]
      Found 98 active modules
  - Checking Linux kernel configuration file                  [ FOUND ]
  - Checking default I/O kernel scheduler                     [ NOT FOUND ]
  - Checking for available kernel update                      [ OK ]
  - Checking core dumps configuration
    - configuration in systemd conf files                     [ DEFAULT ]
    - configuration in /etc/profile                           [ DEFAULT ]
    - 'hard' configuration in /etc/security/limits.conf       [ ENABLED ]
    - 'soft' configuration in /etc/security/limits.conf       [ DISABLED ]
    - Checking setuid core dumps configuration                [ DISABLED ]
  - Check if reboot is needed                                 [ NO ]
```

Устанавливаем libpam и создаём файл 99-disable-coredump.conf, добавляе строки, указанные ниже:

```
┌──(deathpod㉿kali)-[~]
└─$ sudo apt install -y libpam-tmpdir

┌──(deathpod㉿kali)-[~]
└─$ sudo nano /etc/security/limits.conf
* soft core 0
* hard core 0

┌──(deathpod㉿kali)-[~]
└─$ sudo nano /etc/systemd/coredump.conf.d/99-disable-coredump.conf
[Coredump]
Storage=none
ProcessSizeMax=0

┌──(deathpod㉿kali)-[~]
└─$ sudo systemctl daemon-reload
```

Проводим аудит ядра повторно:

```
┌──(deathpod㉿kali)-[~]
└─$ sudo lynis audit system --test-from-group kernel

- Authentication:
    - PAM (Pluggable Authentication Modules):
      - libpam-tmpdir                                         [ Installed but not Enabled ]

- Checking core dumps configuration
    - configuration in systemd conf files                     [ DISABLED ]
    - configuration in /etc/profile                           [ DEFAULT ]
    - 'hard' configuration in /etc/security/limits.conf       [ ENABLED ]
    - 'soft' configuration in /etc/security/limits.conf       [ DISABLED ]
    - Checking setuid core dumps configuration                [ DISABLED ]
  - Check if reboot is needed                                 [ NO ]
```

## Задание 3

```
┌──(deathpod㉿kali)-[~]
└─$ sudo lynis audit system

Details:
  Hardening index : 70 [##############      ]
  Tests performed : 268
  Plugins enabled : 1
```

Исправление рекомендаций:

```
- Checking for password protection                        [ NONE ]

┌──(deathpod㉿kali)-[~]
└─$ grub-mkpasswd-pbkdf2
Enter password: 
Reenter password: 
PBKDF2 hash of your password is grub.pbkdf2.sha512.10000.553E7BE8BF4EF48E4832F34ABA420B7F377BFCD749C27A390B81530907EA1F44621F12CBE8F0E7AB5C810AA002C70F3E49E6F4874DD0C087E8871C18E4746F4A.3705E65FA1955EE26761D78B2B5E26671030EDEF3DC5674BC7F9985BEBAB9D519C01BB70BA0D3FCA560055AB3F64498FCE7C2741E01D5F6B97D55C838207AD10

┌──(deathpod㉿kali)-[~]
└─$ sudo nano /etc/grub.d/40_custom
set superusers="root"
password_pbkdf2 root grub.pbkdf2.sha512.10000.553E7BE8BF4EF48E4832F34ABA420B7F377BFCD749C27A390B81530907EA1F44621F12CBE8F0E7AB5C810AA002C70F3E49E6F4874DD0C087E8871C

- Checking promiscuous interfaces                           [ WARNING ]

┌──(deathpod㉿kali)-[~]
└─$ sudo nano /etc/lynis/custom.prf
skip-test=NETW-3015

- Permissions of home directories                           [ WARNING ]

┌──(deathpod㉿kali)-[~]
└─$ ls -lah /home/                 
total 24K
drwxr-xr-x  6 root     root     4.0K May  9 11:57 .
drwxr-xr-x 19 root     root     4.0K Jun 12 09:00 ..
drwx------ 24 deathpod deathpod 4.0K Jun 12 08:59 deathpod
drwxr-xrwx  5 dot      dot      4.0K May  6 14:29 dot
drwxrws---  2 root     galera   4.0K May  9 12:03 galera_int
drwx------  5 pig      pig      4.0K May  9 17:57 pig

┌──(deathpod㉿kali)-[~]
└─$ sudo chmod 700 /home/dot

- Permissions for directory: /etc/sudoers.d               [ WARNING ]

┌──(deathpod㉿kali)-[~]
└─$ ls -lah /etc/sudoers.d 
total 20K
drwxr-xr-x   2 root root 4.0K Mar 28 16:34 .
drwxr-xr-x 165 root root  12K Jun 12 08:40 ..
-r--r-----   1 root root  134 Nov  7  2024 kali-grant-root

┌──(deathpod㉿kali)-[~]
└─$ sudo chmod 750 /etc/sudoers.d
```

Проверяем hardering:

```
┌──(deathpod㉿kali)-[~]
└─$ sudo lynis audit system

Details:
  Hardening index : 77 [###############     ]
  Tests performed : 7
  Plugins enabled : 1
```

## Задание 4

Устанавливаем openscap, openscap-common, уставливаем SCAP-контент с github:

![Openscap](./image/image1.jpg)

![Git](./image/image2.jpg)

Выполняем аудит и выводим количество провалов:

![Audit](./image/image3.jpg)

![Failures](./image/image4.jpg)

## Задание 5

Генерируем Bash-скрипт исправлений:

![BashScripts](./image/image5.jpg)

Вручную запускаем 3 из них:

![AIDE_fix](./image/image6.jpg)

![Verify Permissions On sudoers.d Directory](./image/image7.jpg)

![Install pam_pwquality Package](./image/image8.jpg)

Проверяем исправление:

![AIDE, sudoers.d Directory](./image/image9.jpg)

![pam_pwquality Package](./image/image10.jpg)

## Задание 6

Вручную исправляем ошибки.

Ошибка 1:

![Failure1](./image/image11.jpg)

![Failure1](./image/image12.jpg)

Ошибка 2:

![Failure2](./image/image13.jpg)

![Failure2](./image/image14.jpg)

Ошибка 3:

![Failure3](./image/image15.jpg)

![Failure3](./image/image16.jpg)

Ошибка 4:

![Failure4](./image/image17.jpg)

![Failure4](./image/image18.jpg)

Ошибка 5:

![Failure5](./image/image19.jpg)

![Failure5](./image/image20.jpg)

Итоговый hardering:

![Final hardering](./image/image21.jpg)
