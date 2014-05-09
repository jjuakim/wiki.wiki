현재 사용중인 mac에 기본으로 깔린 php와 macport로 깔아버린 php 두가지 버전 중 지금 어느 php를 사용하고있는지 몰라서 .. 어느 php.ini을 바꿔야 하는지 모르는 난관에 봉착!

# 개요
* 일반적으로 php.ini은 /etc에 존재한다.
* 물론 설정에 따라 달라질 수 있다.
```bash
/opt/local$ ls /etc/php*
/etc/php-fpm.conf.default  /etc/php.ini.default
/etc/php.ini               /etc/php.ini~
```

## php의 위치
현재 사용되고 있는 php가 어느위치에 있는 php인지 살펴보자.
```bash
$ which php
```
#### 결과
```bash
/opt/local$ which php
/opt/local/bin/php
```
-> `/opt/local/bin/php` 를 사용하고 있다. (해당 경로는 macport에서 설치된 실행파일의 경로)

## php.ini 의 위치
#### 명령어
```bash
$ php --ini | grep php.ini
```
#### 결과
```bash
/opt/local$ php --ini | grep php.ini
Configuration File (php.ini) Path: /opt/local/etc/php5
```
-> php.ini은 /opt/loca/etc/php5에 잇는것을 사용하고 있다.

# 참고
* http://jmnote.com/wiki/Php.ini%EC%9D%98_%EC%9C%84%EC%B9%98