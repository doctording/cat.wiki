参考：https://www.2cto.com/os/201507/422030.html

### 环境

* cat v2.0.0

* apache-tomcat-7.0.90

### cat启动

1. 将 `cat-home/target`目录下生成的`cat-alpha-2.0.0.war`命名为cat.war放到tomcat的`webapps`目录下

2. 修改`/data/appdatas/cat`下的 client.xml, server.xml, 端口换成8080的

3. tomcat运行

```bash
$ chmod 755 bin/*.sh
$ ./bin/startup.sh
```

接着输入 http://localhost:8080/cat/ 可以看到cat 界面

### Java Project demo

* lib包

* META_INF/app.properties

```java
package com.mb;

import com.dianping.cat.Cat;
import com.dianping.cat.message.Transaction;

import java.util.Random;

/**
 * @Author mubi
 * @Date 2018/7/14 上午11:51
 */
public class MyTest {

    public static void main(String[] args) {
        Transaction t = Cat.newTransaction("TEST", "test.method");

        Cat.logEvent("Method_Test", "test_good");
        Cat.logEvent("Method_Event", "test_bad");

        int nextInt = new Random().nextInt(3);

        if (nextInt % 2 == 0) {
            t.setStatus(Transaction.SUCCESS);
        } else {
            t.setStatus(String.valueOf(nextInt));
        }

        t.complete();
        while (true){

        }
    }

}
```

### 结果查看

![cat Transaction](https://github.com/doctording/photos/blob/master/common_imgs/cat_transaction.png?raw=true)

![cat Event](https://github.com/doctording/photos/blob/master/common_imgs/cat_event.png?raw=true)
