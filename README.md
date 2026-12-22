# SafeBuild-Bench 施工现场图像理解评测

使用 Qwen3-VL-32B-Instruct 比较原始视觉编码器和十版学生编码器。Large 和 Small 各提供 BF16、INT8、FP8、INT4、NVFP4 五个版本。

## 在内部服务器下载

请使用具有此私有仓库读取权限的 GitHub CLI。若使用细粒度令牌，只给此仓库 Contents 只读权限，通过服务器密钥管理配置临时环境变量 `GH_TOKEN`。不要把凭据写进命令、脚本、日志或 AI 对话。

在新的工作目录中执行以下命令。

```bash
gh release download safebuild-v1 --repo calvin-li-dev/student_weights --pattern 'SafeBuild_Qwen3VL.tar.gz*'
sha256sum -c SafeBuild_Qwen3VL.tar.gz.sha256
tar -xzf SafeBuild_Qwen3VL.tar.gz
cd SafeBuild_Qwen3VL
sha256sum --quiet -c SHA256SUMS
```

两个校验都成功后，请让服务器上的 AI 阅读解压目录内的 `AGENTS.md`，按其中的说明配置环境、获取公开数据、检查视觉编码器并短测。完整权重请使用服务器本地的 Qwen3-VL-32B-Instruct。公开题库和图片由适配器按固定版本下载，选择题可本地计分，描述题的外部评判需要单独授权。

## 文件位置

权重和运行材料在 [Release 附件](https://github.com/calvin-li-dev/student_weights/releases/tag/safebuild-v1) 中。GitHub 自动生成的 Source code 压缩包只包含仓库中的说明文件。

发布包大小为 1,220,714,722 字节，SHA-256 为 `52f71fafa65d62140b63041e2be380ff31f11630852baf6c0e5969d0d577a344`。
