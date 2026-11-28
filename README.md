# 景区优惠组合的语义等价优化与验券路由

examples/source.txt 是场地方提交的演练源码。examples/scenario.json 保存合成场景、设备回执及交接记录。引用均指本地虚构地点和对象。

## 资料约定

hold 保留后尚可以改选，redeem 完成后不能再取消为未用。初始资格数取 cases.initial。规则源码最后一行记录作者提出的候选改写。ends 写各端支持的动作，receipts 表示现场实际到达的请求、状态未明或已确认。

## 检查交接

使用 Python 3.11 或更新版本，依赖为标准库。根目录执行 `python3 -m unittest -v` 检查输入及字节指纹。运行 `python3 bundle.py` 查看资料清单和源行数，运行 `python3 bundle.py --source` 查看原文。可以传入同结构的目录。manifest.json 保存源码与场景的字节指纹。
