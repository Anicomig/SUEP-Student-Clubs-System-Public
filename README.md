# SUEP Student Clubs System

> 上海电力大学校园社团管理系统

Android App → HTTP → Spring Boot 2.7.18 (Tomcat 9) → JDBC → MySQL 8.0

---

## 项目结构

```
├── downloads/              可下载的发布物
│   └── SUEP-StudentClubsSystem-v1.0.0-beta.apk
│
├── docs/                   项目详细文档
│   ├── BACKEND.md         后端完整文档 (Spring Boot, 460+ 行)
│   ├── FRONTEND.md        前端完整文档 (Android, 446+ 行)
│   └── 账号总表.md         测试账号 (管理员 → 干事, 60+ 人)
│
└── README.md
```

> 注：源码 (`ClubManagement/` + `CommunityCenter/`) 不在公开仓库中。完整的项目结构与功能模块请见下方文档章节。

---

## 功能模块与进度

### 后端 (Spring Boot)

| 模块 | 端点 | 说明 |
|------|:---:|------|
| 认证系统 | 2 | UUID Token, 7d 过期, Interceptor 拦截 + ThreadLocal |
| 权限系统 | — | 55-bit RBAC, GLOBAL/CLUB/DEPT 三级 scope, PermissionUtil 判权 |
| 社团管理 | 15 | 创建/加入/退出/转让/解散/状态管理/成员管理/成员列表/花名册 |
| 部门管理 | 8 | 级联纳新申请(1主+多备)/成员管理/角色分配/退部 |
| 活动系统 | 20 | 申请→审核→创建→详情→报名→签到→报告, DAILY 直接创建, 补交审核 |
| 签到系统 | 8 | QR码+手势签到, HMAC签名, 签到窗口管理, 记录查询 |
| 动态系统 | 8 | 发布(POST)/列表(GET)/搜索/点赞/收藏/评论/社团时间线 |
| 审核系统 | 8 | 5 类型: 入社/建社/活动/经费/负责人变更, 级联审核 |
| 通知系统 | 4 | 审核结果自动推送, 已读/未读, 列表查询 |
| 管理后台 | 10 | 用户管理/社团管理/活动报告汇总/审计日志 |

### 前端 Android

| 模块 | 页面数 | 说明 |
|------|:---:|------|
| 认证 | 2 | LoginActivity(启动屏+SplashScreen) + ForgotPasswordActivity |
| 首页(动态) | 3 | DynamicFragment(轮播+列表+FAB), FeedSearchActivity, FeedDetailActivity |
| 服务 | 3 | ServiceFragment(个人/社团/管理 三类服务), OrgBottomSheet(发布选择器) |
| 我的 | 4 | MyFragment(快捷操作), ViewMyCalendarActivity, ViewMyApplicationsActivity, CheckInSelectActivity |
| 设置 | 4 | SettingsFragment, ProfileActivity, BookmarkListActivity, IdentityAuthActivity |
| 社团详情 | 4 | ClubDetailActivity(3Tab), ClubFeedActivity, PublishFeedActivity, ClubListActivity |
| 活动系统 | 6 | ActivityDetailActivity, ActivityApplyActivity, ActivityCenterActivity, ActivityReportSubmitActivity, ActivityReportActivity, OpenCheckInSessionActivity |
| 签到系统 | 5 | CheckInActivity, CheckInSelectActivity, CheckInManageActivity, CheckInSessionQrActivity, CheckInSessionRecordsActivity |
| 成员管理 | 4 | MemberManageActivity(社+部), MemberDetailActivity, DeptMemberDetailActivity |
| 审核系统 | 4 | AuditListActivity, AuditDetailActivity, RecruitReviewActivity, DeptAuditDetailActivity |
| 社团管理 | 6 | CreateClubActivity, ApplyLeaderActivity, LeaderChangeActivity, ClubDismissActivity, ClubManageActivity, QuitClubActivity |
| 部门系统 | 3 | DeptListActivity, DeptApplyDialog, QuitDeptActivity |
| 通用组件 | 6 | ConfirmDialogHelper, ErrorHandler, DisplayTranslator, PatternLockView, QRCodeUtil, QrPayloadUtil |

---

## 快速开始

### 下载与安装

1. 从 [Releases](../../releases) 下载最新 APK
2. 在 Android 设备上启用「未知来源安装」
3. 安装 APK

> APK 最低支持 Android 10 (API 29)，建议 Android 12 及以上。

### 连接到后端服务

APK 中默认硬编码了后端服务器地址。如需修改，请参考 [FRONTEND.md](docs/FRONTEND.md) 中 `HttpUtil.BASE_URL` 的说明并重新构建。

---

## 技术栈

| 层 | 技术 | 版本 |
|----|------|------|
| 后端框架 | Spring Boot | 2.7.18 |
| 数据库 | MySQL | 8.0 |
| 连接池 | HikariCP | (Spring Boot 默认) |
| JSON 序列化 | Jackson + Gson | 2.13 / 2.11 |
| 前端 SDK | Android | minSdk 29, targetSdk 36 |
| 网络 | OkHttp 4 | 4.12.0 |
| 二维码 | ZXing | 3.5.4 |
| 手势锁 | PatternLockView | 自定义 |
| UI | Material Design 3 | 1.12.0 |
| Server | Apache Tomcat | 9.0 |

---

## 测试账号

详见 [账号总表.md](docs/账号总表.md)

| 角色 | 人数 | 典型用户 |
|------|:---:|---------|
| 管理员 TEACHER | 1 | 11110001 |
| 主任 DIRECTOR | 1 | 20230001 (张三) |
| 社长 PRESIDENT | 11 | 20230002~20230007 |
| 干事 OFFICER | 24 | 每社团 2 人 |
| 部门成员 | 20 | 5 部门各 4 人 |

> 所有测试账号统一密码: `Abc-123456`

---

## 详细文档

| 文档 | 内容 | 链接 |
|------|------|------|
| 后端文档 | Spring Boot 架构、Repository/Service/Controller 详细说明、55 权限位、变更历史 | [BACKEND.md](docs/BACKEND.md) |
| 前端文档 | Android 4 Tab 架构、50+ Activity、12 适配器、110 布局、关键业务规则 | [FRONTEND.md](docs/FRONTEND.md) |
| 账号总表 | 66 个测试账号: 管理员/主任/社长/副社长/干事/部门成员 | [账号总表.md](docs/账号总表.md) |

---

## 许可证

MIT License
