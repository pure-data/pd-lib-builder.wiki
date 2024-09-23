## Thinkpad X270 with Debian/amd64

~~~
$ uname -a
Linux umlautS 4.17.0-3-amd64 #1 SMP Debian 4.17.17-1 (2018-08-18) x86_64 GNU/Linux

$ python -c "import platform; print(platform.uname())"
('Linux', 'umlautS', '4.17.0-3-amd64', '#1 SMP Debian 4.17.17-1 (2018-08-18)', 'x86_64', '')
~~~

## Planet Gemini PDA with Debian.

~~~
$ uname -a
Linux localhost 3.18.41+ #7 SMP PREEMPT Wed May 30 16:45:45 MSK 2018 aarch64 GNU/Linux

$ python -c "import platform; print(platform.uname())"
('Linux', 'localhost', '3.18.41+', '#7 SMP PREEMPT Wed May 30 16:45:45 MSK 2018', 'aarch64', '') 
~~~

## Raspberry Pi 3 Model B.v2 / Raspbian stretch.

~~~
$ uname -a
Linux raspberrypi 4.14.50-v7+ #1122 SMP Tue Jun 19 12:26:26 BST 2018 armv7l GNU/Linux

$ python -c "import platform; print(platform.uname())"
('Linux', 'raspberrypi', '4.14.50-v7+', '#1122 SMP Tue Jun 19 12:26:26 BST 2018', 'armv7l', '') 
~~~

## Windows 10 x64 with WSL2 Ubuntu Distro.

~~~
$ uname -a
Linux DESKTOP-K3C1GVR 5.15.153.1-microsoft-standard-WSL2 #1 SMP Fri Mar 29 23:14:13 UTC 2024 x86_64 x86_64 x86_64 GNU/Linux
$ python3 -c "import platform; print(platform.uname())"
uname_result(system='Linux', node='WINDOWS_MACHINE_NAME', release='5.15.153.1-microsoft-standard-WSL2', version='#1 SMP Fri Mar 29 23:14:13 UTC 2024', machine='x86_64')
~~~