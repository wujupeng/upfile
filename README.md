# upfile
本项目是一个基于局域网的轻量级“文件传输助手”。支持电脑、平板和手机多端访问。用户A通过网页上传文件后，文件会直接落盘至 Debian 服务器挂载的 SMB 共享目录（\\192.168.2.3\smb\upfile），用户B可实时查看并下载。

这是一个非常典型的**从零到一、跨越多个技术痛点**的全栈部署项目。从最初的纯前端演示，到攻克 SMB 权限挂载、ESM 模块冲突、进程后台常驻，再到最终解决中文乱码和移动端适配，整个过程极具实战价值。

为你整理一份完整的《局域网文件传输助手 · 项目交付与部署文档》，方便你日后维护或分享给同事。

---

# 📁 局域网文件传输助手 · 项目交付文档

## 一、 项目简介
本项目是一个基于局域网的轻量级“文件传输助手”。支持电脑、平板和手机多端访问。用户A通过网页上传文件后，文件会直接落盘至 Debian 服务器挂载的 SMB 共享目录（`\\192.168.2.3\smb\upfile`），用户B可实时查看并下载。

## 二、 技术架构
*   **前端**：原生 HTML + CSS + JavaScript（单文件，响应式设计，支持拖拽上传、10秒自动轮询）。
*   **后端**：Node.js (v20) + Express + Multer（处理文件上传）。
*   **存储层**：使用系统底层的 `cp` 命令，绕过 CIFS/SMB 挂载点对 Node.js 原生 `writeFile` 的限制；结合 `iconv-lite` 或原生 Buffer 转码解决跨平台中文乱码。
*   **部署环境**：Debian Linux (`/home/debian/upfly`)，Nohup 后台常驻。

---

## 三、 核心代码文件

### 1. 后端服务：`/home/debian/upfly/server.js`
**核心逻辑**：接收文件 -> 临时存本地 -> 转码文件名 -> 系统命令移动至 `/mnt/smb/upfile`。
*(请确保 `package.json` 中包含了 `"type": "module"`)*

```javascript
import express from 'express';
import multer from 'multer';
import path from 'path';
import fs from 'fs';
import { exec } from 'child_process';
import { fileURLToPath } from 'url';

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

const app = express();

// 本地临时存储配置
const tmpDir = path.join(__dirname, 'tmp');
if (!fs.existsSync(tmpDir)) {
    fs.mkdirSync(tmpDir, { recursive: true });
}

const storage = multer.diskStorage({
    destination: function (req, file, cb) {
        cb(null, tmpDir);
    },
    filename: function (req, file, cb) {
        cb(null, file.originalname);
    }
});
const upload = multer({ storage: storage });

// 目标 SMB 挂载目录
const LOCAL_DIR = '/mnt/smb/upfile';

// 使用系统 cp 命令移动文件（绕过 CIFS 限制）
function moveFileToSMB(srcPath, destPath) {
    return new Promise((resolve, reject) => {
        const cmd = `cp -f "${srcPath}" "${destPath}" && rm -f "${srcPath}"`;
        exec(cmd, (error, stdout, stderr) => {
            if (error) {
                console.error(`执行命令失败: ${cmd}`, error);
                return reject(error);
            }
            resolve();
        });
    });
}

// ---------- 上传接口 ----------
app.post('/upload', upload.array('files'), async (req, res) => {
    if (!req.files || req.files.length === 0) {
        return res.status(400).json({ error: '没有收到文件' });
    }

    try {
        const uploadResults = [];
        for (const file of req.files) {
            // 终极中文转码方案：latin1 转 utf8
            const safeName = Buffer.from(file.originalname, 'latin1').toString('utf8');
            const targetPath = path.join(LOCAL_DIR, safeName);
            
            console.log(`📤 正在移动到共享目录: ${targetPath}`);
            await moveFileToSMB(file.path, targetPath);
            console.log(`✅ 移动成功: ${safeName}`);
            
            uploadResults.push(safeName);
        }
        res.json({ success: true, files: uploadResults });
    } catch (err) {
        console.error('❌ 处理失败:', err);
        res.status(500).json({ error: '文件保存到共享目录失败', detail: err.message });
    }
});

// ---------- 文件列表接口 ----------
app.get('/files', async (req, res) => {
    try {
        const entries = await fs.promises.readdir(LOCAL_DIR, { withFileTypes: true });
        const files = [];
        for (const entry of entries) {
            if (entry.isDirectory()) continue;
            const filePath = path.join(LOCAL_DIR, entry.name);
            try {
                const stat = await fs.promises.stat(filePath);
                files.push({ name: entry.name, size: stat.size, mtime: Math.floor(stat.mtimeMs / 1000) });
            } catch (e) {}
        }
        // 按时间倒序
        files.sort((a, b) => b.mtime - a.mtime);
        res.json(files);
    } catch (err) {
        res.status(500).json({ error: '读取文件列表失败' });
    }
});

// ---------- 下载接口 ----------
app.get('/download', async (req, res) => {
    const fileName = req.query.file;
    if (!fileName) return res.status(400).json({ error: '缺少文件名' });

    try {
        const safeName = path.basename(fileName);
        const filePath = path.join(LOCAL_DIR, safeName);
        if (!fs.existsSync(filePath)) return res.status(404).json({ error: '文件不存在' });

        res.setHeader('Content-Disposition', `attachment; filename="${encodeURIComponent(safeName)}"`);
        res.setHeader('Content-Type', 'application/octet-stream');
        fs.createReadStream(filePath).pipe(res);
    } catch (err) {
        res.status(500).json({ error: '下载失败' });
    }
});

// 前端静态文件托管
app.use(express.static(path.join(__dirname, 'public')));

// 启动服务
app.listen(8060, '0.0.0.0', () => {
    console.log('========================================');
    console.log('🚀 文件传输助手运行在 http://0.0.0.0:8060');
    console.log(`📁 挂载目录: ${LOCAL_DIR}`);
    console.log('========================================');
});
```

### 2. 前端页面：`/home/debian/upfly/public/index.html`
*(注：由于前端代码较长，此处省略，使用我们最后确认的包含完美手机端适配 `@media` 和 `#fileInput { display: none; }` 的最终版即可。)*

---

## 四、 日常运维与操作指南

### 1. 启动与重启服务
每次 Debian 服务器重启后，或者你修改了 `server.js` 后，都需要重启服务：

```bash
# 1. 杀掉旧进程（如果提示找不到进程不用管）
pkill -f "node server.js"

# 2. 进入项目目录
cd /home/debian/upfly

# 3. 后台静默启动
nohup node server.js > server.log 2>&1 &
```

### 2. 查看运行状态与日志
*   查看服务是否存活：`jobs` （显示 Running 即正常）或 `pgrep -a node`。
*   实时查看日志（看谁传了文件）：`tail -f /home/debian/upfly/server.log`。
*   清空日志：`rm /home/debian/upfly/server.log` （重启服务后会自动生成新的）。

### 3. 清理项目临时目录
由于采用“本地暂存再移动”的方案，如果遇到网络中断，`tmp` 目录可能会残留死文件。可定期清理：
```bash
rm -rf /home/debian/upfly/tmp/*
```

### 4. 文件删除功能
目前网页未提供删除按钮。如需删除共享文件，请直接在 Windows 端打开 `\\192.168.2.3\smb\upfile` 进行删改，或者在服务器终端操作：
```bash
cd /mnt/smb/upfile
rm 文件名
```

---

## 五、 项目踩坑与核心经验沉淀（心路历程）

1.  **ESM vs CommonJS 兼容性问题**：Node 20 下，引入了 `"type": "module"` 的项目，使用老旧的 CommonJS 库（如 `smb3-client`）会频繁报错。最终放弃依赖第三方 SMB 网络库。
2.  **CIFS/SMB 挂载点的写入限制**：Node.js 的 `fs.writeFile` 或流式写入在向 Linux 的 SMB 挂载点写入时，极易触发 `EACCES` 或 `EINVAL` 错误。**破局点**：用 Node 接收文件落盘到本地，然后通过 `child_process.exec` 调用 Linux 原生的 `cp` 命令将文件移动过去，完美绕开限制。
3.  **跨平台中文乱码**：Windows（GBK）与 Linux（UTF-8）的编码摩擦。通过 `Buffer.from(file.originalname, 'latin1').toString('utf8')` 一行代码，完美解决网页上传中文文件到 SMB 的乱码问题。
4.  **移动端适配**：通过媒体查询 `@media (max-width: 768px)` 将 PC 端的左右 flex 布局改为上下排列，增大触控区域，完美适配手机和平板。

---

🎉 **恭喜你，这套系统现在已经变成了一个极度稳定、高效的局域网办公神器。** 把 `http://192.168.2.3:8060` 发给局域网里的同事，享受极速传文件的快乐吧！

如果你以后换了一台服务器，或者想把这个项目拷给同事，解压并运行的步骤是：

bash
# 1. 解压文件
tar -xzvf upfly-project.tar.gz
cd upfly

# 2. 重新安装依赖（这一步会重新生成 node_modules）
npm install

# 3. 修改前端里的 IP 地址（如果换了服务器IP的话，去 public/index.html 里改掉 192.168.2.3）
# 4. 修改 server.js 里的挂载路径 LOCAL_DIR （如果路径不同的话）
# 5. 启动服务
nohup node server.js > server.log 2>&1 &
你的整个项目至此非常完美地闭环了，打包备份也已完成！
