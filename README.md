# Python 垃圾邮件识别系统

这是一个可直接运行的垃圾邮件识别小项目，使用纯 Python 标准库实现，不依赖第三方机器学习包。

系统特点：

- 支持中文和英文邮件内容识别
- 支持从 CSV 数据训练模型
- 支持命令行输入主题/正文预测
- 支持读取 `.eml` 原始邮件文件预测
- 会输出准确率、精确率、召回率和 F1 分数

## 项目结构

```text
.
├─ data/
│  └─ sample_emails.csv
├─ spam_filter/
│  ├─ __init__.py
│  ├─ analytics.py
│  ├─ auth.py
│  ├─ classifier.py
│  ├─ dataset.py
│  ├─ email_parser.py
│  ├─ features.py
│  └─ training.py
├─ predict.py
├─ requirements.txt
├─ train.py
├─ web_app.py
└─ webui/
   ├─ analytics.html
   ├─ analytics.js
   ├─ app.css
   ├─ app.js
   ├─ index.html
   ├─ login.html
   └─ login.js
```

## 运行环境

- Python 3.7+

## 训练模型

```bash
python train.py --data data/sample_emails.csv --model models/spam_model.json
```

如果你不传参数，默认也会使用示例数据集并输出到 `models/spam_model.json`。

## 预测邮件

### 方式 1：直接输入主题和正文

```bash
python predict.py --model models/spam_model.json --subject "限时领取红包" --body "点击链接立即领取188元新人奖励"
```

### 方式 2：读取 `.eml` 邮件文件

```bash
python predict.py --model models/spam_model.json --eml path/to/mail.eml
```

## 启动前端页面

```bash
python web_app.py
```

启动后在浏览器打开：

```text
http://127.0.0.1:8000
```

页面支持：

- 登录页与本地账号体系
- 直接输入主题和正文识别
- 上传 `.eml` 原始邮件文件识别
- 查看 spam/ham 概率和模型信心
- 管理员一键重训当前模型
- 管理员创建用户、修改角色、重置密码
- 管理员打开可视化分析看板

## 默认登录账号

如果你第一次启动页面版，系统会自动创建一个默认管理员账号：

```text
用户名: admin
密码: admin123
```

登录后建议立即修改或新增你自己的管理员账号。

用户数据会保存在：

```text
data/users.json
```

角色说明：

- `admin`：可以识别邮件、重训模型、管理用户
- `analyst`：可以识别邮件，但不能管理用户或重训模型

## 可视化看板

管理员登录后，在管理端可以看到“打开可视化看板”入口。

看板会展示：

- 垃圾邮件与正常邮件占比
- 垃圾邮件词云与正常邮件词云
- 当前划分策略下的混淆矩阵
- 模型最依赖的高判别关键词

## 自定义数据集格式

训练数据需要是 UTF-8 编码的 CSV，包含以下表头：

```csv
label,subject,body
spam,限时领取红包,点击链接立即领取188元新人奖励
ham,周会时间调整,本周产品周会调整到周三下午三点
```

字段说明：

- `label`：`spam` 或 `ham`
- `subject`：邮件主题
- `body`：邮件正文

## 工作原理

项目使用朴素贝叶斯分类器，对邮件提取以下特征：

- 主题和正文中的中英文词语
- 中文/英文字符片段
- URL、手机号、金额、验证码等模式特征
- 常见促销/钓鱼提示词

训练时会先做一次分层抽样评估，然后再用全部数据重新训练并保存最终模型。

## 生产环境建议

当前示例数据集主要用于演示流程。如果你要用于真实业务，建议：

1. 换成你自己的历史邮件数据
2. 至少准备几千封以上已标注邮件
3. 定期重新训练模型
4. 在接入线上系统前增加人工复核和白名单机制
