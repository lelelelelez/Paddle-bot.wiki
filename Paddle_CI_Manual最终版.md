当您提交一个PR`(Pull_Request)`，您的PR需要经过哪些CI`(Continuous Integration)`，下表以触发`develop`分支的为例展示您需要通过的CI流程。

<table>
  <tr>
      <th>触发条件</th>
      <th>平台/任务名称</th>
      <th>CI名称</th>  
  </tr >
  <tr >
      <td rowspan="10">test=develop</td>
      <td rowspan="5">Linux</td>
      <td>PR_CI_CPU_Py2</td>
  </tr>
  <tr>
      <td>PR_CI_CPU_Py2_GCC8</td>
  </tr>
  <tr>
      <td>PR_CI_Py3</td>
  </tr>
  <tr>
      <td>PR_CI_Inference</td>
  </tr>
  <tr><td>PR_CI_Coverage</td>
  </tr>
  <tr>
      <td rowspan="2">Mac</td>
      <td>MAC_PR_CI</td>
  </tr>
  <tr>
      <td>MAC_PR_CI_python35</td>
  </tr>
  <tr>
      <td>Windows</td>
      <td>PR_Windows_CI</td>
  </tr>
  <tr>
      <td >Licese/CLA</td>
      <td>license/cla</td>
  </tr>
  <tr>
      <td >Travis-CI</td>
      <td >continuous-integration/travis-ci/pr </td>
  </tr>
</table>

如上表所示，提交一个`PR`，您需要签署CLA协议，需要通过三个端`（Linux/Mac/Windows）`的编译与单测以及通过Travis-CI的代码风格检测。

**<font color=red>需要注意的是：您需要在commit中添加说明（commit message）以触发CI，写法如下：</font>**

```shell
# 触发develop分支的CI
git commit -m 'test=develop'

# 触发release/1.1分支的CI
git commit -m 'release/1.1'
```

下面以触发`develop`分支为例，对每条`CI`进行简单介绍。

### CLA

贡献者许可证协议[Contributor License Agreements](https://cla-assistant.io/PaddlePaddle/Paddle)是指当你要给Paddle贡献代码的时候，需要签署的一个协议。如果不签署那么贡献者发给 Paddle 项目的修改，即`PR`会被 Github 标志为不可被接受，签署了之后，这个`PR`就是可以在 review 之后被接受了。

### Travis-CI

基于pre-commit的代码风格与代码规范检测。

### Linux

#### PR_CI_CPU_Py2

该CI主要的功能是为了检测`develop`分支与当前`PR`分支的增量的API英文文档是否符合规范，以及当变更API或OP需要TPM approval。

CI平均耗时：15min

高峰期可能排队：20min

执行脚本：`paddle/scripts/paddle_build.sh build_and_check`

此CI会经过以下步骤：

> 1. 编译Develop分支
> 2. 生成api_dev.spec(dev分支的API列表)
> 3. 编译当前PR分支
> 4. 验证单测
> 5. 生成api_pr.spec(PR分支的API列表)
> 6. 步骤4和步骤5做增量，做增量API的英文文档检测规范性
> 7. API/OP修改需要TPM approval

#### PR_CI_GPU_Py2_GCC8

该CI主要的功能是为了检测当前PR是否可以成功在GPU上进行编译。

CI平均耗时：35min

高峰期可能排队：5-10min

执行脚本：`paddle/scripts/paddle_build.sh build_only`

此CI会经过以下步骤：

> ​	1. 编译当前PR的GPU版本

#### PR_CI_Py3

该CI主要的功能是为了检测当前PR是否可以通过所有的单测。

CI平均耗时：70min 

高峰期可能排队：4h 

执行脚本：`paddle/scripts/paddle_build.sh cicheck_py35`

此CI会经过以下步骤：

> 1. 编译当前PR的GPU python35版本
> 2. 运行单测：单卡case;2卡case;4/8卡case

#### PR_CI_Inference

该CI主要的功能是为了检测当前PR跑预测库与训练库。

执行脚本：`paddle/scripts/paddle_build.sh test_inference`

此CI会经过以下步骤：

> 1. 编译,生成预测库与训练库
> 2. Testing fluid library for inference
> 3. Testing fluid library for training

#### PR_CI_Coverage

该CI主要的功能是为了收集单测的覆盖率。

CI平均耗时：100min 

高峰期可能排队：4h

执行脚本：`paddle/scripts/paddle_build.sh cicheck_coverage`

此CI会经过以下步骤：

> 1. 第一次对UT进行check approval
> 2. 编译当前PR的GPU版本
> 3. 运行单测:单卡case,2卡case,4/8卡case
> 4. 获取覆盖率：增量/全量
> 5. 生成当前PR的UT列表
> 6. 再次编译develop分支的GPU版本
> 7. 生成dev分支的UT列表
> 8. 步骤5和步骤7做diff，并做第二次的check approval

### MAC

#### MAC_PR_CI

该PR是为了检测当前PR在MAC系统下的编译与单测是否通过。

CI平均耗时：30min 

高峰期可能排队：25-35min

执行脚本：`paddle/scripts/paddle_build.sh maccheck`

此CI会经过以下步骤：

> 1. 编译当前PR的Mac版本
> 2. 根据不同的python版本安装不同的paddle
> 3. 运行单测

#### MAC_PR_CI_python35

该PR是为了检测当前PR在MAC系统下python35版本的编译与单测是否通过，以及做develop与当前PR的单测增量检测，如有不同，提示需要approval。

CI平均耗时：30min 

高峰期可能排队：35min

执行脚本：`paddle/scripts/paddle_build.sh maccheck_py35`

此CI会经过以下步骤：

> 1. 编译当前PR的Mac版本
> 2. 根据不同的python版本安装不同的paddle
> 3. 运行单测
> 4. 生成当前PR的UT列表
> 5. 再次编译develop分支的Mac版本
> 6. 生成dev分支的UT列表
> 7. 步骤4和步骤6做diff，并做第二次的check approval

### Windows

#### PR_Windows_CI

该PR是为了检测当前PR在Windows系统下编译与单测是否通过，以及做develop与当前PR的单测增量检测，如有不同，提示需要approval。

CI平均耗时：35min 

高峰期可能排队：2h

触发条件：`test=develop`

此CI会经过以下步骤：

> 1. 清理环境并配置环境
> 2. 编译当前PR的Windows版本
> 3. whl测试
> 4. 运行单测
> 5. Testing fluid library for inference
> 6. 生成当前PR的UT列表
> 7. 再次编译develop分支
> 8. 生成dev分支的UT列表
> 9. 步骤6和步骤8做diff，并做第二次的check approval
> 10. 再次清理环境



常见[FAQ](https://www.paddlepaddle.org.cn/documentation/docs/zh/advanced_guide/addon_development/contribute_code/faq.html#faq)

若遇到其他问题，请联系 @[lelelelelez](https://github.com/lelelelelez)

