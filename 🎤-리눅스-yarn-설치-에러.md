# 문제

우분투에서 nodejs와 npm을 설치한 후 `sudo npm i -g yarn` 을 실행했으나, `yarn --version` 을 실행하면 다음과 같은 에러 발생

```
ERROR: There are no scenarios; must have at least one.
```

# 해결

```
sudo apt remove cmdtest
sudo apt remove yarn
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt update
sudo apt install yarn
```

# 참고

https://206bone.tistory.com/44