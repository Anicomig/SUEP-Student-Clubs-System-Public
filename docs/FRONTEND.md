# 前端文档 (Frontend Documentation)

> **项目**: 上海电力大学校园社团管理系统
> **模块**: `CommunityCenter/`
> **技术栈**: Android (Java 11) + Gradle Kotlin DSL + minSdk 29 / targetSdk 36
> **依赖**: OkHttp 4.12 + Gson 2.11 + Material 1.12 + ZXing 3.5.4
> **输出**: `app/build/outputs/apk/debug/app-debug.apk`

---

## 一、项目结构概览

```
CommunityCenter/
├── build.gradle.kts              # 根构建配置 (4 行)
├── settings.gradle.kts           # 项目名 + include(":app")
├── gradle/                       # Gradle Wrapper
│   └── libs.versions.toml        # 所有依赖版本
├── gradlew / gradlew.bat         # Gradle 命令
│
└── app/
    ├── build.gradle.kts          # 应用模块构建配置
    ├── proguard-rules.pro
    │
    └── src/main/
        ├── AndroidManifest.xml   # 50+ Activity 注册
        │
        ├── java/com/example/communitycenter/
        │   ├── MainActivity.java              # 应用主入口 (4 Tab)
        │   ├── LoginActivity.java             # 登录 + 启动屏
        │   ├── ProfileActivity.java            # 个人资料编辑
        │   ├── ForgotPasswordActivity.java    # 忘记密码
        │   │
        │   ├── bean/                          # 27 个数据模型
        │   ├── util/                          # 6 个工具类
        │   └── ui/                            # 全部 UI 组件
        │       ├── (顶层 Fragment)             # 4 个
        │       ├── adapter/                    # 12 个 RecyclerView 适配器
        │       ├── club/                       # 15 个社团 Activity
        │       ├── club/activity/              # 6 个活动生命周期 Activity
        │       ├── dept/                       # 11 个部门 Activity
        │       ├── dynamic/                    # 3 个动态子页
        │       ├── my/                         # 3 个我的子页
        │       ├── personal/                   # 3 个个人服务
        │       ├── settings/                   # 4 个设置子页
        │       ├── util/                       # 1 个 UI 工具
        │       └── view/                       # 1 个自定义视图
        │
        └── res/
            ├── layout/                         # ~110 个 XML 布局
            ├── drawable/                       # 矢量图标 + 形状
            ├── values/                         # strings/colors/themes
            ├── menu/                          # 底部导航
            ├── mipmap-*/                       # 图标
            ├── xml/                            # backup_rules/data_extraction_rules/file_paths
            └── color/                          # 颜色选择器
```

---

## 二、构建与配置

### 2.1 `build.gradle.kts` (根)
4 行配置。`alias(libs.plugins.android.application) apply false`

### 2.2 `settings.gradle.kts`
- 项目名: "Community Center"
- `include(":app")`

### 2.3 `gradle/libs.versions.toml`
| 库 | 版本 |
|----|------|
| agp | 9.1.1 |
| material | 1.12.0 |
| appcompat | 1.7.0 |
| fragment | 1.8.6 |
| viewpager2 | 1.1.0 |
| okhttp | 4.12.0 |
| gson | 2.11.0 |
| swiperefreshlayout | 1.1.0 |
| zxing-core | 3.5.4 |
| zxing-embedded | 4.3.0 |
| flexbox | 3.0.0 |
| splashscreen | 1.0.1 |
| junit / espresso | 4.13.2 / 3.7.0 |

### 2.4 `app/build.gradle.kts`
- **namespace**: `com.example.communitycenter`
- **compileSdk**: release 36 (minorApiLevel 1)
- **minSdk**: 29 / **targetSdk**: 36
- **versionCode**: 1 / **versionName**: "1.0.0"
- **Java 11**

### 2.5 `AndroidManifest.xml`
- **权限**: `INTERNET`, `CAMERA`
- **应用主题**: `Theme.CommunityCenter`
- **cleartext traffic**: true (允许 HTTP)
- **注册的 Activity**: 50+ 个（详见各功能块）
- **FileProvider**: `${applicationId}.fileprovider`

---

## 三、顶层文件

| 文件 | 用途 | 关键点 |
|------|------|--------|
| `MainActivity.java` | 应用主入口 | 4 Tab Fragment + BottomNavigationView; ViewPager2 禁用滑动; `init()` HttpUtil 单例; `loadDisplayCaches()` 缓存 clubs/depts |
| `LoginActivity.java` | 登录页 | `SplashScreen.installSplashScreen()`; 验证码生成（位图）; `POST /api/auth/login`; 成功跳 MainActivity |
| `ProfileActivity.java` | 个人资料编辑 | `activity_profile` 布局; `GET/PUT /api/user/info`; 字段: nickname, phone, email, password |
| `ForgotPasswordActivity.java` | 忘记密码 | `activity_forgot_password` 布局; `POST /api/auth/reset-password` |

---

## 四、`bean/` — 数据模型 (27 个文件)

| Bean | 用途 | 关键字段 |
|------|------|----------|
| `ActivityDetail.java` | 活动详情 | activityId, clubId, activityName, type, scope, maxParticipants, status, registeredCount, reportUrl, summary + nested `CurrentUserStatus` (isMember, isRegistered, isCheckedIn, canCheckIn, **userClubRole**) |
| `ActivityReport.java` | 活动报告 | totalCount, totalParticipants, totalBudget, clubCount, List<ClubActivities> clubs |
| `ActivitySummary.java` | 活动摘要 | activityId, name, startTime, participants, budget, reportStatus, clubName |
| `AdminDashboard.java` | 管理员仪表盘 | 用户/社团/活动统计 |
| `Application.java` | 申请 DTO | applyId, type (12 种), status, title, target, time |
| `AuditItem.java` | 审计项 | type, status, title, applicantName, clubName, startTime, endTime, budget |
| `AuditRecord.java` | 审计记录 | logId, userId, action, targetType, targetId, detail, createTime |
| `Banner.java` | 轮播图 | id, title, color, publisherName, feedId |
| `BookmarkedFeed.java` | 收藏的动态 | feedId, title, content, publishTime, scopeName |
| `CalendarDay.java` | 日历日 | date, dayOfMonth, List<CalendarActivity> activities; nested `CalendarActivity` (id, name, club, time, location, isCheckedIn) |
| `CheckInSession.java` | 签到窗口 | sessionId, activityId, mode (QR/GESTURE), gesture, qrContent, status, deadlineMinutes, recordCount |
| `Club.java` | 社团 | clubId, clubName, clubType, memberCount, leaderId, **roleName** (用户在该社团的角色) |
| `ClubActivities.java` | 社团活动列表 | clubId, clubName, List<ActivitySummary> |
| `ClubActivity.java` | 活动条目 | **P0-4 修复**: 全部 `@SerializedName("snake_case")` 映射 (activity_id, activity_name, start_time 等) |
| `Comment.java` | 评论 | commentId, feedId, userId, userName, content, createTime |
| `Department.java` | 部门 | deptId, deptName, roleName (用户在该部门的角色) |
| `DeptMember.java` | 部门成员 | userId, userName, **roleName** (DIRECTOR/HEAD/VICE_HEAD/MEMBER), phone, email, joinTime |
| `FeedDetail.java` | 动态详情 | + List<Comment> comments, isLiked, isBookmarked |
| `FeedItem.java` | 动态条目 | id, content, likeCount, commentCount, isLiked, isBookmarked, type, scopeName, imageUrls |
| `Member.java` | 成员 | userId, userName, roleName (PRESIDENT/VP/OFFICER/MEMBER), joinTime, phone, email |
| `NotificationItem.java` | 通知项 | id, type, title, description, isRead, refType, refId, createTime |
| `Registration.java` | 报名 | registrationId, userId, userName, status, remark |
| `Result.java` | 统一响应 | code, message, data (与后端 `Result` 对应) |
| `UserClub.java` | 用户社团 | clubId, clubName, roleName, joinTime, memberCount |
| `UserDept.java` | 用户部门 | deptId, deptName, roleName, joinTime |
| `UserIdentity.java` | 用户身份 | global (GlobalIdentity), clubs (List<ClubIdentity>), depts (List<DeptIdentity>) — **含 roleName 字段** |
| `UserManagedClub.java` | 用户管理的社团 | clubId, clubName, clubType, **roleName**, memberCount (ServiceFragment 用) |

---

## 五、`util/` — 工具类 (6 个)

| 文件 | 用途 | 关键方法/字段 |
|------|------|----------------|
| `HttpUtil.java` | OkHttp 单例 HTTP 客户端 | `BASE_URL = http://YOUR_SERVER_IP:8080/ClubManagement`; `getInstance()` / `init(Context)`; `get/post/put/getWithAuth/postWithAuth/putWithAuth/deleteWithAuth`; 401 处理 → 跳 LoginActivity; `parseResult<T>(json, type)` Gson 解析 |
| `AuthManager.java` | 登录状态管理 | SharedPreferences `login_prefs`; `getToken/getUserId/getUserName/isLoggedIn/saveLogin`; `isTokenExpired()` 7天 TTL; `clearLogin()` 登出 |
| `DisplayTranslator.java` | 英文→中文翻译 + 动态缓存 | **静态映射**: ROLE (STUDENT/PRESIDENT/...), SCOPE, DEPT, CLUB_TYPE, USER_TYPE, FEED_TYPE, FEED_TYPE_COLOR, STATUS; **2D 数组**: `ACTIVITY_STATUS = {{"UPCOMING","待开始"},...}` 等; **动态缓存**: `cacheClubs(Map)/cacheDeptNames(Map)/cacheColleges(Map)/cacheMajors(Map)`; 方法: `translateActivityStatus/type/scope/scopeWithCount`, `translateRole/Scope/ClubType/UserType/FeedType/Status/Dept`, `getFeedTypeColor(type)`, `translate(token)` 统一入口 |
| `ErrorHandler.java` | 统一错误处理 + 自定义 Toast | `handleNetworkError/handleBusinessError/handleResult/showToast`; 使用 `toast_custom.xml` 自定义布局 |
| `HmacUtil.java` | HMAC-SHA256 工具 | `hmacSha256(data, key) → Base64`; `parseField(payload, key)` pipe-delimited 提取 |
| `QrPayloadUtil.java` | 解析后端 QR 内容 | 内部类 `Payload` (school, type, name, id, expiresAt, signature); `parse(content) → Payload?`; `extractActivityId(content)` |
| `QRCodeUtil.java` | ZXing 二维码生成 | `generate(content, size) → Bitmap` (UTF-8, 错误纠正 M) |

---

## 六、`ui/` — 顶层 Fragment (4 个)

| Fragment | 布局 | API | 关键方法 |
|----------|------|-----|----------|
| `MyFragment.java` | `fragment_my` | `GET /api/user/clubs`, `GET /api/notifications` | QuickActions GridView (4列); 通知横列表; 我的社团列表; QR 扫描结果处理 |
| `DynamicFragment.java` | `fragment_dynamic` | `GET /api/feeds`, `GET /api/feeds/filters` | Banner ViewPager2 (3秒轮转); 横向 Filter Tab; Feed RecyclerView; SwipeRefreshLayout; 搜索跳转; FAB 发布; `loadBanners/Feeds/Filters/applyFilter/formatRelativeTime` |
| `ServiceFragment.java` | `fragment_service` | `GET /api/user/clubs`, `GET /api/user/depts`, `GET /api/user/roles` | 三段式服务网格; 角色过滤 `getServicesForRole(roleName)`; 部门选择器; 社团选择器 (PopupWindow); **活动报告按钮仅 TEACHER/DIRECTOR 可用** |
| `SettingsFragment.java` | `fragment_settings` | `GET /api/user/info`, `GET /api/user/roles` | 个人资料头; 主题切换 (Material 芯片); 版本号15次点击进入开发模式; 头像/背景图选择; 缓存 (`settings_profile_cache`) |

| 其他顶层 | 用途 |
|----------|------|
| `QRScannerActivity.java` | 全屏 QR 扫描 (ZXing `ScanContract`); 回调 `setResult(EXTRA_RESULT)` |
| `FilterReorderDialog.java` | 动态 Tab 拖拽重排弹窗; `ItemTouchHelper` + `startDrag` |
| `ProfileDetailDialog.java` | 个人资料详情弹窗 |
| `util/ConfirmDialogHelper.java` | 通用确认对话框 (DialogFragment); 样式: MINIMAL / WARNING |

---

## 七、`ui/adapter/` — RecyclerView 适配器 (12 个)

| 适配器 | 用途 | 关联布局 |
|--------|------|----------|
| `ApplicationAdapter.java` | 申请卡片列表 | `item_application_card.xml` |
| `BannerAdapter.java` | 轮播图 ViewPager2 | `item_banner.xml` |
| `CalendarAdapter.java` | 日历网格 | `item_calendar_day.xml` |
| `ClubAdapter.java` | 社团卡片 | `item_club_card.xml` |
| `ClubSelectorAdapter.java` | 社团选择弹窗 | `item_club_selector.xml` |
| `CommentAdapter.java` | 评论列表 | `item_comment.xml` |
| `FeedAdapter.java` | 动态流卡片（含点赞/评论/收藏） | `item_feed_card.xml` |
| `NotificationAdapter.java` | 通知横列表 | `item_notification_card.xml` |
| `QuickActionAdapter.java` | "我的" 快捷操作 (4 默认 + 21 可选) | `item_quick_action.xml` |
| `QuickActionSelectAdapter.java` | 快捷操作选择弹窗 | `item_quick_action_selectable.xml` |
| `RecommendAdapter.java` | 推荐列表 | `item_recommend_icon.xml` |
| `ServiceGridAdapter.java` | 服务网格（**带 enabled 灰显机制**） | `item_service_icon.xml` |

---

## 八、`ui/club/` — 社团相关 Activity (15 个)

| Activity | 用途 | 布局 | 关键 API/行为 |
|----------|------|------|---------------|
| `ActivityApplyActivity.java` | 活动申请 (NORMAL 走审核) | `activity_activity_apply` | 3步表单向导; scope RadioGroup; maxParticipants; DAILY 直接创建 |
| `ActivityCenterActivity.java` | 活动中心 (DAILY/NORMAL 列表) | `activity_activity_center` | Chip 状态筛选; 社长管理 |
| `ApplyLeaderActivity.java` | 申请负责人 | `activity_apply_leader` | 现任社长确认; 申请理由 |
| `AuditDetailActivity.java` | 申请详情/审核 | `activity_audit_detail` | 时间段显示; 通过/驳回按钮 |
| `ClubDetailActivity.java` | 社团详情 (3 Tab) | `activity_club_detail` | 花名册+动态+活动; QR 弹窗; 管理模式 (暂停/恢复/解散) |
| `ClubDismissActivity.java` | 社团解散申请 | `activity_club_dismiss` | 二次确认 |
| `ClubFeedActivity.java` | 社团动态列表 | `activity_club_feed` | FAB 发布 |
| `ClubListActivity.java` | 社团列表 | `activity_club_list` | 搜索 + 类型过滤; QR 扫码 |
| `CreateClubActivity.java` | 创建社团申请 | `activity_create_club` | 名称验证 |
| `LeaderChangeActivity.java` | 负责人变更 | `activity_leader_change` | 选择新候选人 |
| `MemberDetailActivity.java` | 成员详情 | `activity_member_detail` | 显示昵称/姓名/学号/身份/手机/邮箱/加入时间; **长按复制**; 辞退按钮 |
| `MemberManageActivity.java` | 社员管理 | `activity_member_manage` | 搜索+按角色过滤; 跳转 MemberDetailActivity |
| `PublishFeedActivity.java` | 发布动态 | `activity_publish_feed` | OrgBottomSheet 选择 Club/Dept |
| `QuitClubActivity.java` | 退社 | `activity_quit_club` | 退社原因 |
| `RecruitReviewActivity.java` | 纳新审核 | `activity_recruit_review` | 待审核/已完成 Tab |

---

## 九、`ui/club/activity/` — 活动生命周期 (v1.0 2026-06-13 重构, 6 个)

| Activity | 用途 | 布局 | 关键 API/行为 |
|----------|------|------|---------------|
| `ActivityDetailActivity.java` | 活动详情 (新) | `activity_activity_detail` | 封面/标题/时间/地点/范围/预算; 5个条件按钮; **底部 3 按钮加 isManagerOrAbove() 权限检查** |
| `CheckInManageActivity.java` | 签到管理 | `activity_check_in_manage` | 列表+开启签到; QR 显示; 签到名单; 关闭窗口 |
| `OpenCheckInSessionActivity.java` | 开启签到窗口 | `activity_open_check_in_session` | QR/GESTURE 模式; 5种时长 (3/5/10/15/30 分钟); 300×300 PatternLockView |
| `CheckInSessionQrActivity.java` | 签到窗口 QR 显示 | `activity_check_in_session_qr` | 280×280 QR; CountDownTimer; <30秒变红 |
| `CheckInSessionRecordsActivity.java` | 签到记录 | `activity_check_in_session_records` | 签到人员列表 |
| `ActivityReportSubmitActivity.java` | 提交活动报告 | `activity_report_submit` | 总结 + 附件 URL; "Submit Report" → "提交报告" |

---

## 十、`ui/dept/` — 部门相关 Activity (11 个)

| Activity | 用途 | 布局 | 关键 API/行为 |
|----------|------|------|---------------|
| `ActivityReportActivity.java` | 活动报告汇总 (主任/教师) | `activity_report` | 4统计卡片; 按社团分组; 时间筛选 (1/3/6月/自定义); 状态圆角 chip |
| `AuditListActivity.java` | 审核列表 (按 type 过滤) | `activity_audit_list` | 5类型 Tab; 状态过滤 |
| `ClubManageActivity.java` | 社团管理 (社管) | `activity_club_manage` | 暂停/恢复/解散 |
| `DeptApplyDialog.java` | 部门申请弹窗 | `dialog_dept_apply` | 级联多选 (1主+多备) |
| `DeptAuditDetailActivity.java` | 部门审核详情 | `activity_dept_audit_detail` | 多部门审批; 自动级联 |
| `DeptInfo.java` | 部门信息 bean | — | (数据模型) |
| `DeptListActivity.java` | 部门列表 | `activity_dept_list` | 5部门卡片 |
| `DeptMemberDetailActivity.java` | 部门成员详情 | `activity_dept_member_detail` | 显示部门信息; 辞退部员按钮 |
| `DeptRecruitReviewActivity.java` | 部门纳新审核 | `activity_dept_recruit_review` | 待审/已审 Tab; PendingFragment/ReviewedFragment |
| `MemberManageActivity.java` | 部员管理 | `activity_member_manage_dept` | 部门成员列表; 跳转 DeptMemberDetailActivity |
| `QuitDeptActivity.java` | 退部 | `activity_quit_dept` | 退部申请 |

---

## 十一、`ui/dynamic/` — 动态子页 (3 个)

| Activity | 用途 | 布局 | 关键 API/行为 |
|----------|------|------|---------------|
| `FeedDetailActivity.java` | 动态详情 | `activity_feed_detail` | 评论列表; 评论输入框自动聚焦 |
| `FeedSearchActivity.java` | 动态搜索 | `activity_feed_search` | 关键词搜索 |
| `OrgBottomSheet.java` | 发布组织选择 (BottomSheet) | `bottom_sheet_org_selector` | 选择 Club/Dept 范围 |

---

## 十二、`ui/my/` — 我的子页 (3 个)

| Activity | 用途 | 布局 | 关键 API/行为 |
|----------|------|------|---------------|
| `QuickActionPickerActivity.java` | 快捷操作选择 | `activity_quick_action_picker` | 4 默认 + 21 可选; **保存仅写 addedIds** (默认始终显示) |
| `ViewMyApplicationsActivity.java` | 我的申请记录 | `activity_view_my_applications` | 6 Tab (全部/入社/晋升/创建/退社/活动) |
| `ViewMyCalendarActivity.java` | 活动日历 | `activity_view_my_calendar` | 月历视图; 7列 GridLayoutManager; 当日选中 |

---

## 十三、`ui/personal/` — 个人服务 (3 个)

| Activity | 用途 | 布局 | 关键 API/行为 |
|----------|------|------|---------------|
| `CheckInActivity.java` | 活动签到 (扫码 + 手势) | `activity_check_in` | Mode 切换; 320×320 PatternLockView; 签到历史 |
| `CheckInSelectActivity.java` | 选择可签到活动 | `activity_check_in_select` | 列表 (含 scope/max_participants/expires_at 倒计时); **倒计时 mm:ss 圆角 chip** |
| `PromotionApplyActivity.java` | 晋升申请 | `activity_promotion_apply` | 干事→副社长 |

---

## 十四、`ui/settings/` — 设置子页 (4 个)

| Activity/类 | 用途 | 布局 | 关键行为 |
|----------|------|------|----------|
| `BookmarkListActivity.java` | 收藏列表 | `activity_bookmark_list` | 网格布局; 批量管理 |
| `EditFieldDialog.java` | 编辑字段对话框 | `dialog_edit_field` | 单字段编辑 (nickname/phone/email/password) |
| `IdentityAuthActivity.java` | 身份认证 (开发模式) | `activity_identity_auth` | 15次点击进入; 显示 GLOBAL+CLUB+DEPT 身份 |
| `SystemAdminActivity.java` | 系统管理 (开发模式) | `activity_system_admin` | 用户管理 (仅管理员) |

---

## 十五、`ui/view/` — 自定义视图 (1 个)

| 视图 | 用途 | 关键方法 |
|------|------|----------|
| `PatternLockView.java` | 3×3 手势锁 | onDraw 绘制网格; onTouchEvent 捕获手势; `getPattern()` 返回 "1-3-5" 格式 |

---

## 十六、资源文件 (`res/`)

### 16.1 布局 (`res/layout/` — ~110 文件)

**顶层 Activity 布局 (~55 个)**
| 文件 | 关联 Activity |
|------|---------------|
| `activity_activity_apply.xml` | ActivityApplyActivity |
| `activity_activity_center.xml` | ActivityCenterActivity |
| `activity_activity_detail.xml` | ActivityDetailActivity (新) |
| `activity_apply_leader.xml` | ApplyLeaderActivity |
| `activity_audit_detail.xml` | AuditDetailActivity |
| `activity_audit_list.xml` | AuditListActivity |
| `activity_bookmark_list.xml` | BookmarkListActivity |
| `activity_check_in.xml` | CheckInActivity |
| `activity_check_in_manage.xml` | CheckInManageActivity |
| `activity_check_in_select.xml` | CheckInSelectActivity |
| `activity_check_in_session_qr.xml` | CheckInSessionQrActivity |
| `activity_check_in_session_records.xml` | CheckInSessionRecordsActivity |
| `activity_club_detail.xml` | ClubDetailActivity |
| `activity_club_dismiss.xml` | ClubDismissActivity |
| `activity_club_feed.xml` | ClubFeedActivity |
| `activity_club_list.xml` | ClubListActivity |
| `activity_club_manage.xml` | ClubManageActivity |
| `activity_create_club.xml` | CreateClubActivity |
| `activity_dept_audit_detail.xml` | DeptAuditDetailActivity |
| `activity_dept_list.xml` | DeptListActivity |
| `activity_dept_member_detail.xml` | DeptMemberDetailActivity |
| `activity_dept_recruit_review.xml` | DeptRecruitReviewActivity |
| `activity_feed_detail.xml` | FeedDetailActivity |
| `activity_feed_search.xml` | FeedSearchActivity |
| `activity_forgot_password.xml` | ForgotPasswordActivity |
| `activity_identity_auth.xml` | IdentityAuthActivity |
| `activity_leader_change.xml` | LeaderChangeActivity |
| `activity_login.xml` | LoginActivity |
| `activity_main.xml` | MainActivity (4 Tab) |
| `activity_member_detail.xml` | MemberDetailActivity |
| `activity_member_manage.xml` | MemberManageActivity (社) |
| `activity_member_manage_dept.xml` | MemberManageActivity (部) |
| `activity_open_check_in_session.xml` | OpenCheckInSessionActivity |
| `activity_profile.xml` | ProfileActivity |
| `activity_promotion_apply.xml` | PromotionApplyActivity |
| `activity_publish_feed.xml` | PublishFeedActivity |
| `activity_quick_action_picker.xml` | QuickActionPickerActivity |
| `activity_quit_club.xml` | QuitClubActivity |
| `activity_quit_dept.xml` | QuitDeptActivity |
| `activity_recruit_review.xml` | RecruitReviewActivity |
| `activity_report.xml` | ActivityReportActivity |
| `activity_report_submit.xml` | ActivityReportSubmitActivity |
| `activity_system_admin.xml` | SystemAdminActivity |
| `activity_view_my_applications.xml` | ViewMyApplicationsActivity |
| `activity_view_my_calendar.xml` | ViewMyCalendarActivity |

**Fragment 布局 (8 个)**
| 文件 | 关联 Fragment |
|------|---------------|
| `fragment_club_activities.xml` | ClubDetailActivity (Tab) |
| `fragment_club_roster.xml` | ClubDetailActivity (Tab) |
| `fragment_club_timeline.xml` | ClubDetailActivity (Tab) |
| `fragment_dynamic.xml` | DynamicFragment |
| `fragment_list_tab.xml` | ViewMyApplicationsActivity (Tab) |
| `fragment_my.xml` | MyFragment |
| `fragment_service.xml` | ServiceFragment |
| `fragment_settings.xml` | SettingsFragment |

**对话框布局 (21 个)**
- `dialog_activity_detail.xml` - 活动详情弹窗
- `dialog_add_quick_action.xml` - 添加快捷操作
- `dialog_application_detail.xml` - 申请详情
- `dialog_audit_detail.xml` - 审核详情
- `dialog_check_in_confirm.xml` - 签到确认
- `dialog_club_detail_admin.xml` - 社团管理详情
- `dialog_confirm_base.xml` - 确认弹窗基础
- `dialog_dept_apply.xml` - 部门申请
- `dialog_edit_field.xml` - 编辑字段
- `dialog_edit_password.xml` - 修改密码
- `dialog_feed_detail.xml` - 动态详情
- `dialog_filter_reorder.xml` - 筛选重排
- `dialog_join_apply.xml` - 入社申请
- `dialog_notification_detail.xml` - 通知详情
- `dialog_profile_detail.xml` - 个人资料详情
- `dialog_qr_display.xml` - QR 显示
- `dialog_qr_save.xml` - QR 保存
- `dialog_quit_reason.xml` - 退社原因
- `dialog_role_change.xml` - 角色变更
- `dialog_role_change_dept.xml` - 部门角色变更
- `dialog_time_picker.xml` - 时间选择

**列表项布局 (36 个)**
- `item_admin_card.xml` - 管理员卡片
- `item_application_card.xml` - 申请卡片
- `item_banner.xml` - 轮播图
- `item_bookmark_card.xml` - 收藏卡片
- `item_bookmark_filter_tab.xml` - 收藏筛选 Tab
- `item_calendar_activity.xml` - 日历活动
- `item_calendar_day.xml` - 日历日
- `item_check_in_card.xml` - 签到卡片 (重设计: 名称/社团/时间/范围/状态)
- `item_check_in_history.xml` - 签到历史
- `item_club_admin_card.xml` - 社团管理卡片
- `item_club_card.xml` - 社团卡片
- `item_club_member.xml` - 社团成员
- `item_club_selector.xml` - 社团选择
- `item_comment.xml` - 评论
- `item_dept_card.xml` - 部门卡片
- `item_dept_member_card.xml` - 部门成员卡片
- `item_dept_recruit_card.xml` - 部门纳新
- `item_feed_card.xml` - 动态卡片
- `item_filter_chip.xml` - 筛选芯片
- `item_filter_reorder.xml` - 筛选重排
- `item_identity_club_card.xml` - 身份社团卡
- `item_identity_dept_card.xml` - 身份部门卡
- `item_member_card.xml` - 成员卡片
- `item_notification_card.xml` - 通知卡片
- `item_org_option.xml` - 组织选项
- `item_permission_row.xml` - 权限行
- `item_profile_field.xml` - 个人资料字段
- `item_promotion_club_card.xml` - 晋升社团卡
- `item_quick_action.xml` - 快捷操作
- `item_quick_action_selectable.xml` - 快捷操作可选
- `item_quit_club_card.xml` - 退社卡
- `item_recommend_icon.xml` - 推荐图标
- `item_recruit_card.xml` - 纳新卡
- `item_service_icon.xml` - 服务图标 (**带 enabled 灰显**)
- `item_session_record.xml` - 签到记录
- `item_timeline_entry.xml` - 时间线条目
- `item_transfer_member.xml` - 转让成员

**包含布局 (2 个)**
- `include_leader_transfer.xml` - 负责人转让可复用块
- `include_search_bar.xml` - 搜索栏可复用块

**弹窗 (1 个)**
- `popup_club_selector.xml` - 社团选择弹窗

**其他**
- `toast_custom.xml` - 自定义 Toast 布局 (应用图标 + 文字)
- `view_bookmark_manage_bar.xml` - 收藏管理栏

### 16.2 Drawable (`res/drawable/`)
**形状 (12 个)**
- `banner_bg_rounded.xml` - 轮播圆角背景
- `bg_avatar_circle.xml` - 头像圆圈
- `bg_chip_primary_container.xml` - 芯片容器
- `bg_circle_primary_container.xml` - 圆形容器
- `bg_circle_toggle.xml` - 圆形切换
- `bg_confirm_dialog_card.xml` - 确认弹窗卡片
- `bg_confirm_dialog_risk.xml` - 风险提示卡片
- `bg_dashed_border.xml` - 虚线边框
- `bg_drag_handle.xml` - 拖拽手柄
- `bg_filter_reorder_card.xml` - 筛选重排卡
- `bg_gradient_profile_header.xml` - 个人资料头渐变
- `bg_priority_badge.xml` - 优先级徽章圆角
- `bg_role_badge_{blue,gray,green,red}.xml` - 角色徽章 (4 色)
- `bg_rounded_{4,8,12,16,20,32}.xml` - 圆角矩形 (6 尺寸)
- `bg_selected_circle.xml` - 选中圆圈
- `bg_service_circle.xml` - 服务圆形
- `bg_service_icon_box.xml` - 服务图标盒
- `bg_step_dot_{active,inactive}.xml` - 步骤点 (活动/非活动)
- `bg_today_circle.xml` - 今天圆圈
- `circle_indicator.xml` - 圆点指示器
- `emoji_avatar_bg.xml` - emoji 头像背景
- `feed_type_tag_bg.xml` - 动态类型标签背景
- `filter_chip_bg.xml` - 筛选芯片背景
- `group_chat_section_bg.xml` - 群聊区域背景
- `ic_*.xml/png` - 图标 (矢量 + 位图)
- `indicator_dot.xml` - 指示点
- `search_bar_bg.xml` - 搜索栏背景
- `tab_indicator_bg.xml` - Tab 指示器背景
- `unread_badge_bg.xml` - 未读徽章

**关键图标 (矢量)**:
- `ic_schedule.xml` - 日程
- `ic_location.xml` - 位置
- `ic_group.xml` - 群组
- `ic_money.xml` - 经费
- `ic_qr_code.xml` - QR 码
- `ic_phone.xml` - 电话
- `ic_email.xml` - 邮件
- `ic_service_*.xml` - 12 个服务图标 (Vector)
- `ic_launcher_logo.png` - 应用启动器图标 (MCP 生成)

### 16.3 Values (`res/values/`)
- `strings.xml` - 字符串资源
- `colors.xml` - 颜色 (`light_primary=#FF1A56DB`, `dark_primary=#FF0D47A1`, `light_primary_light=#FFE8EEFF`)
- `themes.xml` - Material 3 主题 (`Theme.CommunityCenter`)
- `attrs.xml` - 自定义属性
- `styles.xml` - 样式

### 16.4 Values-Night (`res/values-night/`)
- `colors.xml` - 深色主题颜色
- `themes.xml` - 深色主题

### 16.5 Menu (`res/menu/`)
- `bottom_nav_menu.xml` - 底部导航 4 Tab

### 16.6 XML (`res/xml/`)
- `backup_rules.xml` - 备份规则
- `data_extraction_rules.xml` - 数据提取规则
- `file_paths.xml` - FileProvider 路径

### 16.7 Color (`res/color/`)
- `nav_item_selector.xml` - 底部导航颜色选择器
- `radio_button_tint.xml` - 单选按钮色调

### 16.8 Mipmap (`res/mipmap-*/`)
各密度启动器图标 (HDPI/MDPI/XHDPI/XXHDPI/XXXHDPI):
- `ic_launcher.webp` - 圆角应用图标
- `ic_launcher_round.webp` - 圆形应用图标

---

## 十七、关键业务规则速查

| 规则 | 实现位置 |
|------|----------|
| Token 401 处理 | `HttpUtil.onFailure()` → `handleUnauthorized()` → 跳 LoginActivity |
| 角色权限显示 | `UserIdentity.getClubs().get(i).getRoleName()` / `getDepts()` |
| 活动详情按钮权限 | `ActivityDetailActivity.isManagerOrAbove()` (OFFICER+) |
| 签到选择倒计时 | `CheckInSelectActivity.CountdownTask` (Handler + WeakReference) |
| 日期选择器 UTC | `MaterialDatePicker` 配 `SimpleDateFormat.setTimeZone("UTC")` 避免时区偏移 |
| 快捷操作 4 默认 | `QuickActionAdapter.DEFAULT_ITEMS` 4 项 + `ALL_EXTRA_ACTIONS` 21 项 (去 join_club) |
| 部门选择器权限 | 角色 `HEAD+` 看全部 5 部门, `MEMBER` 仅看自己 |
| 活动报告权限 | ServiceFragment `setMgmtEnabled()` + `currentUserRoleName` (TEACHER/DIRECTOR) |
| 中文翻译 | `DisplayTranslator.translateActivityStatus/Type/Scope/Role` |
| 显示缓存 | `MainActivity.loadDisplayCaches()` → `DisplayTranslator.cacheClubs/Depts/Colleges/Majors` |
| 头像加载 | `HttpUtil` + 头像路径拼接 |
| 文件上传 | `UploadService.uploadFile()` + `FileProvider` |

---

## 十八、构建与部署

### 本地构建
```bash
cd CommunityCenter
./gradlew assembleDebug
# 输出: app/build/outputs/apk/debug/app-debug.apk
```

### 安装到模拟器
```bash
# MuMu 模拟器 ADB
$adb = "<YOUR_ADB_PATH>/adb.exe"
& $adb -s 127.0.0.1:5555 install -r app/build/outputs/apk/debug/app-debug.apk
& $adb -s 127.0.0.1:5557 install -r app/build/outputs/apk/debug/app-debug.apk
& $adb -s 127.0.0.1:5559 install -r app/build/outputs/apk/debug/app-debug.apk
```

### 启动应用
```bash
& $adb -s 127.0.0.1:5555 shell am start -n com.example.communitycenter/.LoginActivity
```

### 测试账号
统一密码: `Abc-123456`，详见 [账号总表.md](../账号总表.md)

- 11110001 (管理员) — 全部权限
- 20230001 (张三) — 主任 + 财务部长 + 多社团社长
- 20230004 (赵六) — 拉丁舞社社长 + 外宣部部长

---

## 十九、变更历史 (v1.0)

| 日期 | 内容 | Commit |
|------|------|--------|
| 2026-06-09 | 部门级联申请 + 纳新审核 + 身份/权限展示 | `1c87d4d` 等 |
| 2026-06-12 | 社团详情 3 Tab + 排序 + FAB + QR | `c561b37` 等 |
| 2026-06-13 | P0-1: 后端响应统一 snake_case + 前端 Bean 加 @SerializedName | `c2cbd02` |
| 2026-06-14 | 应用启动器图标替换 (MCP 生成) | `icon-20260614` |
| 2026-06-14 | 启动屏 (SplashScreen) + 自定义 Toast | `1e31877` 等 |
| 2026-06-14 | 活动 Tab 卡片扩 5 字段 (名称/时间/地点/范围) | `84901be` |
| 2026-06-15 | 活动详情 3 按钮加 isManagerOrAbove() 权限 | `dbba4e6` |
| 2026-06-15 | 签到选择卡片重构 + 状态圆角 + 自定义日期 | `1e31877` |
| 2026-06-15 | 活动报告汇总 UI 修复 + 主任权限 | `1e31877` |
