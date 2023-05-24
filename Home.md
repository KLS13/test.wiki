# AWS 설정하기

## 1.  서버 시간 설정하기

터미널에서 date 명령을 사용해 보자. 그러면 우리나라 시간이 아닌 UTC 시간이 출력된다.

```
ubuntu@easter:~$ date
Sun Apr 26 06:56:34 UTC 2020
```

참고로 UTC 시간은 국제 표준 시간이므로, 우리나라 시간으로 맞추려면 설정을 바꿔야 한다.
한국 시간으로 설정하기 위해 다음 명령을 수행하자.

```
ubuntu@easter:~$ sudo ln -sf /usr/share/zoneinfo/Asia/Seoul /etc/localtime
```

다시 date 명령을 수행하면 우리나라 시간으로 출력된다. 여러분의 시계와 비교하여 맞는지 확인해 보자.

```
ubuntu@easter:~$ date
Sun Apr 26 16:07:21 KST 2020
```

## 
2. Python 설치 확인

python3 명령을 입력해 보자.

```
ubuntu@easter:~$ python3
Python 3.8.2 (default, Apr 27 2020, 15:53:34)
[GCC 9.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

그러면 파이썬 셸이 실행된다. 파이썬이 정상으로 설치되어 있다는 것을 확인했으니 `exit()`를 입력하여 파이썬 셸을 종료하자.


## 3. 가상 환경 설치

가상 환경을 설치하기 전에 다음과 같이 `sudo apt update` 명령을 수행하여 우분투 패키지를 최신으로 업그레이드하자.

>이 과정을 생략하면 `python3-venv`등의 패키지를 설치할 수 없다.

```
ubuntu@easter:~$ sudo apt update
Hit:1 http://ap-northeast-2.ec2.archive.ubuntu.com/ubuntu focal InRelease
(... 생략 ...)
Fetched 17.7 MB in 7s (2648 kB/s)
Reading package lists... Done
Building dependency tree
Reading state information... Done
137 packages can be upgraded. Run 'apt list --upgradable' to see them.
```

이어서 우분투에서 가상 환경을 사용할 수 있도록 'python3-venv' 패키지를 설치하자. 이때 질문 창이 나타나면 모두 `<Enter>`를 눌러 진행하자.

```
ubuntu@easter:~$ sudo apt install python3-venv
Reading package lists... Done
Building dependency tree
(... 생략 ...)
```

그리고 홈 디렉터리(/home/ubuntu) 하위에 프로젝트가 필요로 하는 projects, venvs 디렉터리를 생성하자.
(cd ~ 수행 후 진행)

```
ubuntu@easter:~$ mkdir projects
ubuntu@easter:~$ mkdir venvs
ubuntu@easter:~$ ls
projects venvs
```

>위 터미널에서 보이는 `ubuntu@easter:~$` 프롬프트에서 '~'는 홈 디렉터리인 /home/ubuntu를 의미한다.

이어서 venvs 디렉터리로 이동해 장고 가상 환경을 생성하자.

```
ubuntu@easter:~$ cd venvs
ubuntu@easter:~/venvs$ python3 -m venv mysite
ubuntu@easter:~/venvs$ 
```

이어서 가상 환경으로 진입하자.

```
ubuntu@easter:~/venvs$ cd mysite
ubuntu@easter:~/venvs/mysite$ cd bin
ubuntu@easter:~/venvs/mysite/bin$ . activate
(mysite) ubuntu@easter:~/venvs/mysite/bin$
```

`/home/ubuntu/venvs/mysite/bin` 디렉터리로 이동해 `. activate` 명령을 수행하면 가상환경으로 진입할 수 있다. 만약 가상 환경에서 벗어나려면 아무 곳에서나 deactivate 명령을 수행하면 된다.

>`. activate` 명령은 '.' 과 'activate' 사이에 공백이 있다. `. activate` 대신 `source activate` 명령을 사용해도 된다.




## 4. wheel 패키지 설치

서버 환경에서는 pip으로 프로젝트 관련 패키지를 설치하면 wheel 패키지와 관련된 오류가 발생할 수 있다. 그러므로 `pip install wheel` 명령으로 wheel 패키지를 먼저 설치하자.

```
(mysite) ubuntu@easter:~/venvs/mysite/bin$ pip install wheel
```



## 5. Django Project를 Git pull

```
(mysite) ubuntu@easter:~/venvs/mysite/bin$ cd ~
(mysite) ubuntu@easter:~/venvs/mysite/bin$ cd projects/
(mysite) ubuntu@easter:~/projects$ git clone -b master https://gitlab.com/kusrc/goodpeople.git mysite
```

_**git clone -b [branch 명] [git 주소] mysite**_


## 6. Git pull 이후 clone 받은 Directory로 이동 & pip 설치

```
(mysite) ubuntu@easter:~/projects$ cd mysite/
(mysite) ubuntu@easter:~/projects/mysite$ pip install -r requirements.txt
```



## 7. Gunicorn 설치

```
(mysite) ubuntu@easter:~/projects/mysite$ pip install gunicorn
```



## 8. mysite.env & mysite.sh 생성

```
(mysite) ubuntu@easter:~/projects/mysite$ cd ~/venvs
(mysite) ubuntu@easter:~/projects/mysite$ vi mysite.env
```

* mysite.env
    * DJANGO_SETTINGS_MODULE=config.settings.prod

```
(mysite) ubuntu@easter:~/projects/mysite$ vi mysite.sh
```

* mysite.sh
    * cd ~/projects/mysite
        export DJANGO_SETTINGS_MODULE=config.settings.prod
        . ~/venvs/mysite/bin/activate



## 9. Gunicorn을 Service로 등록

```
(mysite) ubuntu@easter:~/projects/mysite$ sudo vi /etc/systemd/system/mysite.service
```

* mysite.service
    * [Unit]
        Description=gunicorn daemon
        After=network.target
        
        [Service]
        User=ubuntu
        Group=ubuntu
        WorkingDirectory=/home/ubuntu/projects/mysite
        EnvironmentFile=/home/ubuntu/venvs/mysite.env
        ExecStart=/home/ubuntu/venvs/mysite/bin/gunicorn --workers 2 --bind unix:/tmp/gunicorn.sock config.wsgi:application
        
        [Install]
        WantedBy=multi-user.target

* 서비스 실행과 등록
    * (mysite) ubuntu@easter:~/projects/mysite$ cd /etc/systemd/system
        (mysite) ubuntu@easter:/etc/systemd/system$ sudo systemctl start mysite.service

    * 상기 명령 후에 아래 명령을 수행하여 Status 가 Active인지 확인
        * (mysite) ubuntu@easter:/etc/systemd/system$ sudo systemctl status mysite.service

        * ● mysite.service - gunicorn daemon
                 Loaded: loaded (/etc/systemd/system/mysite.service; disabled; vendor preset: enabled)
                 Active: active (running) since Wed 2022-10-12 10:25:52 KST; 4s ago
               Main PID: 14256 (gunicorn)
                  Tasks: 3 (limit: 2372)
                 Memory: 71.7M
                 CGroup: /system.slice/mysite.service
                         ├─14256 /home/ubuntu/venvs/mysite/bin/python3 /home/ubuntu/venvs/mysite/bin/gunicorn --workers 2 --bind unix:/tmp/gunicorn.sock config.wsgi:application
                         ├─14272 /home/ubuntu/venvs/mysite/bin/python3 /home/ubuntu/venvs/mysite/bin/gunicorn --workers 2 --bind unix:/tmp/gunicorn.sock config.wsgi:application
                         └─14273 /home/ubuntu/venvs/mysite/bin/python3 /home/ubuntu/venvs/mysite/bin/gunicorn --workers 2 --bind unix:/tmp/gunicorn.sock config.wsgi:application

    * 서비스 등록
        * (mysite) ubuntu@ip-172-26-15-51:/etc/systemd/system$ sudo systemctl enable mysite.service



## 10. Nginx 설정

* Ninx 설치
    * (mysite) ubuntu@ip-172-26-15-51:/etc/systemd/system$ sudo apt install nginx

* Nginx 설정
    * (mysite) ubuntu@ip-172-26-15-51:/etc/systemd/system$ cd /etc/nginx/sites-available
        (mysite) ubuntu@ip-172-26-15-51:/etc/nginx/sites-available$ sudo vi mysite

    * mysite 에 아래와 같이 입력
        * server {
                    listen 80;
                    server_name 3.39.185.78;
            
                    location = /favicon.ico { access_log off; log_not_found off; }
            
                    location /static {
                            alias /home/ubuntu/projects/mysite/static;
                    }
            
                    location /media {
                            alias /home/ubuntu/projects/mysite/media;
                    }
            
                    location / {
                            include proxy_params;
                            proxy_pass http://unix:/tmp/gunicorn.sock;
                    }
            }

    * /etc/nginx/sites-enabled/ 으로 이동
        * (mysite) ubuntu@ip-172-26-15-51:/etc/nginx/sites-available$ cd /etc/nginx/sites-enabled/
            (mysite) ubuntu@ip-172-26-15-51:/etc/nginx/sites-enabled$ sudo rm default
            (mysite) ubuntu@ip-172-26-15-51:/etc/nginx/sites-enabled$ sudo ln -s /etc/nginx/sites-available/mysite

    * Nginx 실행
        * (mysite) ubuntu@ip-172-26-15-51:/etc/nginx/sites-enabled$ sudo systemctl restart nginx



## 10. 접속 확인 : [http://[ip주소](http://xn--[ip-dn5np11a/)]



## 11. SSL 적용(Certbot)

### Certbot 설치하기

* $ sudo apt install certbot

* $ sudo apt install python3-certbot-nginx

### nginx 도메인 설정하기

* (mysite) ubuntu@ip-172-26-15-51:/etc/nginx/sites-enabled$ sudo vi /etc/nginx/sites-available/mysite

    * mysite 에 아래와 같이 수정 ( server_name 부분에 domain을 작성해준다. )
        * server {
                    listen 80;
                    **server_name** **test.co.kr**;
            
                    location = /favicon.ico { access_log off; log_not_found off; }
            
                    location /static {
                            alias /home/ubuntu/projects/mysite/static;
                    }
            
                    location /media {
                            alias /home/ubuntu/projects/mysite/media;
                    }
            
                    location / {
                            include proxy_params;
                            proxy_pass http://unix:/tmp/gunicorn.sock;
                    }
            }



### Certbot 발급하기

    * mysite 에 아래와 같이 입력 ( server_name에 작성했던 domain을 명령어에 입력한다.  >  [test.co.kr](http://test.co.kr/) )
        sudo certbot --nginx -d 

        * (mysite) ubuntu@ip-172-26-15-51:/etc/nginx/sites-enabled$ sudo certbot --nginx -d test.co.kr



    * 디버그 로그 관련하여 이메일을 작성한다.

        * `Saving`` debug log to ``/``var``/``log``/``letsencrypt``/``letsencrypt``.``log`
            `Plugins`` selected``:`` ``Authenticator`` nginx``,``Installer`` nginx ``Enter`` email addres`
            `(``used ``for`` urgent renewal ``and`` security notices``)`` ``(``Enter`` ``'c'`` to cancel``):
            `
            **`mymail@kusrc`****`.`****`co`****`.`****`kr`**



    * http 연결을 어떻게 설정할 것인지 질문이 나오는 경우
        * 1을 입력한다면 http 연결을 https로 리다이렉트 하지 않습니다.
            2를 입력한다면 http 연결을 https 로 리다이렉트 시킵니다. **(O)**
            
            **2를 입력한다.**



### Certbot 적용 확인하기

* mysite 확인
    * (mysite) ubuntu@ip-172-26-15-51:/etc/nginx/sites-enabled$ sudo vi /etc/nginx/sites-available/mysite

* mysite 내용에 SSL 설정이 적용되어있는지 확인한다. 
    * server {
                listen 80;
                server_name **test****.****co****.****kr**;
        
                location = /favicon.ico { access_log off; log_not_found off; }
        
                location /static {
                        alias /home/ubuntu/projects/mysite/static;
                }
        
                location /media {
                        alias /home/ubuntu/projects/mysite/media;
                }
        
                location / {
                        include proxy_params;
                        proxy_pass http://unix:/tmp/gunicorn.sock;
                }
         **listen 443 ssl;
                ssl_certificate /home/ubuntu/cert/ssl-bundle.crt;
                ssl_certificate_key /home/ubuntu/cert/STAR.test.co.kr.key;**
        }
        
        server {
            if ($host = test.co.kr) {
               return 301 https://$host$request_uri;
            }
            listen 80;
            server_name test.co.kr;
        
            return 404;
        }

### nginx 재시작

* $ sudo systemctl restart nginx.service

### AWS LightSail  방화벽 설정

* 방화벽 https 443 port 추가하기

[Image: 스크린샷 2022-11-09 오후 5.08.49.png]


## #  접속 확인 :  [https://domain](http://xn--[ip-dn5np11a/)



## 12. Celery Demonize

### Redis-server 설치

* (mysite) ubuntu@ip-172-26-15-51:/etc/nginx/sites-enabled$ sudo apt install redis-server

### Init script 만들기

* $ sudo vi /etc/init.d/celeryd
* https://github.com/celery/celery/blob/master/extra/generic-init.d/celeryd 내용 붙여서 기재
* 설정 파일 생성
    * $ sudo vi /etc/default/celeryd
    * 아래 내용 복사 붙여 넣기
        * # Names of nodes to start
            #   most people will only start one node:
            CELERYD_NODES="worker1"
            #   but you can also start multiple and configure settings
            #   for each in CELERYD_OPTS
            #CELERYD_NODES="worker1 worker2 worker3"
            #   alternatively, you can specify the number of nodes to start:
            #CELERYD_NODES=10
            # Absolute or relative path to the 'celery' command:
            CELERY_BIN="/home/ubuntu/venvs/mysite/bin/celery"
            #CELERY_BIN="/home/ubuntu/venvs/kuarchive/bin/celery"
            # App instance to use
            # comment out this line if you don't use an app
            CELERY_APP="config"
            # or fully qualified:
            #CELERY_APP="app.tasks:app"
            # Where to chdir at start.
            CELERYD_CHDIR="/home/ubuntu/projects/mysite"
            # Extra command-line arguments to the worker
            CELERYD_OPTS="--time-limit=7200 --concurrency=4"
            # Configure node-specific settings by appending node name to arguments:
            #CELERYD_OPTS="--time-limit=300 -c 8 -c:worker2 4 -c:worker3 2 -Ofair:worker1"
            # Set logging level to DEBUG
            #CELERYD_LOG_LEVEL="INFO"
            # %n will be replaced with the first part of the nodename.
            CELERYD_LOG_FILE="/var/log/celery/%n%I.log"
            CELERYD_PID_FILE="/var/run/celery/%n.pid"
            # Workers should run as an unprivileged user.
            #   You need to create this user manually (or you can choose
            #   a user/group combination that already exists (e.g., nobody).
            CELERYD_USER="ubuntu"
            CELERYD_GROUP="ubuntu"
            # If enabled pid and log directories will be created if missing,
            # and owned by the userid/group configured.
            CELERY_CREATE_DIRS=1

* 권한 변경
    * $ sudo chmod 755 /etc/init.d/celeryd
        $ sudo chown root:root /etc/init.d/celeryd
    * 시작 : /etc/init.d/celeryd start
    * 중지 : /etc/init.d/celeryd stop
    * 재시작 : /etc/init.d/celeryd restart
    * 상태확인 : /etc/init.d/celeryd status

### Flower 설정

* $ (mysite) ubuntu@ip-172-26-3-212:~/projects/mysite$ cd /etc/systemd/system/
    (mysite) ubuntu@ip-172-26-3-212:/etc/systemd/system$ sudo vi flower.service

* 아래 내용을 flower.server에 기재
* [Unit]
    Description=Flower Celery Service
    
    [Service]
    User=ubuntu
    Group=ubuntu
    WorkingDirectory=/home/ubuntu/projects/mysite
    ExecStart=/home/ubuntu/venvs/mysite/bin/celery -A config flower
    Restart=on-failure
    Type=simple
    
    [Install]
    WantedBy=multi-user.target

* (mysite) ubuntu@easter:/etc/systemd/system$ sudo systemctl start flower.service
    (mysite) ubuntu@easter:/etc/systemd/system$ sudo systemctl enable flower.service

## 13. Celerybeat Demonize

* $ sudo vi /etc/init.d/celerybeat

* https://github.com/celery/celery/blob/master/extra/generic-init.d/celerybeat 내용 붙여서 기재
* 권한 변경
    * $ sudo chmod 755 /etc/init.d/celerybeat
        $ sudo chown root:root /etc/init.d/celerybeat
    * 시작 : /etc/init.d/celerybeat start
    * 중지 : /etc/init.d/celerybeat stop
    * 재시작 : /etc/init.d/celerybeat restart
    * 상태확인 : /etc/init.d/celerybeat status



## 14. Usefull shell file

* ~/projects/mysite 경로에 아래 .sh 파일들 올려두기
* [git_pull.sh](https://quip.com/-/blob/BWCAAAFk8wR/ya84Cl4vAF3PW-NG5hp7cg?name=git_pull.sh)
* [restart_server.sh](https://quip.com/-/blob/BWCAAAFk8wR/PRbdL2uu77Uf3J_GoUR7Kg?name=restart_server.sh) 
* [celery_beat.sh](https://quip.com/-/blob/BWCAAAFk8wR/G2vWGLtcYDF1VFmWeicgLw?name=celery_beat.sh)
* [celery_flower.sh](https://quip.com/-/blob/BWCAAAFk8wR/9sKccme5uftMDYFg_0EltA?name=celery_flower.sh)
* [celery_work.sh](https://quip.com/-/blob/BWCAAAFk8wR/bzst8uMOQhdQJIZPiIhwoA?name=celery_work.sh) 



## 15. Etc.

* **timeout settings**
    * **GUNICORN 설정**
        * [Unit]
            Description=gunicorn daemon
            After=network.target
            
            [Service]
            User=ubuntu
            Group=ubuntu
            WorkingDirectory=/home/ubuntu/projects/mysite
            EnvironmentFile=/home/ubuntu/venvs/mysite.env
            ExecStart=/home/ubuntu/venvs/mysite/bin/gunicorn --workers 2 --bind **unix****:****/tmp/****gunicorn****.****sock** **--timeout 120** config.wsgi:application
            
            [Install]
            WantedBy=multi-user.target
            

**unix:/tmp/gunicorn.sock _—timeout 120_ config.wsgi:application

**

    * **NGINX 설정 ( nginx 하단부 수정 )**
        * location / {
                            include proxy_params;
                            uwsgi_read_timeout 120s;
                            proxy_connect_timeout 120s;
                            proxy_send_timeout 120s;
                            proxy_read_timeout 120s;
                            send_timeout 120s;
                            proxy_pass http://unix:/tmp/gunicorn.sock;
            }



        * 데몬이 수정되었으니, **sudo systemctl daemon-reload**
        * daemon reload 후 server restart 



        * uwsgi_read_timeout  항목은 uwsg를 사용할 경우에 작성해준다.
            





* **Add Logging**
    * prod.py 
        * from .base import *
            import os
            import datetime
            
            
            ALLOWED_HOSTS = ["*"]
            DEBUG = False
            
            LOG_DIR = os.path.join(BASE_DIR, 'logs')
            today = datetime.date.today().strftime('%Y-%m-%d')
            log_file_path = os.path.join(LOG_DIR, f'{today}.log')
            
            LOGGING = {
                'version': 1,
                'disable_existing_loggers': False,
                'filters': {
                    'require_debug_false': {
                        '()': 'django.utils.log.RequireDebugFalse',
                    },
                    'require_debug_true': {
                        '()': 'django.utils.log.RequireDebugTrue',
                    },
                },
                'formatters': {
                    'django.server': {
                        '()': 'django.utils.log.ServerFormatter',
                        'format': '[{server_time}] {message}',
                        'style': '{',
                    },
                    'standard': {
                        'format': '%(asctime)s [%(levelname)s] %(name)s: %(message)s'
                    },
                },
                'handlers': {
                    'console': {
                        'level': 'INFO',
                        'filters': ['require_debug_true'],
                        'class': 'logging.StreamHandler',
                    },
                    'django.server': {
                        'level': 'INFO',
                        'class': 'logging.StreamHandler',
                        'formatter': 'django.server',
                    },
                    'file': {
                        'level': 'INFO',
                        'filters': ['require_debug_false'],
                        'class': 'logging.handlers.RotatingFileHandler',
                        'filename': log_file_path,
                        'maxBytes': 1024 * 1024 * 5,  # 5 MB
                        'backupCount': 5,
                        'formatter': 'standard',
                    },
                },
                'loggers': {
                    'django': {
                        'handlers': ['console', 'file'],
                        'level': 'INFO',
                    },
                    'django.server': {
                        'handlers': ['django.server'],
                        'level': 'INFO',
                        'propagate': False,
                    },
                    'api': {
                        'handlers': ['console', 'file'],
                        'level': 'INFO',
                    },
                }
            }



        * **projects/mysite** 경로에서 mkdir logs 로 로그파일을 생성할 수 있도록 디렉터리를 만든다.
            * 로그 보는 방법
                * **projects/mysite/logs/mysite.log
                    **
                * **tail -f -n 20000 mysite.log**

