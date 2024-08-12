# 문제

![image](https://github.com/user-attachments/assets/29faf8f5-25b1-4d80-a4b5-4c77c79bd0d5)

```
usage: aws [options] <command> <subcommand> [<subcommand> ...] [parameters]
To see help text, you can run:
  aws help
  aws <command> help
  aws <command> <subcommand> help
aws: error: the following arguments are required: --application-name
Error: Process completed with exit code 252.
```

CodeDeploy 작업을 수행하다가 위와 같은 오류가 발생했다.

# 해결

```yaml
- name: Code Deploy
        run: |
          aws deploy create-deployment
          --application-name ${{ secrets.CODE_DEPLOY_APPLICATION_NAME }}
          --deployment-config-name CodeDeployDefault.AllAtOnce
          --deployment-group-name ${{ secrets.CODE_DEPLOY_DEPLOYMENT_GROUP_NAME }}
          --s3-location bucket=${{ secrets.S3_BUCKET_NAME }},bundleType=zip,key=catch-study-build.zip
```

`run` 옆의 `|` 를 지워주면 된다.

# 참고

[https://velog.io/@youngandfree/Github-Action을-이용한-AWS-자동-배포-오류-해결](https://velog.io/@youngandfree/Github-Action%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%9C-AWS-%EC%9E%90%EB%8F%99-%EB%B0%B0%ED%8F%AC-%EC%98%A4%EB%A5%98-%ED%95%B4%EA%B2%B0)