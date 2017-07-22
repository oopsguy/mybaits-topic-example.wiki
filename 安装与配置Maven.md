## 1. 安装
在安装Maven之前，您需要先安装JDK，安装JDK的步骤在此忽略。

从Maven的官网（[http://mirror.bit.edu.cn/apache/maven/maven-3/3.5.0/binaries/apache-maven-3.5.0-bin.zip](http://mirror.bit.edu.cn/apache/maven/maven-3/3.5.0/binaries/apache-maven-3.5.0-bin.zip)）下载二进制归档包解压到合适的安装目录。

配置Maven的环境变量，设置`M2_HOME`环境变量指向Maven根目录，之后将`M2_HOME`与bin目录配置到`path`环境变量。

### Linux

Linux操作系统上，需要编辑`~/.bashrc`文件，追加环境变量，示例配置：
```
export M2_HOME=/home/apache-maven-3.5.0
export MAVEN=$M2_HOME/bin
export PATH=$MAVEN:$PATH
```
保存之后执行以下命令使配置立即生效：
```
source ~/.bashrc
```

### Windows
Windows操作系统设置环境变量比较简单，直接在`系统属性`中找到`环境变量...`，在环境变量设置对话框中配置`M2_HOME`指向Maven根目录并且把`%M2_HOME%\bin`配置到`path`环境变量中即可，在此忽略相关步骤。

配置完成环境变量之后，打开终端或者CMD运行`mvn version`检查Maven是否安装成功。

以Windows的CMD为例：
```
C:\Users\sunfl>mvn -v
Apache Maven 3.5.0 (ff8f5e7444045639af65f6095c62210b5713f426; 2017-04-04T03:39:06+08:00)
Maven home: E:\apache-maven-3.5.0\bin\..
Java version: 1.8.0_51, vendor: Oracle Corporation
Java home: H:\jdk1.8.0_51\jre
Default locale: zh_CN, platform encoding: GBK
OS name: "windows 8.1", version: "6.3", arch: "amd64", family: "windows"
```
运行命令输出Maven相关环境信息即表示安装配置成功。

## 2. 配置

由于Maven默认获取依赖的远程仓库地址使国外站点，为了保证国内（China）访问速度，把默认的镜像地址切换到由阿里免费提供的镜像（如果您可以比较顺畅地访问国外站点，您可以忽略配置镜像步骤）。为了自定义Maven下载依赖的本地存储仓库位置，也需要个性化配置。具体的配置文件在Maven目录下的`conf`文件夹里的`settings.xml`文件，修改以下内容：

把镜像指向阿里镜像：
```xml
<mirror>
  <id>nexus</id>
  <mirrorOf>*</mirrorOf> 
  <url>http://maven.aliyun.com/nexus/content/groups/public/</url>
</mirror>
<mirror>
  <id>nexus-public-snapshots</id>
  <mirrorOf>public-snapshots</mirrorOf> 
  <url>http://maven.aliyun.com/nexus/content/repositories/snapshots/</url>
</mirror>
```

把本地存储仓库指向自定义位置（Windows上默认是下载到C盘中，积累久了会造成系统盘缓慢，可以把本地仓库转移到指定位置）

```xml
<localRepository>D:\\maven_repo</localRepository>
```