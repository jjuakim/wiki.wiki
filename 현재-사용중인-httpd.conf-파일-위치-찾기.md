httpd.conf 위치를 알아내는 방법이다.

##### 명령어
```bash
httpd -V | egrep "(HTTPD\_ROOT|SERVER\_CONFIG\_FILE)"
```

##### 실행 예시
```bash
/opt/local$ httpd -V | egrep "(HTTPD\_ROOT|SERVER\_CONFIG\_FILE)"
 -D HTTPD_ROOT="/usr"
 -D SERVER_CONFIG_FILE="/private/etc/apache2/httpd.conf"
```
##### 결론
`/private/etc/apache2/httpd.conf` 파일이 쓰이고 있음.

***
##### 출처
* http://jmnote.com/wiki/Httpd.conf%EC%9D%98_%EC%9C%84%EC%B9%98