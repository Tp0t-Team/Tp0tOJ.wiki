# Tp0tOJ

Welcome to the Tp0tOJ wiki!

This is a CTF online judge platform developed by Tp0t.

## 开发规范 & 编码规范

### Java部分

参见[文件](https://pan.baidu.com/s/1_3oe7f-CX1LfFJ_vsg1iCQ) - ntvr

### VUE部分

使用prettier规约，由prettierrc文件控制

#### V1.0
待实现：
- 创建题目时题目长度限
- flag格式确定，创建题目不需要输入带flag{}
- 战队成员分数不进行显示，因为分数仅仅作为测试自己题目使用，也不计入1、2、3血
- admin user 返回解题记录只返回correct成功解题的记录 记录包含：提交时间|题目名|是否1、2、3血（对应1、2、3，非1、2、3血为 -）
- 题目增加
- 排行榜刷新按钮
- 已经做完的题前端disable后端验证
- 使用yml部署题目和yml的解析


#### V2.0 预计功能：

- 公告所有页面头显示banner
- 文件上传
- 支持题目用统一格式配置文件创建
- 用户头像功能（个人页面）rank123名、123血
- 个人页面荣誉徽章功能
- 题目动态积分功能
- 分数做成遮罩层显示
- 个人页面做题统计，包括最擅长方向（的分最多的方向）
- admin user页面由前端排序更换为后端排序，由不分页更改为分页
- 多元排序
- 增加一个tools页面，作为网络在线工具归类页面
- 同一个账号只能在一个地方登陆，多个登陆前一个被踢出