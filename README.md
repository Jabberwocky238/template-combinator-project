# template-combinator-project

第一步，前往<a href="https://console.app238.com">console.app238.com</a>输入register注册，早期测试版本验证码和邮箱都不验证，直接输入701213固定注册即可。

注册后，获得您的用户id，形如ivory7195299。与此同时也会创建一个combinator端点，位于`<id>.combinator.app238.com (ivory7195299.combinator.app238.com)`

输入`rdb add`开始创建一个rdb关系数据库，支持两种type

1. sqlite

sqlite的url，输入`sqlite://:memory:`创建一个基于内存的数据库，输入`sqlite://<任意路径>`将会持久化到磁盘，但本质上还是会随着combinator的生命周期变化（早期阶段不处理）。界面会返回您的数据库id。

2. postgres

postgres目前内测中，支持形如`postgres://combine1:combine1@localhost:5432/combine1db`的url，需要具有公网可达性。

输入`kv add`开始创建一个kv数据库，支持两种type

1. memory

是内置的go语言并发map，url必须是`memory://`，其他情况会导致错误

2. redis

类似postgres，内测中

前往`https://github.com/Jabberwocky238/combinator/actions/runs/21621226364`下载combinator二进制文件

combinator init会创建默认配置文件，或者也可以使用本仓库的作为template参照。

可以通过下载combinator-sdk来调用combinator api，或者直接在对应语言实现。combinator致力于协议开源。目前sdk仅支持npm。






