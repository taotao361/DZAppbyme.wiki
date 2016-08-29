### 为什么要使用管理工具？
* 不需要手动导入三方库到项目中；
* 不需手动设置配置文件，例如库中依赖的框架，动态库；
* 不需手动设置编译参数；
* 更新项目中的库时，比较麻烦；
* 当使用cocoapods管理工具时，就可以弥补以上不足，比较方便；
### cocoa pods的安装
* cocoapods是ruby写的；有可能ruby版本不支持，需要升级ruby版本，在终端输入 
**sudo gem update --system**
* ruby源换成国内淘宝的,终端输入：
	* **gem sources --remove http://rubygems.org/**
	* **gem sources -a http://ruby.taobao.org/**
    * **gem sources -l**查看是否更换成功；
* **sudo gem install cocoa pods**   安装
* **pod setup** <!---->当执行这句命令时，终端会输出Setting up Cocoapods master repo,就是把cocoapods存放在github上的所有第三方库的相关文件下载到本地；会等待比较长的时间，下载到~/.cocoapods目录下，你可以进入到那个目录下，使用**du -sh * **查看下载进度；
* 安装好cocoapods后，在终端进入到工程目录，第一步创建Podfile文件，**pod init**或**touch Podfile**;
* 打开Podfile文件，然后编辑，添加自己想要添加的库；**vim Podfile**
* 例
	* platform:ios <!---->平台
	* pod 'JSONKit','~> 1.4'  JSONKit库名
	* pod 'Reachability',  '~> 3.0.0'  库的版本
* ![image](/Users/yangxutao/Desktop/屏幕快照 2016-05-23 19.53.13.png)
* 跳出文件并保存，**esc :wq**
* 下载并安装Podfile所引入的库:**pod install --verbose --no-repo-update**
	* --verbose参数是查看详情；
	* --no-repo-update是不更新本地master文件夹下的repos，如果想更新本地的三方库列表，在终端输入__pod setup__即可；
* 当执行到这一步的时候，项目所在的文件夹会生成__pod__文件夹，__Podfile__文件，__Podfile.lock__文件，__项目名.xcworkspace__,都可使用*vim命令*进入文件查看；
	补充：
	* xxx.lock文件，主要功能是用于多人开发时，每次install会把库的版本写入到这个文件里，当其他人员co代码后，不会因为在此安装而改变库的版本，只有update才回更新版本，更新后的版本会在次被写入；
	* 在编辑Podfile文件时，如果不指定版本默认为指向最新版；
	* 引入本地库，pod 'AFNetworking', :path => '~/Documents/AFNetworking'
	* [Podfile详情点击可查看](https://guides.cocoapods.org/using/the-podfile.html)

### 如何使用cocoapods管理自己的私有库
* cocoa pods不仅可以管理三方库，还可以管理公司内部的私有库，太强大！
* 因为cocoa pods是基于git的，所有需要用一个类似于插件的三方库来适配SVN，使SVN下的cocoapods也可以管理自己的私有库；[点击可下载](https://github.com/clarkda/cocoapods-repo-svn)
* **gem install cocoapods-repo-svn 来安装 repo-svn 插件**
* **pod repo-svn add my-svn-repo  http://svn-repo-url 添加你的私有 svn 项目仓库**
* **pod repo-svn update my-svn-repo 更新项目**
* **pod repo-svn remove my-svn-repo 删除项目**
* 把自己的私有库上传到服务器或把自己的私有库迁到本地，创建podspec文件，__pod spec create my-svn-repo__,这个文件就是让你如何找到你自己的私有库；
* 补充
	* s.source        = { :svn => "http://svn.mobcent.com/svn/ios_client/xttest/tags/aaa1.0", :svn => s.version}，因为基于SVN，所以地址改为SVN地址；
	*  s.source_files  = "aaaaa", "aaaaa/**/*.{h,m}"，配置资源文件， *  * *表示递归遍历aaaaa文件夹下的.h、.m文件；
	* aaaaa类似于src文件夹，包含.h,.m,.cpp,.swift文件；当下载自己的私有库到自己的工程中的时候，就会循环遍历里边的文件下载到自己的项目中；
* ![image](/Users/yangxutao/Desktop/屏幕快照 2016-05-23 19.34.59.png)
* * ![image](/Users/yangxutao/Desktop/屏幕快照 2016-05-23 19.44.59.png)
* [点击查看示例](https://guides.cocoapods.org/syntax/podspec.html)
* 编辑好podspec文件后，就可以用自己的私有库了；
* 进入到自己的项目中，创建Podfile文件，编辑Podfile文件，例：
pod 'aaa1.0', :svn => 'http://svn.mobcent.com/svn/ios_client/xttest/tags/aaa1.0'
* 这样就可以




### 补充
####关于subspec
* 当自己的私有库内部包含几个或者大于几个文件夹时，例如分享库，分享库的。h.文件，.bundle文件，这时候就要使用，subspec,它的作用就是能够很好的展示，有层级关系，分好文件夹；
*举个例子：
嵌套subspec:

Pod::Spec.new do |s|
  s.name = 'Root'

  s.subspec 'Level_1' do |sp|
    sp.subspec 'Level_2' do |ssp|
    end
  end
end
例子：
    s.subspec 'manager' do |sp|
        sp.source_files = 'src/manager/**/*'
    end

    s.subspec 'Third' do |sp|
        sp.subspec 'facebook' do |facebook|
            facebook.source_files = 'src/Third/facebook/**/*'
        end

        sp.subspec 'qj' do |qj|
            qj.source_files = 'src/Third/qj/**/*'
        end

        sp.subspec 'tencent' do |tencent|
            tencent.source_files = 'src/Third/tencent/**/*'
        end

        sp.subspec 'weibo' do |weibo|
            weibo.source_files = 'src/Third/weibo/**/*.a','src/Third/weibo/**/*.h'
            weibo.resources = "src/Third/weibo/*.bundle"
        end
    end




### 下边是参考资料链接
* [cocoapods 官方文档](https://guides.cocoapods.org/)
* [编写spec文件](http://ishalou.com/blog/2012/10/16/how-to-create-a-cocoapods-spec-file/)
* [常用命令](https://guides.cocoapods.org/terminal/commands.html)
* [cocoapods 安装](http://www.cnblogs.com/iyuanxiaojun/p/4465850.html)
* [cocoapods 基本用法](http://studentdeng.github.io/blog/2013/09/13/cocoapods-tutorial/)



	


   

