### Set AWS IAM configure -> [More Info](http://www.task-notes.com/entry/20141026/1414322858)
```
$ aws configure
AWS Access Key ID [None]: *********
AWS Secret Access Key [None]: **********************
Default region name [None]: ap-northeast-1
Default output format [None]: json
```
- After set configures, the value can be checked by using these commands.
```
cat ~/.aws/config
cat ~/.aws/credentials
```

### Setup eb cli to MacOS -> [More Info](http://docs.aws.amazon.com/ja_jp/elasticbeanstalk/latest/dg/eb-cli3-install-osx.html)
```
brew install awsebcli
eb --version
```