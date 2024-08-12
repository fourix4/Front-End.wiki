# 문제

![image](https://github.com/user-attachments/assets/63de8596-894d-41ce-ab8f-84d3c6550551)

```
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
Package yum is not available, but is referred to by another package.
This may mean that the package is missing, has been obsoleted, or
is only available from another source

E: Package 'yum' has no installation candidate
```

2번 트러블 슈팅을 해결하기 위해 aws에서 제공하는 방식을 그대로 따라하려 했다. aws에서는 yum을 이용하는데 yum이 설치되지 않았다.

# 원인 & 해결

ubuntu 18.04 버전에서만 가능하다. `lsb_release -a` 로 확인해보니 배포 서버의 ubuntu 버전은 24.04였다. yum 대신 `apt-get` 을 사용하자..