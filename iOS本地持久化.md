iOS的本地持久化方式可以大概分为4种：

* UserDefault: 只能存基本类型，写在plist文件中
* KeyChain: 钥匙链，是安全的存储方式，就算删了APP也还在
* 文件：plist文件、其他文件、归档
* 数据库：Core Data、FDBM