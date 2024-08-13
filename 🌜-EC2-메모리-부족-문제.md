# 문제

사용중인 ec2 t2.micro가 메모리 용량이 너무 작아서 리액트 앱 빌드 시 서버 다운됨

(cpu 사용률 100% 찍으면 서버가 다운됨)

# 해결

- 스왑 메모리 설정
    
    ```bash
    sudo fallocate -l 2G /swapfile
    sudo chmod 600 /swapfile
    sudo mkswap /swapfile
    sudo swapon /swapfile
    echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
    
    ```