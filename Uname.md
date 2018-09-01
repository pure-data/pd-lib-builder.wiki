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