#### 安装nodejs

https://nodejs.org/en/

```
$ npm -v
6.1.0
```

但是出现错误：
```
$ npm install chain3 -g
npm ERR! Error while executing:
npm ERR! /usr/bin/git ls-remote -h -t https://github.com/frozeman/bignumber.js-nolookahead.git
npm ERR! 
npm ERR! fatal: unable to access 'https://github.com/frozeman/bignumber.js-nolookahead.git/': The requested URL returned error: 504
npm ERR! 
npm ERR! exited with error code: 128
```

好像是这个git连接已经不在了，运行了这个命令，再重试上面的命令就解决了
```
npm install -g ethereumjs-testrpc@beta
```

