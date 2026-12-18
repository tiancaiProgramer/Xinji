<div align="center">
  <img src="assets/icon.svg" width="80" alt="薪迹">
  <h1>薪迹</h1>
  <p>记下每月工资，算清一次换岗能多拿多少钱、要多花多少时间。</p>
  <p><a href="https://github.com/tiancaiProgramer/Xinji/releases/latest/download/Xinji-arm64-v8a.apk"><strong>下载 Android 安装包</strong></a>　·　<a href="https://github.com/tiancaiProgramer/Xinji/releases">版本记录</a>　·　<a href="https://github.com/tiancaiProgramer/Xinji/issues/new/choose">提交反馈</a></p>
</div>

## 开始使用

适用于 Android 7.0 及以上的 ARM64 设备。更新时建议先在「我的 → 导入与导出」导出完整账本，再直接覆盖安装。请保留原应用和本地数据。

1. 在「工资 → 企业档案」添加任职起止月份。仍在职时，结束月份留空。
2. 录入工资单，选择合并到账或独立到账。也可以在「我的 → 导入与导出」下载空白模板，批量导入。
3. 在「测算」选两个岗位，比较月薪、时薪与涨幅。更改通勤、加班和补贴，查看目标时薪对应的税前月薪。

| 页面 | 可以做什么 |
| --- | --- |
| 工资 | 按企业和月份管理五险一金方案，记录年终奖和个税退补，查看月度和年度收入 |
| 测算 | 比较历史岗位与新方案，按不同工时和收入范围计算时薪 |
| 投资 | 记模拟持仓，查看行情和 K 线，设置模拟条件单 |
| 我的 | 导入导出账本，手动同步 WebDAV，配置可选的 AI 服务 |

## 账本与隐私

岗位可以从工资单带入待遇。调整岗位的固定月补贴只影响测算。要修改历史工资，请在只读预览里点「编辑工资单」。从 1.22 起，可在「工资 → ⋯ → 工资修改记录」核对改动。

账本默认保存在本机。导出的完整账本和 WebDAV 远端文件为明文 JSON，请存放在私人目录中。同步前先比较两端，上传或下载会整本替换。使用行情或 AI 功能时会访问对应的外部服务。模拟投资仅用于记录和试算。

## 反馈

[报告问题](https://github.com/tiancaiProgramer/Xinji/issues/new?template=01-bug.yml) · [提出建议](https://github.com/tiancaiProgramer/Xinji/issues/new?template=02-feature.yml) · [查看已有反馈](https://github.com/tiancaiProgramer/Xinji/issues)

**Issues 公开可见。** 请用虚构数字说明计算问题。请勿上传工资单、账本备份、个人信息、服务器地址、密码或密钥。

本仓库用于发布 Android 安装包和收集反馈。
