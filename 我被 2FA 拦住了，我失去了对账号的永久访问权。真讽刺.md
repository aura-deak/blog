# 我被 2FA 拦住了，我失去了对账号的永久访问权。真讽刺
> [!NOTE]
> 本仓库的内容于 **2026 年 6 月 19 日** 迁移，因此 Git 提交历史中的时间戳会集中在同一天。
> 如需查看项目真实的开发时间线，请前往 **[alu-deak](https://github.com/alu-deak)** 查阅原始提交记录。

> 2FA 成功拦住了那些根本不存在的攻击者，也拦住了这位真正的主人。

## 起因

故事的起因如我在 GitHub 工单上所说：

> My phone has been factory reset, and my computer's operating system has been reinstalled. This has rendered me unable to use 2FA or authenticate via my devices. To make matters worse, all I have left is my email, password, and an expired personal token.  
> *我的手机格式化了，我的电脑换了系统。这使我无法使用 2FA，也无法通过设备进行认证。更坏的是，我只有电子邮箱、密码和一个过期的个人令牌。*

是的。前一段时间我发现手机有点卡，Debian 的环境变量一团糟（我也不想手动去排错修改）。于是打算来个电子设备大焕新，但是我忽略了很关键的 GitHub：

- 我把手机格式化了（使我失去了 Authenticator）  
- 把 Debian 撇了换 Arch（使得设备认证失效，间接使 SSH 密钥和个人令牌丢失）  
- 我又没有存好 `github_recovery_code.txt`，导致我无法重置 2FA。

![GitHub 回复 - 他们无能为力](https://github.com/user-attachments/assets/085e8f34-d5dc-438d-a867-df6d8a90a01f)  
*GitHub 的回复：大意是他们无能为力。*

---

## 经过

没办法，放弃抵抗，封存账号。

![封存步骤 1](https://github.com/user-attachments/assets/62034e79-bc89-4872-bace-0fd54e09f0a8)  
![封存步骤 2](https://github.com/user-attachments/assets/21af2776-cbdb-46b2-8391-aba5ad52223b)  
![封存步骤 3](https://github.com/user-attachments/assets/21768203-0af6-4d0e-9fc0-8a492449de0a)  
*（我使用 AI 帮助迁移）*

![迁移完成](https://github.com/user-attachments/assets/2013856c-07e1-48f0-905f-8f311a3fdf20)  

项目差不多都回来了。

---

## 教训

- **不要把鸡蛋放在一个篮子里。** 遵循 **3-2-1 备份原则**  
- **重大数据变更前仔细检查**
- **不要，不要再随便格系统了！**
