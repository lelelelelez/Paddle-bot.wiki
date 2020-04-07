当你提交一个PR`(Pull_Request)`，你的PR需要经过哪些CI`(Continuous Integration)`。

```mermaid
graph LR
A("PR(test=develop)")-->B(Linux)
A --> C(Mac)
A --> D(Windows)
A --> E(Licese/CLA)  
A --> F(Travis-CI)  
B --> PR_CI_CPU_Py2
B --> PR_CI_CPU_Py2_GCC8
B --> PR_CI_Py3
B --> PR_CI_Inference
B --> PR_CI_Coverage
C --> MAC_PR_CI
C --> MAC_PR_CI_python35
D --> PR_Windows_CI
```

如上图所示，提交一个`PR`，主要需要通过三个端`（Linux/Mac/Windows）`的编译与单测，以及还需要签署CLA协议，通过Travis-CI的代码风格检测，下面对每条`CI`进行简单介绍。

### CLA

贡献者许可证协议`Contributor License Agreements `是指当你要给Paddle贡献代码的时候，需要签署的一个协议。如果不签署那么贡献者发给 Paddle 项目的修改，即`PR`会被 Github 标志为不可被接受，签署了之后，这个`PR`就是可以在 review 之后被接受了。

### Travis-CI

基于pre-commit的代码风格与代码规范检测。

### Linux

#### PR_CI_CPU_Py2

该CI主要的功能是为了检测`develop`分支与当前`PR`分支的增量的API英文文档是否符合规范，以及当变更API或OP需要TPM approval。

CI平均耗时：15min

高峰期可能排队：20min

触发条件：`test=develop`

执行脚本：`paddle/scripts/paddle_build.sh build_and_check`

此CI会经过以下流程：

```mermaid
graph TB
A(编译Develop分支)-->B("1⃣️生成api_dev.spec(dev分支的API列表)") --> C("编译当前PR分支") 
C --> D("验证单测") --> E("2⃣️生成api_pr.spec(PR分支的API列表)") --> F("1⃣️2⃣️增量API的英文文档检测规范性") --> G("API/OP修改需要TPM approval") 

```

#### PR_CI_GPU_Py2_GCC8

该CI主要的功能是为了检测当前PR是否可以成功在GPU上进行编译。

CI平均耗时：35min

高峰期可能排队：5-10min

触发条件：`test=develop`

执行脚本：`paddle/scripts/paddle_build.sh build_only`

此CI会经过以下流程：

```mermaid
graph TB
A(GPU上编译PR分支)
```

#### PR_CI_Py3

该CI主要的功能是为了检测当前PR是否可以通过所有的单测。

CI平均耗时：70min 

高峰期可能排队：4h 

触发条件：`test=develop`

执行脚本：`paddle/scripts/paddle_build.sh cicheck_py35`

此CI会经过以下流程：

```mermaid
graph TB
A(GPU上编译PR分支的py35的版本) --> B("运行单测：单卡case;2卡case;4/8卡case")
```

#### PR_CI_Inference

该CI主要的功能是为了检测当前PR跑预测库与训练库。

触发条件：`test=develop`

执行脚本：`paddle/scripts/paddle_build.sh test_inference`

此CI会经过以下流程：

```mermaid
graph TB
A("编译,生成预测库与训练库")-->B("Testing fluid library for inference")
B --> C("Testing fluid library for training")

```

#### PR_CI_Coverage

该CI主要的功能是为了收集单测的覆盖率。

CI平均耗时：100min 

高峰期可能排队：4h

触发条件：`test=develop`或`test=coverage`

执行脚本：`paddle/scripts/paddle_build.sh cicheck_coverage`

```mermaid
graph TB
A("第一次对UT进行check approval") --> B("编译当前PR的GPU版本") --> C("运行单测:单卡case,2卡case,4/8卡case")
C --> D("获取覆盖率：增量/全量") --> F("1⃣️生成当前PR的UT列表") --> G("再次编译develop分支的gpu版本")
G --> H("2⃣️生成dev分支的UT列表") --> I("1⃣️2⃣️做diff,并做第二次的check approval")
```

### MAC

#### MAC_PR_CI

该PR是为了检测当前PR在MAC系统下的编译与单测是否通过。

CI平均耗时：30min 

高峰期可能排队：25-35min

触发条件：`test=develop`

执行脚本：`paddle/scripts/paddle_build.sh maccheck`

```mermaid
graph TB
A("编译Mac版本") --> B("根据不同的python版本安装不同的paddle") --> C("运行单测")
```

#### MAC_PR_CI_python35

该PR是为了检测当前PR在MAC系统下python35版本的编译与单测是否通过，以及做develop与当前PR的单测增量检测，如有不同，提示需要approval。

CI平均耗时：30min 

高峰期可能排队：35min

触发条件：`test=develop`

执行脚本：`paddle/scripts/paddle_build.sh maccheck_py35`

```mermaid
graph TB
B("编译当前PR的MAC版本") --> C("根据不同的版本python安装paddle")
C --> D(运行单测) --> F("1⃣️生成当前PR的UT列表") --> G("再次编译develop分支")
G --> H("2⃣️生成dev分支的UT列表") --> I("1⃣️2⃣️做diff,并做check approval")
```

### Windows

#### PR_Windows_CI

该PR是为了检测当前PR在Windows系统下编译与单测是否通过，以及做develop与当前PR的单测增量检测，如有不同，提示需要approval。

CI平均耗时：35min 

高峰期可能排队：2h

触发条件：`test=develop`

```mermaid
graph TB
A("清理环境并配置环境") --> B("编译当前PR的Windows版本") --> C("whl测试")
C --> D(运行单测) --> E("Testing fluid library for inference") --> F("1⃣️生成当前PR的UT列表") 
F --> G("再次编译develop分支") --> H("2⃣️生成dev分支的UT列表") --> I("1⃣️2⃣️做diff,并做check approval") 
I --> J("再次清理环境")
```

