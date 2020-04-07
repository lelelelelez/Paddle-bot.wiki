当你提交一个PR`(Pull_Request)`，你的PR需要经过哪些CI`(Continuous Integration)`。



![](https://raw.githubusercontent.com/wiki/lelelelelez/Paddle-bot/image/PR_CI.png)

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

![](https://raw.githubusercontent.com/wiki/lelelelelez/Paddle-bot/image/PR_CI_CPU_Py2.png)

#### PR_CI_GPU_Py2_GCC8

该CI主要的功能是为了检测当前PR是否可以成功在GPU上进行编译。

CI平均耗时：35min

高峰期可能排队：5-10min

触发条件：`test=develop`

执行脚本：`paddle/scripts/paddle_build.sh build_only`

此CI会经过以下流程：

![](https://raw.githubusercontent.com/wiki/lelelelelez/Paddle-bot/image/PR_CI_GPU_Py2_GCC8.png)

#### PR_CI_Py3

该CI主要的功能是为了检测当前PR是否可以通过所有的单测。

CI平均耗时：70min 

高峰期可能排队：4h 

触发条件：`test=develop`

执行脚本：`paddle/scripts/paddle_build.sh cicheck_py35`

此CI会经过以下流程：

![](https://raw.githubusercontent.com/wiki/lelelelelez/Paddle-bot/image/PR_CI_Py3.png)

#### PR_CI_Inference

该CI主要的功能是为了检测当前PR跑预测库与训练库。

触发条件：`test=develop`

执行脚本：`paddle/scripts/paddle_build.sh test_inference`

此CI会经过以下流程：

![](https://raw.githubusercontent.com/wiki/lelelelelez/Paddle-bot/image/PR_CI_inference.png)

#### PR_CI_Coverage

该CI主要的功能是为了收集单测的覆盖率。

CI平均耗时：100min 

高峰期可能排队：4h

触发条件：`test=develop`或`test=coverage`

执行脚本：`paddle/scripts/paddle_build.sh cicheck_coverage`

![](https://raw.githubusercontent.com/wiki/lelelelelez/Paddle-bot/image/PR_CI_Coverage.png)

### MAC

#### MAC_PR_CI

该PR是为了检测当前PR在MAC系统下的编译与单测是否通过。

CI平均耗时：30min 

高峰期可能排队：25-35min

触发条件：`test=develop`

执行脚本：`paddle/scripts/paddle_build.sh maccheck`

![](https://raw.githubusercontent.com/wiki/lelelelelez/Paddle-bot/image/Mac_PR_CI.png)

#### MAC_PR_CI_python35

该PR是为了检测当前PR在MAC系统下python35版本的编译与单测是否通过，以及做develop与当前PR的单测增量检测，如有不同，提示需要approval。

CI平均耗时：30min 

高峰期可能排队：35min

触发条件：`test=develop`

执行脚本：`paddle/scripts/paddle_build.sh maccheck_py35`

![](https://raw.githubusercontent.com/wiki/lelelelelez/Paddle-bot/image/Mac_PR_CI_python35.png)

### Windows

#### PR_Windows_CI

该PR是为了检测当前PR在Windows系统下编译与单测是否通过，以及做develop与当前PR的单测增量检测，如有不同，提示需要approval。

CI平均耗时：35min 

高峰期可能排队：2h

触发条件：`test=develop`

![](https://raw.githubusercontent.com/wiki/lelelelelez/Paddle-bot/image/PR_Windows_CI.png)



