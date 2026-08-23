# happy‑birthday
🎉 NFC硬件 + 生日祝福网页综合项目

## 项目介绍
本项目分为硬件与软件两部分：
1. **硬件部分**：自制PCB，绘制NFC线圈，焊接NFC芯片。
2. **软件部分**：生日祝福静态网页，带有背景音乐；支持生成公网链接，手机触碰NFC芯片自动跳转访问网页。

## 文件说明
- `index.html`：生日祝福网页主入口
- `栀子花开.mp3`：网页背景音乐
- `dx.zip`：PCB(NFC线圈)工程压缩包
- `qw.zip`：网页项目相关资源压缩包

## 预览图片

<img width="1201" height="789" alt="image" src="https://github.com/user-attachments/assets/c0f8351f-72ae-46d6-a30b-35a8ce0aa89e" />
<img width="1230" height="803" alt="image" src="https://github.com/user-attachments/assets/f399507e-595f-4756-a104-b08f9bd348d8" />


## 运行&部署
### 本地打开
直接双击打开 `index.html`，即可本地浏览生日网页。

### 公网访问（生成公网链接）
> 静态网页可以使用 GitHub Pages/Netlify 实现公网访问
1. 仓库 → Settings → Pages
2. Source选择 `Deploy from a branch`，分支选 `main`，文件夹选 `/ (root)`
3. Save保存，等待1‑2分钟，会自动生成 `用户名.github.io/chenjinghappy‑birthday` 公网网址。

### NFC芯片配置
nfc芯片：复旦高频IC卡 CUID 213COB；灯珠用的0805，pcb沉金
将上面生成的公网链接写入NFC芯片；手机贴近自制PCB的NFC线圈，就会自动跳转打开生日网页。
<img width="1280" height="579" alt="25ffaf8fabd4f0e11e80511c1a1c3ecf_720" src="https://github.com/user-attachments/assets/167394ff-ad22-4c6b-9372-9c0004ffaa4b" />

### NFC写入
用NFC writer如出现无法写入要求换芯片的情况，先下载 nfc标签助手 格式化后便可重新写入

