https://dongchuan.gitbooks.io/gradle-user-guide-/content/
### 构建脚本基础
* Gradle 里的所有东西都是基于
	* projects(项目)
	* tasks(任务)
	每个project是由一个或多个task构成。

* 定义与执行task
	build.gradle文件中
    `task hello{doLast{...}}`

    `task hello<<{...}`
    <<操作符是doLast的简单别称

* 命令行执行任务
	`gradle -q hello`
	-q 是quite模式，不输出gradle日志信息

***
* 依赖
```gradle
	task hello(dependsOn: 'count')<<{
		println "hello!"
	}
	//使用groovy
	task count<<{
		4.times{println "$it "}
	}
```
* 动态任务
	4.times{counter->
		task "task$counter"<<{
			println "number $counter"
		}
	}
	//动态创建了task0、1、2、3
	task0.dependsOn task1,task2
	//通过API访问任务添加依赖

* 使用已存在的task
	task hello << {
		println "hello one"
	}
	hello.doFirst{
		println "hello first"
	}
	hello.doLast{
		println "hello last"
	}
	hello <<{
		println "hello"
	}
	//加入行为 doFirst 和 doLast 可以被执行多次
	//当任务执行的时候，在动作列表里的动作将被按顺序执行
* 短标记$
	task hello << {
		println "hello one"
	}
	hello.doLast{
		println "$hello.name"
	}
	//短标记$
	//可以访问一个存在的任务
	//也就是每个任务都可以作为构建脚本的属性
	//name是任务的默认属性

* 自定义属性
	task myTask{
		ext.myProperty="myValue"
	}
	task printTaskProperties<<{
		println myTask.myProperty
	}

* 默认任务
	defaultTasks 'clean','run'
	task run<<{
		println "myRun"
	}
	task clean<<{
		println "myClean"
	}

* 通过DAG配置
	task a<<{
		println "task a version=$version"
	}
	task b(dependsOn: a)<<{
		println "task b"
	}
	gradle.taskGraph.whenReady{taskGraph->
		if(taskGraph.hasTask(b)){
			version='1.0'
		}else{
			version='1.0-SNAPSHOT'
		}
	}



### 使用Java插件 apply plugin: 'java'

* java项目命令
```dos
	gradle tasks
	#列出项目的所有任务
	gradle properties
	#列出项目的所有属性
	gradle build
	gradle clean
	gradle assemble
	gradle check
```
* 外部依赖
	repositories{
		mavenCentral()
	}
	dependencies{
		...
	}

* 定制项目
	* 定制MANIFEST.MF文件
	sourceCompatibility=1.5
	version = '1.0'
	jar{
		manifest{
			attributes 'Implementation-Title': 'Gradle Quickstart','Implementation-Version':version
		}
	}
	* 测试阶段加入系统属性
	test{
		systemProperties 'property': 'value'
	}

* 发布JAR文件
	uploadArchives{
		repositories{
			flatDir{
				dirs 'repos'
			}
		}
	}
	运行gradle uploadArchives

* 创建Eclipse项目
	apply plugin: 'eclipse'
	运行gradle eclipse
***
* 完整的构建文件 build.gradle
	apply plugin: 'java'
	apply plugin: 'eclipse'

	sourceCompatibility = 1.5
	version = '1.0'
	jar {
		manifest {
			attributes 'Implementation-Title': 'Gradle Quickstart', 'Implementation-Version': version
		}
	}

	repositories {
		mavenCentral()
	}

	dependencies {
		compile group: 'commons-collections', name: 'commons-collections', version: '3.2'
		testCompile group: 'junit', name: 'junit', version: '4.+'
	}

	test {
		systemProperties 'property': 'value'
	}

	uploadArchives {
		repositories {
		   flatDir {
			   dirs 'repos'
		    }
		}
	}

### 多项目构建

multiproject/
|--api/
|--services/webservice/
|--shared/
shared目录包含被api和webservice共享的代码

* 定义一个多项目构建
	必须在项目源代码根目录创建**settings.gradle**文件
	配置：
		include "shared","api","services:webservice","services:shared"
* 子项目通用配置
	subprojects{
		apply plugin: 'java'
		apply plugin: 'eclipse-wtp'

		repositories {
		   mavenCentral()
		}

		dependencies {
			testCompile 'junit:junit:4.11'
		}

		version = '1.0'

		jar {
			manifest.attributes provider: 'gradle'
		}
	}
* 项目间依赖
	api/build.gradle
	dependencies{
		compile project(':shared')
	}


### 依赖管理
* 依赖配置
	Java插件定义的标准配置
	* compile
		用来编译项目源代码的依赖
	* runtime
		在运行时被生成的类使用的依赖。默认也包含了编译时的依赖
	* testCompile
		编译测试代码的依赖。默认包含上面两种依赖
	* testRuntime
		运行测试所需要的依赖。默认包含上面三种依赖

* 外部依赖
	dependencies{
		compile group: 'org.hibernate',name: 'hibernate-core',version: '3.6.7.Final'
	}
	简写形式
	dependencies{
		compile 'org.hibernate:hibernate-core:3.6.7.Final'
	}

* 仓库
	Gradle不默认定义任何仓库，自己需要至少定义一个库
	repositories{
		mavenCentral()
	}	
	或者远程的maven
	repositories{
		maven{
			url "http://repo.mycompany.com/maven2"
		}
	}
	或者远程的Ivy仓库
	repositories{
		ivy{
			url "http://repo.mycompany.com/repo"
		}
	}
* 发布		
	发布一个Ivy库
	uploadArchives{
		repositories{
			ivy{
				credentials{
					username "username"
					password "pw"
				}
				url "http://repo.mycompany.com"
			}
		}
	}
	发布到maven库
	apply plugin: 'maven'
	uploadArchives{
		repositories{
			mavenDeployer{
				repositories(url："file://localhost/tmp/myRepo/")
			}
		}
	}

### 其它插件的使用
* 使用Groovy插件 apply plugin: 'groovy'
	Groovy插件会同时把Java插件加入到项目里
	使用Groovy编译任务，必须声明Groovy的版本和Groovy库的位置
	apply plugin: 'eclipse'
	apply plugin: 'groovy'
	repositories{
		mavenCentral()
	}
	dependencies{
		compile 'org.codehaus.groovy:groovy-all:2.3.3'
	}
		
* 构建WAR文件、运行web应用
	* apply plugin: 'war'
	* apply plugin: 'jetty'	
	jetty plugin继承自War plugin
	使用gradle jettyRun 会把工程启动部署到jetty容器中
	使用gradle jettyRunWar 会打包并启动部署到jetty容器中

### Gradle命令行	
* gradle compile test
	依次调用compile和test任务
* gradle dist -x test
	排除任务 test，即使它是dist任务的依赖
* --continue参数
	失败后继续执行构建
* 简化任务名
	gradle dist > gradle di
	gradle compileTest > gradle cT
* 选择执行构建
	调用gradle命令时，默认总是构建当前目录下的文件，可以使用-b或-p,选择其他目录的文件，
	此时settings.gradle将不再生效。
	-b 用以指定脚本具体所在位置
	-p 用以指定脚本目录即可
* 构建信息收集
	* gradle projects
		列出子项目名称列表和描述信息
		描述信息可用description属性来指定
		description= 'The share api for the app'
	* gradle tasks
		显示项目中所有任务以及任务的描述
		--all参数来显示任务与任务之间的关系
	* gradle help --task someTask
		显示指定任务的详细信息
	* gradle dependencies
		获取依赖列表
		--configuration testCompile查看指定任务的依赖情况
	* gradle dependencyInsight
		查看指定的依赖
	* gradle properties
		项目所有属性列表
	* --profile参数
		收集构建期间的信息并保存到build/reports/profile目录下
	* gradle --gui
		启用图形界面


### 构建脚本
* Gradle在构建脚本中的每个项目上都创建并关联了一个Project类型的对象，当构建脚本执行时，它会去配置所关联的Project对象。
	* 构建脚本中每个被调用的方法(这些方法并未在脚本中定义)都被委托给当前的Project对象
	* 构建脚本中每个被操作的属性(这些属性并未在脚本中定义)都被委托给当前的Project对象

	println name
	println project.name
	输出结果：
	>gradle -q check
	projectName
	projectName

* 标准项目属性
	Project常用属性：
	Name|Type|Default Value
    ---|---|---
	project|Project|Project实例对象
	name|String|项目目录的名称
	path|String|项目的绝对路径
	description|String|项目描述
	projectDir|File|包含构建脚本的目录
	build|File|projectDir/build
	group|Object|未具体说明
	version|Object|未具体说明
	ant|AntBuilder|Ant实例对象
* 脚本API
	当Gradle执行一个脚本是，它会将这个脚本编译为实现了Script的类。
	也就是说所有的属性和方法都是在Script接口中声明的，由于你的脚本实现了Script接口，所以你可以再自己的脚本中使用它们。
* 声明变量
	* 局部变量(local)
		def dest="dest"
	* 扩展属性(extra)
		Gradle领域模型中所有被增强的对象能够拥有自己定义的属性。
		包括但不仅限于projects,tasks,还有source sets.
		//ext扩展可一次添加多个属性
		ext{
			springVersion="3.1.0.RELEASE"
			emailNotification="build@master.org"
		}
		***
		```gradle
			apply plugin: 'java'
			ext{
				myName="aaa"
				totalLines="50"
			}

			sourceSets.all{``````
				ext.purpose=null
			}

			sourceSets{
				main{
					purpose="main"
				}
				test{
					purpose="test"
				}
				plugin{
					purpose="main"
				}
			}

			task printPurpose<<{

				println myName
				println totalLines
				sourceSets.matching{
					it.purpose=="main"
				}.each{
					println it.name
				}
			}
		```
### Groovy基础
	
	
	
### 深入了解Tasks
* tasks定义
		task hello<<{...}
		task(hello)<<{...}
		task('hello')<<{...}
		tasks.create(name: 'hello')<<{...}
	
* tasks定位
		task hello
		println project.hello.name
		println tasks.hello.name
		println tasks['hello'].name
		println tasks.getByPath(':hello').path

		project(':projectA'){
			task ppp
		}
		println tasks.getByPath(':projectA:ppp').name
		
* 配置tasks
		task myCopy(type: Copy){
			from 'resources'
			into 'target'
			include('**/*.txt', '**/*.xml', '**/*.properties')
		}
* task依赖	
		task('hello',dependsOn: 'init')<<{
			println 'hello'
		}
		task init<<{
			println 'init'
		}
		//task对象加入依赖
		task a<<{
			println 'a'
		}

		task b<<{
			println 'b'
		}

		a.dependsOn 'b'
		//项目间依赖
		project(':projectA'){
			task d<<{
				println 'd'
			}
		}
		task c(dependsOn: ':projectA:d')<<{
			println 'c'
		}

		subprojects{
			apply plugin: 'java'
		}

		//闭包加入依赖
		task e<<{
			println 'e'
		}
		task f<<{
			println 'f'
		}

		task finalA<<{
			println 'finalA'
		}

		task finalB<<{
			println 'finalB'
		}

		e.dependsOn{
			tasks.findAll{task->
				task.name.startsWith('final')
			}
		}
	
* tasks排序
		a.shouldRunAfter b
		a.mustRunAfter b

* task加描述
		task a<<{
			description 'task a is 少时诵诗书'
			println a.description
		}
	
* tasks替换
		task copy(type: Copy)<<{
			println 'old copy'
		}

		task copy(overwrite: true)<<{
			println('new copy')
		}
	
* tasks执行控制
	* onlyIf
		task hello<<{
			println 'hello'
		}
		task init<<{
			println 'init'
		}
		hello.onlyIf{
			project.hasProperty('init')
		}		
	* StopExecutionException
			//之后的执行以及所有紧跟它的动作都会被跳过，构建将会执行下一个任务
			task hello<<{
				println 'hello'
			}
			task init<<{
				throw new StopExecutionException()
				println 'init'
			}
			hello.dependsOn init		
			输出：
			>gradle -q hello
			hello			
	* 激活和注销tasks
			每一个任务都有一个已经及活动标记(enabled flag),这个标记一般默认为true,将它设置为false,那它的任何动作都不会被执行。
			init.enabled=false			
	* task UP-TO-DATE
			使用Gradle的up-to-date检测，需要定义任务的输入和输出
			每个任务都有输入和输出属性，使用这些属性来声明任务的输入和输出
			task a{
				inputs.file srcFile
				outputs.dir destDir
				doLast{...}
			}
	* task规则
			tasks.addRule('Pattern: ping<ID>'){String taskName->
				if(taskName.startsWith("ping")){
					task(taskName)<<{
						println taskName
					}
				}
			}
			task a
			a.dependsOn ping1,ping2	
	* final tasks
			task a<<{
				throw new RuntimeException("aaa")
				println 'a'
			}

			task b<<{
				println 'b'
			}

			a.finalizedBy b			
	* 补充
			* Gradle属性和system属性设置
				* 通过-D,-P命令
				* 通过gradle.properties文件
			* 引用其他的脚本配置
				apply from: 'other.gradle'
			* 引用其他的脚本内的对象
				14.12.3//TODO
			* 配置任意对象
				14.12.4//TODO
	* 缓存
			Gradle默认在.gradle目录缓存编译后的脚本
			使用（Gradle --recompile--scripts//TODO）强制重新编译脚本并缓存
		
### 文件操作	
*  获得文件对象
			File cofigFile=file('aa.txt')//参数为绝对路径、相对路径、File对象
			FileCollection collection=files('aa.txt',new File('bb.txt'),['cc.txt','dd.txt'])//File集合
			FileTree tree=fileTree(dir: 'src/main')//以一个基准目录创建一个文件树
			FileTree zip=zipTree('someFile.zip')//创建一个zip文件
			FileTree tar=tarTree('someFile.tar')//创建一个tar文件
			FileTree someTar=tarTree(resources.gzip('someTar.ext'))//明确指定压缩方式
* 复制文件//TODO
			task myCopy(type: Copy){
				from 'a/新建文本文档.txt'
				into 'b'
			}			
* 同步任务
			task libs(type: Sync){
				from configuration.runtime
				into "$buildDir/libs"
			}
			//维护build/libs目录下项目运行时的依赖
* 创建归档文件//TODO对归档文件解压报找不到路径bug
		apply plugin: 'java'
		version 1.0
		archivesBaseName='gradleExcersice'

			task zip(type: Zip){
				appendix='wrapper'
				classifier='src'
				from 'someDir'
				//into()方法指定什么时候结束，可选择性使用
			}
			println zip.archivePath			
			***
			归档任务属性
			属性名|类型|默认值|描述
			---|---|---|---
			archiveName|String|baseName-appendix-version-classifier.extension|文件名
			archivePath|File|destinationDir/archiveName|生成文件绝对路径
			destinationDir|File|取决于文档类型，JAR和WAR使用project.buildDir/distributions。project.buidDir/libraries。ZIP和TAR|文件目录
			baseName|String|project.name|文件名基础部分
			appendix|String|null|文件名附加部分
			version|String|project.version|文件名版本部分
			classifier|String|null|文件名分类部分
			extension|String|取决于文档类型和压缩类型：zip,jar,war,tar,tgz,tbz2.|归档文件的扩展名
### ...//TODO			
		
### Gradle plugin		
* 类型
		* 脚本插件
		* 二进制插件
* 应用插件
	通过Project.apply()方法完成
	* 脚本插件
			apply from: 'other.gradle'
	* 二进制插件
			apply plugin: 'java'
	* buildscript块应用插件
			已发布为外部jar文件的二进制插件使用
			buildscript{
				repositories{
					jcenter()
				}
			
				dependencies{
					classpath "com.jfrog.bintray.gradle:gradle-bintray-plugin:0.4.1"
				}
			}
			apply plugin:"com.jfrog.bintray"
	* 使用插件的DSL
		* 核心插件
				plugins{
					id 'java'
				}
		* 社区插件
				plugins{
					id "com.jfrog.bintray" version "0.4.1"
				}
		* 语言插件
			Plugin Id|自动应用|协同工作|描述
			---|---|---|---
			java|java-base|-|java编译，测试及绑定能力
			groovy|java，groovy-base|-|groovy项目构建增加支持
			scala|java，scala|-|增加对Scala项目的构建支持
			antlr|java|-|增加了对使用ANTLR的生成解析器的支持
	
### Java插件		
* 使用 apply plugin: 'java'
* 资源设置
		设置编译和执行的源文件
* 项目默认布局
	Directory|Meaning
		---|---
		src/main/java|java源文件
		src/main/resources|产品资源
		src/test/java|测试源文件
		src/test/resources|测试资源
		src/sourceSet/java|指定资源设置的java源码
		src/sourceSet/resources|指定资源设置的资源
		
* 改变项目布局
			sourceSet{
				main{
					java{
						srcDir 'src/java'
					}
					resources{
						srcDir 'src/resources'
					}
				}
			}
* 公共属性
	属性名称|类型|默认值|描述
			---|---|---|---
			reportsDirName|String|reports|在构建目录的生成报告的文件夹名
			reprotsDir|File|buildDir/reportsDirName|该目录下会生成报告
			testResultsDirName|String|test-results|在构建目录的测试结果的result.xml的存放目录名
			testResultsDir|File|buildDir/testResultsDirName|测试结果的result.xml文件会存放在该文件夹中
			testReportDirName|String|tests|在构建目录的测试报告的文件夹名
			testReportDir|File|reportsDir/testReportDirName|测试的测试报告会存放在该目录下
			libsDirName|String|libs|在构建目录下的类库文件夹名
			libsDir|File|buildDir/libsDirName|该目录下存放类库
			distsDirName|String|distributions|在构建目录下的distributions文件夹名
			distsDir|File|buidDir/distsDirName|该目录下存放生成的distributions
			docsDirName|String|在构建目录下的doc文件夹名|
			docsDir|File|buildDir/docsDirName|该目录下存放生成的文档
			dependencyCacheDirName|String|dependency-cache|在构建目录下的依赖缓存文件夹名
			dependencyCacheDir|File|buildDir/dependencyCacheDirName|该目录用来缓存源依赖信息
			
	属性名称|类型|默认值|描述
			---|---|---|---
			sourceSets|SourceSetContainer|Not null|包含项目的资源设置
			sourceCompatibility|JavaVersion|当前使用的JVM版本|java编译版本
			targetCompatibility|JavaVersion|sourceCompatibility|生成class文件的java版本
			archievesBaseName|String|projectName|用于.jar文件或者.zip存档的基本名称
			manifest|Mainfest|an empty manifest|清单中包括所有的JAR文件
			
			
			
			
		
		
		
		
		
		
		
		


		
		
		
		

