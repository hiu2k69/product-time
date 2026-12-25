# S & S Task

[English](#english) | [中文](#中文)

## English

A small shared task board for teams. Data is stored in Google Sheets through Google Apps Script.

### Features

- Three columns: To do, In progress, Done
- Create, edit, delete and assign tasks, with priority and due date
- Filter tasks by person
- Comments on any task (the app offers no way to edit or delete them)
- Progress bar, dark mode, and automatic sync about every 8 seconds

### Files

| File | Purpose |
| --- | --- |
| `Index.html` | The web page |
| `Code.gs` | The backend that reads and writes the Google Sheet |

### Setup

1. Create a Google Sheet, then open **Extensions → Apps Script**.
2. Paste `Code.gs` into the script file. Add an HTML file named `Index` and paste in `Index.html`.
3. Run the `setup` function once and grant permission.
4. Choose **Deploy → New deployment → Web app**. Set **Execute as: Me** and **Who has access: Anyone**.
5. Share the link ending in `/exec`.

To use `Index.html` outside Apps Script, put the `/exec` link into `API_URL` in that file.

After changing the code, choose **Deploy → Manage deployments → Edit → New version**.

### Permissions

| Who | Can do |
| --- | --- |
| Task creator | Edit, delete, move, comment |
| Assignee | Move, comment |
| Others | View, comment |

### Security note

There is no password. Anyone with the link can read and add data, and permissions for assignees rely on the name entered. Share the link only with people you trust. Anyone with edit access to the Sheet can change all data, including comments.

## 中文

一个简单的团队任务看板。数据通过 Google Apps Script 保存在 Google 表格中。

### 功能

- 三个栏目：待办（To do）、进行中（In progress）、已完成（Done）
- 创建、编辑、删除和分配任务，可设置优先级和截止日期
- 按成员筛选任务
- 可以评论任何任务（网页上不能编辑或删除评论）
- 进度条、深色模式，约每 8 秒自动同步

### 文件

| 文件 | 用途 |
| --- | --- |
| `Index.html` | 网页界面 |
| `Code.gs` | 读写 Google 表格的后端代码 |

### 安装步骤

1. 新建一个 Google 表格，打开 **扩展程序 → Apps Script**。
2. 把 `Code.gs` 粘贴到脚本文件中。新建一个名为 `Index` 的 HTML 文件，粘贴 `Index.html` 的内容。
3. 运行一次 `setup` 函数并授予权限。
4. 选择 **部署 → 新建部署 → 网页应用**。将 **执行身份** 设为“我”，**谁可以访问** 设为“任何人”。
5. 分享以 `/exec` 结尾的链接。

如果要在 Apps Script 之外使用 `Index.html`，请把 `/exec` 链接填入该文件中的 `API_URL`。

修改代码后，请选择 **部署 → 管理部署 → 编辑 → 新版本**。

### 权限

| 用户 | 可以做什么 |
| --- | --- |
| 任务创建者 | 编辑、删除、移动、评论 |
| 被分配者 | 移动、评论 |
| 其他人 | 查看、评论 |

### 安全提示

本应用没有密码。任何拿到链接的人都能读取和添加数据，被分配者的权限仅根据所填姓名判断。请只把链接分享给信任的人。拥有表格编辑权限的人可以修改所有数据，包括评论。
