http://tools.android.com/tech-docs/new-build-system/user-guide
http://avatarqing.github.io/Gradle-Plugin-User-Guide-Chinese-Verision/
### Gradle构建
* Gradle遵循约定优于配置

### 项目构建基础
* 简单的构建文件
	buildscrip{
		repositories{
			mavenCentral()
		}
		dependencies{
			classpath 'com.android.tools.build:gradle:0.11.1'
		}
	}
	apply plugin: 'android'
	android{
		compileSdkVersion 19
		buildToolsVersion "19.0.0"
	}
	* buildscrip{...}
		这里配置插件库坐标，驱动构建过程
	* apply plugin: 'android'
		引入Gradle的android插件,最新版本为apply plugin: 'com.android.application'
	* android{...}
		配置了所有android项目构建过程需要的参数

* 基本项目结构sourceSets
	* src/main/
	* src/androidTest/
	* 项目源组件
		* 相对于Java Plugin 和Android Plugin
			* java/
			* resources/
		* 相对于Android Plugin 还拥有
			* AndroidManifest.xml
			* res/
			* assets/
			* aidl/
			* rs/
			* jni/
		* 综合
			build
			libs
			src/main
					/AndroidTest
					/main
						/java
						/res
						/assets
						/aidl
						/rs
						/jni
						/AndroidManifest.xml
			build.gradle
	* 默认项目结构不适用时，要重新配置sourceSets
		* java项目默认配置
			sourceSets{
				main{
					java{
						srcDir 'src/java'
					}
					resources{
						srcDir 'src/resources'
					}
				}
			}
		* 使用另一种调用对象的方式
			sourceSets{
				main.java.srcDirs=['src/java']
				main.resources.srcDirs=['src/resources']
			}
		* 示例android项目重新映射成main、tests结构
			android{
				sourceSets{
					main{
						manifest.srcFile 'AndroidManifest.xml'
						java.srcDirs = ['src']
						resources.srcDirs = ['src']
						aidl.srcDirs = ['src']
						renderscript.srcDirs = ['src']
						res.srcDirs = ['res']
						assets.srcDirs = ['assets']
					}
					androidTest.setRoot('tests')
					//setRoot()方法将移动整个目录到一个新的文件夹
					//即 src/androidTest/* 到 test/* 
				}
			}



### 构建任务基础
* gradle属于任务驱动型构建工具，它的构建过程基于task。添加一个插件到构建文件中将自动创建一系列build tasks去执行。
	* Java plugin和Android plugin都会创建以下task:
		* assemble 组合项目的所有输出
		* check 执行所有检查
		* build 执行assemble 和check两个task的工作
		* clean 清空项目的输出

	* 命令行查看task
		gradle tasks
		gradle tasks --all

	* Java plugin的task
		* assemble
			* jar 创建所有输出
		* check
			* test 执行所有测试

	* Android plugin的task
		* assemble 组合项目中的所有输出
		* check 执行所有检查
		* connectedCheck 在一个指定的设备或者模拟器上执行检查，它们可以同时在所有连接的设备上执行
		* deviceCheck 通过APIs连接远程设备来执行检查，这是在CL服务器上使用的
		* build 执行assemble和check
		* clean 清空项目的所有输出
	***
		* 一个Android项目至少拥有两个输出，debug APK和release APK
			每一个输出都拥有自己的标识性task以便能够单独构建它们
			* assemble
				* assembleDebug
				* assembleRelease
			assemble task依赖于这两个task，所以执行assemble将会同时构建出两个APK

		* check task 也拥有自己的依赖
			* check	
				* lint
			* connectedCheck
				* connectedAndroidTest
				* connectedUiAutomatorTest
			* deviceCheck
				* 依赖于test创建时，其它测试扩展插件



* 自定义构建
	* 配置Manifest属性
		* minSdkVersion
		* targetSdkVersion
		* versionName
		* applicationId
		* package Name for the test application
		* Instrumentation test runner
	***
		android{
			compileSdkVersion 19
			buildToolsVersion "19.0.0"
			
			defultConfig{
				versionCode 12
				versionName "2.0"
				minSdkVersion 16
				targetSdkVersion 16
			}
		}
		
		* 属性没有设置时的默认值
			Property Name|Default value in DSL object|Default value
			---|---|---
			versionCode|-1|value from manifest
			versionName|null|value from manifest
			minSdkVersion|-1|value from manifest
			targetSdkVersion|-1|value from manifest
			applicationId|null|value from manifest
			testApplicationId|null|applicationId+".test"
			testInstrumentatinRunner|null|android.test.InstrumentationTestRunner
			signingCofig|null|null
			proguardFile|N/A(set only)|N/A(set only)
			proguardFiles|N/A(set only)|N/A(set only)
	* 构建类型
		* Andorid Plugin默认同时构建debug和release版本
			android{
				buildTypes{
					debug{
						applicationIdSuffix ".debug"
					}
					jnidebug.initWith(buildTypes.debug)
					jnidebug{
						packageNameSuffix ".jnidebug"
						jnidebugBuild true
					}
				}
			}
			以上配置的功能
			* 配置默认的debug构建类型
				将debug版本的包名设置为.debug以便能够同时在一台设备上安装debug和release版本的apk
			* 创建了一个名为jnidebug的构建类型，并且是debug构建类型的副本
				创建一个新构建类型就是简单的在buildType标签下添加一个新的元素，并且可以使用initWith()或者直接使用闭包来配置它
			* 配置jnidebug允许使用JNI组件，添加不一样的报名后缀
			//...TODO
	* 签名配置
		* 应用程序签名需要
			* kestory文件
			* keystory密码
			* key别名
			* key密码
			* 存储类型
		* 默认的debug keystory位置在 $Home/.android/debuig.keystory
			android{
				signingCofigs{
					debug{
						storeFile file("debug.keystore")
					}
					myConfig{
						storeFile file("other.keystore")
						storePassword "android"
						keyAlias "androiddebugkey"
						keyPassword "android"
					}
				}
				buildTypes{
					foo{
						debuggable true
						jniDebugBuild true
						signingConfig signingConfigs.myConfig
					}
				}
			}
	* ProGuard配置
		ProGuard插件是自动添加进来的，如果BuildType的runProguard属性被设置为true,对应的task将会自动创建
		android{
			buildType{
				release{
					runProguard true
					//最新版本应该为 minifyEnabled true
					proguardFiles getDefaultProguardFile('proguard-android.txt')
					//SDK路径下的默认规则文件，使用getDefaultProguardFile()获得完整路径
					//proguard-android.txt和proguard-android-optimize.txt
					//proguardFiles这部分有两段，前一部分代表系统默认的android程序的混淆文件，该文件已经包含了基本的混淆声明，免去了我们很多事，这个文件的目录在 <sdk目录>/tools/proguard/proguard-android.txt , 后一部分是我们项目里的自定义的混淆文件，目录就在 app/proguard-rules.txt , 如果你用Studio 1.0创建的新项目默认生成的文件名是 proguard-rules.pro , 这个名字没关系，在这个文件里你可以声明一些第三方依赖的一些混淆规则，由于是开源项目，9GAG里并未进行混淆，具体混淆的语法也不是本篇博客讨论的范围。最终混淆的结果是这两部分文件共同作用的。
				}
			}
			productFlavors{
				//定制产品版本，渠道包
				flavor1{}
				flavor2{
					proguardFile 'some-other-rules.txt'
				}
			}
		}
* Dependencies,Android Libraries,多项目设置
	* 配置选项
		APK默认配置了两个或两个以上的编译配置：compile和<buildtype>Compile.
		创建一个新的Build Type将会自动创建一个基于它名字的新配置
		* compile
		* androidTestCompile
		* debugCompile
		* releaseCompile
	* 二进制包
		* 本地
			dependencies{
				compile files('libs/foo.jar')
			}
		* 远程
			repositories{
				mavenCentral()
			}
			dependencies{
				compile 'com.google.guava:guava:11.0.2'
			}
			android{
				...
			}
	* 多项设置
		MyProject/
			| settings.gradle
			+ app/
				| build.gradle
			+ libraries/
				| build.gradle
			+ lib2/
				| build.gradle
		settings.gradle内容
			include ':app',':libraries:lib1',':libraries:lib2'
		:app依赖
			dependencies{
				compile project(':libraries:lib1')
			}
	* 库项目
		* 虽然使用的插件不同，构建库项目与构建应用代码仍相同
			buildscript{
				repositories{
					maveCentral()
				}
				
				dependencies{
					classpath 'com.android.tools.build:gradle:0.5.6'
				}
			}
			
			apply plugin: 'android-library'
			//最新版本为 apply plugin: 'com.android.library'
			
			android{
				compileSdkVersion 15
			}
		* 主项目和库项目的区别
			* 库项目的main输出是.aar包(代表Android的归档文件)
				它组合了编译代码和资源。
				一个库项目同样也可以独立于应用程序生成一个测试用的apk来测试
			* 标识Task同样适用于库项目(assembleDebug,assembleRelease),因此在命令行上与构建主项目没什么不同
			* 大部分BuildType的配置不适用于库项目，但是可以根据是否被其他项目使用或者是否用来使用自定义的sourceSet改变库项目的内容
		* 引用库项目
			dependencies{
				compile project(':libraries:lib1')
				compile project(':libraries:lib2')
			}
		* 库项目发布
			android{
				defautPublishConfig "debug"
			}
			//..TODO
* 测试
	* 基础和配置
		androidTest下sourceSet，会构建一个使用Android测试框架的测试应用程序。包含单元测试，集成测试，UI自动化测试。
		测试sourceSet会自动生成AndoridManifest.xml文件，所以不需要包含它。
		* 测试应用配置：
			* testPackageName
			* testInstrumentatinRunner
			* testHandleProfiling
			* testfunctionalTest
		* 在defaultConfig对象中配置
			android{
				defultConfig{
					testPackageName "com.test.foo"
					testInstrumentatinRunner "android.test.InstrumentationTestRunner"
					testHandleProfiling true
					testFuncitonalTest true
				}
			}
		* 依赖
			dependencies{
				androidTestCompile 'com.google.guava:guava:11.0.2'
			}
		* 通过assembleTest task来构建，不依赖于main中的assemble task需要，手动设置	
		* 只有一个debug BuildType默认被测试
			也可以自定义
				android{
					...
					testBuildType "staging"
				}
	* 运行测试
		* connectedCheck要求一个连接的设备来启动，依赖于androidTest
			* 确认应用和测试应用都被构建
			* 安装这两个应用
			* 运行这些测试
			* 卸载这两个应用
		* 测试结果被保存为XML
			* 路径为_build/androidTest-results_
			* 自定义配置
				android{
					...
					testOptions{
						resultsDir="$project.buildDir/foo/results"
					}
				}
		* 报告位置为build/reports/androidTests
			路径可以自定义
				android{
					...
					testOptions{
						reportDir="$project.buildDir/foo/report"
					}
				}
		* 多项目报告
			buildscript{
				repositories{
					maveCentral()
				}
			}
			dependencies{
				classpath 'com.android.tools.build:gradle:0.5.6'
			}
			apply plugin: 'android-reporting'
			//必须在根目录build.gradle文件中添加
			
			输入命令行运行所有测试合并所有报告
				gradle deviceCheckmergeAndroidReports --continue
	* Lint支持
		* Lint是一个可以检查Andorid项目中存在的问题的工具
			可以为项目中特定的Variant版本运行lint,也可以为所有Variant都运行lint。
		* 配置
			```gradle
			android{
				lintOptions{
					// set to true to turn off analysis progress reporting by lint
					quiet true
					// if true, stop the gradle build if errors are found
					abortOnError false
					// if true, only report errors
					ignoreWarnings true
					// if true, emit full/absolute paths to files with errors (true by default)
					//absolutePaths true
					// if true, check all issues, including those that are off by default
					checkAllWarnings true
					// if true, treat all warnings as errors
					warningsAsErrors true
					// turn off checking the given issue id's
					disable 'TypographyFractions','TypographyQuotes'
					// turn on the given issue id's
					enable 'RtlHardcoded','RtlCompat', 'RtlEnabled'
					// check *only* the given issue id's
					check 'NewApi', 'InlinedApi'
					// if true, don't include source code lines in the error output
					noLines true
					// if true, show all locations for an error, do not truncate lists, etc.
					showAll true
					// Fallback lint configuration (default severities, etc.)
					lintConfig file("default-lint.xml")
					// if true, generate a text report of issues (false by default)
					textReport true
					// location to write the output; can be a file or 'stdout'
					textOutput 'stdout'
					// if true, generate an XML report for use by for example Jenkins
					xmlReport false
					// file to write report to (if not specified, defaults to lint-results.xml)
					xmlOutput file("lint-report.xml")
					// if true, generate an HTML report (with issue explanations, sourcecode, etc)
					htmlReport true
					// optional path to report (default will be lint-results.html in the builddir)
					htmlOutput file("lint-report.html")

					// set to true to have all release builds run lint on issues with severity=fatal
					// and abort the build (controlled by abortOnError above) if fatal issues are found
					checkReleaseBuilds true
					// Set the severity of the given issues to fatal (which means they will be
					// checked during release builds (even if the lint target is not included)
					fatal 'NewApi', 'InlineApi'
					// Set the severity of the given issues to error
					error 'Wakelock', 'TextViewEdits'
					// Set the severity of the given issues to warning
					warning 'ResourceAsColor'
					// Set the severity of the given issues to ignore (same as disabling the check)
					ignore 'TypographyQuotes'
				}
			}
            ```
* 构建变种版本Variants
	* 使用情景
		* 同一个应用的不同版本。例如免费和收费版
		* 同一个应用打包成不同的apk
		* 综合1和2
	* productFlavors不同定制的产品
		android{
			...
			productFlavors{
				flavor1{
					...
				}
				flavor2{
					...
				}
			}
		}
	* BuildType+ProductFlavor=Build Variant
		* Flavor1-debug
		* Flavor1-release
		* Flavor2-debug
		* Flavor2-release
	* flavor设置
		android {
			...
			defaultConfig{
				minSdkVersion 8
				versionCode 10
			}
			
			productFlavors{
				flavor1{
					packageName "com.example.flavor1"
					versionCode 20
				}
				flavor2{
					packageName "com.example.flavor2"
					minSdkVersion 14
				}
			}
		}
		* productFlavors与defaultConfig共享相同的属性
			flavor可以重设defaultConfig的值
			* 'flavor1'
				* 'packageName':com.example.flavor1
				* 'minSdkVersion':8
				* 'versionCode':20
			* 'flavor2'
				* 'packageName':com.example.flavor2 
				* 'minSdkVersion':14
				* 'versionCode':10
			* 通常BuildType的配置会覆盖其他的配置
				packageNameSuffix会被追加到productFlavor的packageName上
			* 也有可以同时在BuildType和productFlavor中设置
				个别为主
				* signingConfig
					* android.buildTypes.release.signingCofig来为所有release包共享形同的signingConfig
					* android.productFlavors.*.signingCofig为每一个release包指定signingConfig
			* productFlavor可以有自己的依赖关系
				dependencies{
					flavor1Compile "..."
				}
			* 产生构建任务
				* assemble<Variant Name> 允许直接构建一个Variant,assembleFlavor1Debug
				* assemble<BuildType Name>允许构建BuildType下的所有apk,assembleDebug将会构建Flavor1Debug和Flavor2Debug
				* assemble<ProductFlavor Name>允许构建指定flavor的所有apk,assembleFlavor1将会构建Flavor1Debug和Flavor1Release
				* assemble 会构建所有组合的Variant
			* 产生测试任务
				可以有自己的依赖
				dependencies{
					androidTestFlavor1Compile "..."
				}
			* flavorGroups
				android{
					...
					
					flavorGroups "abi","version"
					
					pruductFlavors{
						freeapp{
							flavorGroup "version"
							...
						}
						x86{
							flavorGroup "abi"
							...
						}
						...
					}
				}
				每一个Variant版本配置由几个Product Flavor对象决定
					* android.defaultConfig
					* 一个来自abi组中的对象
					* 一个来自version组中的对象
* 高级构建自定义
	* 构建选项
		* 默认值是"1.6"。这个设置影响所有task编译Java源代码
			android{
				compileOptions{
					sourceCompatibility="1.6"
					targetCompatibility="1.6"
				}
			}
		* aapt
			//影响所有使用aapt的task
			android{
				aaptOptions{
					ignoreAssetsPattern "!.svn:!.git:!.ds_store:!*.scc:.*:<dir>_*:!CVS:!thumbs.db:!picasa.ini:!*~"
					noCompress 'foo','bar'
				}
			}
		* dex选项
			//应用所有使用dex的task
			dexOptions{
				incremental false
				preDexLibraries=false
				jumboMode=false
			}
	* 操作task
		* applicationVariants(app plugin)
		* libraryVariants(library plugin)
		* testVariants(两个plugin都适用)
		使用三个collection中的一个都会出发所有对应的task
		android.applicationVariants.each{variant->
			...
		}
		
		* 三个variant共享属性
			属性名|属性类型|说明
			---|---|---
			name|String|Variant的名字，必须是唯一
			description|String|Variant的描述说明
			dirName|String|Variant的子文件夹名，必须唯一。可能会有不止一个子文件夹例如"debug/flavor1"
			baseName|String|Variant输出的基础名字，必须唯一
			outputFile|File|Variant的输出，可读写属性
			processManifest|ProcessManifest|处理Manifest的task
			aidlCompile|AidlCompile|编译AIDL文件的task
			renderscriptCompile|RenderscriptCompile|编译Renderscript文件的task
			mergeResources|MergeResources|混合资源文件的task
			mergeAssets|MergeAsserts|混合asset的task
			processResource|ProcessAndroidResources|处理并编译资源文件的task
			javaCompile|JavaCompile|编译Java源代码的task
			generateBuildConfig|GenerateBuildConfig|生成BuildConfig类的task
			javaCompile|javaCompile|编译java源代码的task
			assemble|DefaultTask|Variant的标志性assemble task
		* ApplicationVariant类还有附加属性
			属性名|属性类型|说明
			---|---|---
			buildType|BuildType|Variant的BuidType
			productFlavors|List|Variant的ProductFlavor。一般不为空但也允许空
			mergedFlavor|Product-Flavor|android.defaultConfig和variant.productFlavors的合并
			signingConfig|SigningConfig|Variant使用的SigningConfig对象
			isSigningReady|boolean|如果是true则表明这个Variant已经具备了所有需要签名的信息
			testVariant|BuildVariant|将会测试这个Variant的TestVariant。
			dex|Dex|将代码打包成dex的task。如果这个Variant是个库这个值可为空
			packageApplication|PackageApplication|打包最终APK的task。是个库可为空
			zipAlign|ZipAlign|zip压缩APK的task，是个库或APK不能被签名这个值可以为空
			install|DefaultTask|负责安装的task,不能为空
			uninstall|DefaultTask|负责卸载的task
		* LibraryVariant类附加属性
			属性名|属性类型|说明
			---|---|---
			buildType|BuildType|Variant的BuidType
			mergedFlavor|ProductFlavor|The defaultConfig values
			testVariant|BuildVariant|用于测试这个Variant
			packageLibrary|Zip|用于打包库项目的aar文件。如果是个库项目，这个值不能为空
		* TestVariant类附加属性
			属性名|属性类型|说明
			---|---|---
			buildType|BuildType|Variant的BuidType
			productFlavors|List|Variant的ProductFlavor。一般不为空但也允许空
			mergedFlavor|Product-Flavor|android.defaultConfig和variant.productFlavors的合并
			signingConfig|SigningConfig|Variant使用的SigningConfig对象
			isSigningReady|boolean|如果是true则表明这个Variant已经具备了所有需要签名的信息
			testVariant|BuildVariant|TestVariant测试的BaseVariant
			dex|Dex|将代码打包成dex的task。如果这个Variant是个库这个值可为空
			packageApplication|PackageApplication|打包最终APK的task。是个库可为空
			zipAlign|ZipAlign|zip压缩APK的task，是个库或APK不能被签名这个值可以为空
			install|DefaultTask|负责安装的task,不能为空
			uninstall|DefaultTask|负责卸载的task
			connectedAndroidTest|DefaultTask|在连接设备上执行Android测试的task
			providerAndoridTest|DefaultTask|使用扩展API执行Android测试的task
	* 使用JDK_1.7
		android{
			compileSdkVersion 19
			buildToolsVersion "19.0.0"
			
			defultConfig{
				minSdkVersion 7
				targetSdkVersion 19
			}
			compileOptions{
				sourceCompatibility JavaVersion.VERSION_1_7
				targetCompatibility JavaVersion.VERSION_1_7
			}
		}
		














