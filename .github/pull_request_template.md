## 改动内容

<!-- 简要说明这个 PR 做了什么 -->

## 为什么

<!-- 关联 Issue：Fixes #123 -->

## 验证方式

- [ ] `py -3 -m py_compile main.py gui.py backup_core.py office_handle_scanner.py install_autostart.py selftest.py` 通过
- [ ] `py -3 selftest.py` 输出 `14/14 项通过`
- [ ] 手动验证了受影响的入口（GUI / CLI / 开机自启）

补充说明：

## 截图（界面改动）

<!-- 拖入截图，注意遮挡个人路径 -->

## 检查清单

- [ ] 未引入第三方依赖
- [ ] 未提交 `config.json`、`backup.log` 或备份目录
- [ ] 已更新 `README.md` / `CHANGELOG.md`（如涉及用户可见行为）
- [ ] 代码风格与现有文件保持一致
