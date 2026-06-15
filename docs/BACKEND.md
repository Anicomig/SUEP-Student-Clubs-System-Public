# 后端文档 (Backend Documentation)

> **项目**: 上海电力大学校园社团管理系统
> **模块**: `ClubManagement/`
> **技术栈**: Spring Boot 2.7.18 + Java 11 + JdbcTemplate + MySQL 8.0
> **部署**: Apache Tomcat 9, 输出 `ClubManagement.war`

---

## 一、项目结构概�?
```
ClubManagement/
├── build.gradle                 # Gradle Groovy DSL 构建脚本
├── settings.gradle              # 项目�?├── gradle/                      # Gradle Wrapper
├── gradlew / gradlew.bat        # Gradle 命令
�?├── src/main/
�?  ├── java/org/example/        # Java 源码根包
�?  �?  ├── ClubManagementApplication.java   # Spring Boot 入口
�?  �?  ├── config/              # 配置 (3 文件)
�?  �?  ├── controller/          # REST 端点 (14 文件)
�?  �?  ├── dto/                 # 数据传输对象 (8 文件)
�?  �?  �?  ├── admin/           # 管理员端 DTO (3)
�?  �?  �?  └── club/            # 社团�?DTO (5)
�?  �?  ├── exception/           # 异常体系 (3 文件)
�?  �?  ├── interceptor/         # 拦截�?(1 文件)
�?  �?  ├── model/               # 响应包装 (1 文件)
�?  �?  ├── repository/          # 数据访问�?(13 文件)
�?  �?  ├── scheduler/           # 定时任务 (1 文件)
�?  �?  ├── service/             # 业务逻辑�?(11 文件)
�?  �?  └── util/                # 权限工具 (2 文件)
�?  └── resources/
�?      ├── application.properties
�?      ├── schema-dept-join.sql
�?      └── db/
�?          ├── fix_p0_2_swap_image_description.sql
�?          └── fix_p0_3_backfill_scope.sql
�?├── src/test/                    # 单元 + 集成测试
└── build/                       # 编译产物 (�?build/libs/ClubManagement.war)
```

---

## 二、构建与配置

### 2.1 `build.gradle`
Gradle Groovy 构建脚本。关键依赖：
- `spring-boot-starter-web` (Spring Boot 2.7.18, Java 11, WAR)
- `spring-boot-starter-jdbc` (JdbcTemplate)
- `mysql:mysql-connector-java:8.0.33`
- `org.mindrot:jbcrypt:0.4` (BCrypt 密码)
- `com.bucket4j:bucket4j-core:8.7.0` (令牌桶限�?
- `lombok`, `com.h2database:h2` (测试)
- **输出**: `ClubManagement.war`

### 2.2 `src/main/resources/application.properties`
- 上下文路�? `/ClubManagement`
- MySQL: `jdbc:mysql://localhost:3306/club_management` (root/YOUR_DB_PASSWORD)
- HikariCP 连接�?(max 10 / min 5)
- Jackson: `yyyy-MM-dd HH:mm:ss`, `Asia/Shanghai`, `non_null`
- Multipart: max 5MB / request 10MB
- QR HMAC 密钥: `qr.hmac.secret` (64 hex chars)

### 2.3 `src/main/resources/db/*.sql`
| 文件 | 用�?|
|------|------|
| `schema-dept-join.sql` | 增量 DDL �?创建 `dept_join_applications` 表（部门级联纳新申请�?|
| `fix_p0_2_swap_image_description.sql` | 修复 P0-2 �?事务化交�?`image_url` / `description`（如被错误互换） |
| `fix_p0_3_backfill_scope.sql` | 修复 P0-3 �?事务化回�?`scope` / `max_participants`（NORMAL 申请级联丢失字段�?|

---

## 三、应用入�?
### 3.1 `ClubManagementApplication.java`
- **�?*: `org.example`
- **继承**: `SpringBootServletInitializer`
- **注解**: `@SpringBootApplication`, `@EnableScheduling`
- **方法**:
  - `protected SpringApplicationBuilder configure(SpringApplicationBuilder builder)` �?外部 Tomcat 入口
  - `public static void main(String[] args)` �?IDE / 命令行入�?
---

## 四、`config/` �?Spring 配置

| 文件 | 用�?| 关键方法 |
|------|------|----------|
| `CorsConfig.java` | CORS 跨域配置 | 允许所有源访问 `/api/**`（开发期�?|
| `RateLimitInterceptor.java` | 二维码生成限流（Bucket4j�?| 社团QR: 10�?�? 活动QR: 30�?�? 长期QR: 5�?�?|
| `WebConfig.java` | Web MVC 注册拦截�?| `AuthInterceptor` �?`/api/**`（排�?login/upload�? `RateLimitInterceptor` �?`/api/qrcode/**` |

---

## 五、`model/` �?响应包装

### `Result.java`
- **字段**: `int code`, `String message`, `T data`
- **静态工�?*:
  - `success(T data) / success()`
  - `error(int code, String message)`
  - `paginate(List<T> list, long total, int page, int size)` �?`Result<PageData<T>>`
- **内部�?*: `PageData<T>` (list, total, page, size)
- **方法**: `isSuccess()` �?`code == 200`

---

## 六、`exception/` �?异常体系

### `BusinessException.java`
- **继承**: `RuntimeException`
- **字段**: `int code`, `String errorCode` (可�?
- **构造函�?*: 2 �?/ 3 �?- **工厂方法**: `notFound()` (404) / `unauthorized()` (401) / `forbidden(reason)` (403) / `badRequest(detail)` (400) / `alreadyExists()` (400)

### `ErrorCode.java`
错误码常量（final class）。供前端 i18n 映射。分类：
- **认证**: `INVALID_CREDENTIALS`, `ACCOUNT_DISABLED`
- **用户**: `USER_NOT_FOUND`
- **社团**: `CLUB_NOT_EXIST`, `CLUB_NAME_DUPLICATE`, `ALREADY_MEMBER`, `NOT_MEMBER`, `IS_LEADER`, `IS_DEPT_HEAD`
- **申请**: `APPLICATION_NOT_FOUND`, `APPLICATION_ALREADY_PROCESSED`, `APPLICATION_TYPE_INVALID`
- **权限**: `UNAUTHORIZED_OPERATION`
- **签到**: `INVALID_GESTURE`
- **上传**: `FILE_TOO_LARGE`, `UNSUPPORTED_FORMAT`, `UPLOAD_FAILED`

### `GlobalExceptionHandler.java`
- **注解**: `@RestControllerAdvice`
- **处理**: `BusinessException` �?自定�?code; `MethodArgumentNotValidException` �?400; `IllegalArgumentException` �?400; `MaxUploadSizeExceededException` �?400 `[FILE_TOO_LARGE]`; 兜底 `Exception` �?500 脱敏

---

## 七、`interceptor/` �?认证拦截

### `AuthInterceptor.java`
- **继承**: `HandlerInterceptor`
- **行为**:
  1. 解析 `Authorization: Bearer {token}` �?  2. 缺失/格式�?�?HTTP 401 + JSON
  3. Token 无效/过期 �?HTTP 401
  4. 有效 �?注入 `request.setAttribute("userId", userId)` + `request.setAttribute("permMask", permMask)`
  5. 通过 `TokenRepository.findByToken()` + `UserRoleRepository.getEffectiveMask()` 获取数据

---

## 八、`util/` �?权限工具

### `Permission.java`
55 个权限位常量（bit 0~bit 54），分类�?- **基础 (0-3)**: `VIEW_CLUB_LIST`, `JOIN_CLUB`, `CREATE_CLUB`, `EDIT_SELF_PROFILE`
- **社团成员 (4-5)**: `VIEW_CLUB_MEMBERS`, `VIEW_CLUB_INFO`
- **社团干事 (6-7)**: `SUBMIT_ACTIVITY`, `VIEW_FINANCE`
- **社团副社�?(8-11)**: `MANAGE_MEMBER`, `APPROVE_JOIN`, `EDIT_CLUB_INFO`, `MANAGE_ACTIVITY`
- **社团社长 (12-13)**: `TRANSFER_LEADER`, `DISSOLVE_CLUB`
- **社管跨社团审�?(14-17)**: `APPROVE_ACTIVITY`, `APPROVE_CLUB_CREATE`, `APPROVE_LEADER_CHG`, `SUPERVISE_FINANCE`
- **社管部长 (18)**: `MANAGE_DEPT`
- **社管主任�?(19-22)**: `MANAGE_ALL_CLUBS`, `MANAGE_USERS`, `SYSTEM_CONFIG`, `MANAGE_SHEGUAN`
- **动�?(23-26)**: `PUBLISH_FEED`, `PIN_FEED`, `DELETE_FEED`, `BOOKMARK_FEED`
- **通用 (27-30)**: `APPLY_LEADER`, `CHECK_IN`, `APPLY_DEPT`, `QUIT_CLUB`
- **社团财务 (31-32)**: `EXPENSE_APPLY`, `EXPENSE_REIMBURSE`
- **社管财务审核 (33-34)**: `APPROVE_EXPENSE`, `APPROVE_REIMBURSE`
- **社管其他 (35-37)**: `VIEW_ACTIVITY_REPORT`, `APPROVE_DEPT_LEADER`, `QUIT_DEPT`
- **个人信息 (38-42)**: `VIEW_MY_APPLICATIONS`, `VIEW_ACTIVITY_CALENDAR`, `VIEW_NOTIFICATIONS`, `VIEW_MY_ROLES`, `VIEW_MY_BOOKMARKS`
- **部门专属 (43-54)**: `PUBLISH_ANNOUNCEMENT` ~ `VIEW_CLUB_STATS`

### `PermissionUtil.java`
- `static boolean hasPermission(long mask, int bit)` �?`(mask & (1L << bit)) != 0`
- `static void requirePermission(long mask, int bit, String message)` �?缺权限抛 403
- `static void requirePermission(long mask, int bit)` �?默认消息
- `static long merge(long... masks)` �?OR 合并
- `static boolean isAdmin(long mask)` �?bit 19/20/21 任一即管理员

---

## 九、`dto/` �?数据传输对象

### `dto/admin/` (3 文件)
| 文件 | 字段 |
|------|------|
| `ActivityReport.java` | `totalCount`, `totalParticipants`, `totalBudget`, `clubCount`, `List<ClubActivities> clubs` |
| `ActivitySummary.java` | `activityId`, `name`, `startTime`, `participants`, `budget`, `reportStatus` |
| `ClubActivities.java` | `clubId`, `clubName`, `List<ActivitySummary> activities` |

### `dto/club/` (5 文件)
| 文件 | 字段 |
|------|------|
| `ActivityItem.java` | 完整活动字段�?9 项含 scope/maxParticipants/needsAudit �?P0-3 扩展），所�?getter �?`@JsonProperty("snake_case")` |
| `Club.java` | `clubId`, `clubName`, `clubType`, `description`, `leaderId`, `logoUrl`, `advisorName`, `advisorDept`, `memberCount`, `allocatedFund`, `createTime`, `status` |
| `ClubMember.java` | `userId`, `userName`, `avatarUrl`, `roleName`, `permMask`, `joinTime` |
| `FinanceOverview.java` | 聚合（balance 自动计算�?|
| `FinanceRecord.java` | `recordId`, `clubId`, `recordType` (INCOME/EXPENSE/ALLOCATION), `amount`, `balanceBefore/After`, `description`, `createTime` |

---

## 十、`repository/` �?数据访问�?(13 文件)

所�?Repository 使用 `JdbcTemplate`（无 ORM），直接执行 SQL�?
### `ActivityRepository.java`
活动数据访问（`activities` 表）�?- `findById(String activityId) �?ActivityItem`
- `insert(...)` �?14 参（级联创建，P0-3 修复�?scope/maxParticipants/needsAudit�?- `insertDirect(...)` �?DAILY 日常活动直接创建
- `updateStatus(String, String)` �?状态机
- `updateReport(...)` �?提交报告
- `markSupplementaryAudited(...)` �?补交审核标记
- `markOngoing()` / `markFinished()` �?定时器调�?- `ACTIVITY_ROW_MAPPER` �?全部字段映射

### `ActivityRegistrationRepository.java`
活动报名（`activity_registrations` 表）�?- `insert(registrationId, activityId, userId, remark)` �?报名
- `findByActivityAndUser(activityId, userId) �?Map`
- `existsByActivityAndUser(activityId, userId, status) �?boolean`
- `countByActivity(activityId) �?int` �?当前报名�?- `findByActivity(activityId) / findByUser(userId) �?List<Map>`
- `updateStatus(registrationId, status, cancelTime)`
- `markCheckedIn(activityId, userId)` �?REGISTERED �?CHECKED_IN

### `AdminRepository.java`
管理员数据访问�?- `getDashboardStats() �?Map` �?用户�?社团�?待审�?- `findUsers(keyword, offset, size) / countUsers(keyword)` �?用户列表
- `updateUserRole(userId, roleName, permMask)` �?修改全局角色
- `updateUserStatus(userId, status)` �?ACTIVE / DISABLED
- `getActivityReportAggregate(startDate, endDate) �?Map` �?聚合
- `getTotalParticipants(startDate, endDate) �?int` �?参与人次
- `getActivityReportList(startDate, endDate) �?List<ClubActivities>` �?按社团分�?
### `ApplicationRepository.java`
**最复杂**。处�?5 张申请表的路由（�?applyId 前缀）�?- **路由**: `JC_/CC_/AA_/LA_/FA_/DJ_` �?`join_club_applications` / `club_create_applications` / `activity_applications` / `leader_applications` / `fund_applications` / `dept_join_applications`
- `insertJoinClub/insertCreateClub/insertActivity/insertLeader/insertFund` �?5 �?INSERT
- `insertActivity(applyId, clubId, applicantId, name, type, scope, maxParticipants, needsAudit, ...)` �?12 参扩展版
- `findById(applyId) �?Map` �?按前缀�?- `updateStatus(applyId, status, auditorId, comment)` �?通用 UPDATE
- `findByUserId(userId) �?List<Map>` �?UNION ALL 5 张表
- `findByTypeAndStatus(type, status) �?List<Map>` �?审核列表（支�?IN 子句�?- `findPendingAll() / findPendingByTypes(types) �?List<Map>`
- `hasPendingJoinClub / hasPendingLeaderApply` �?重复校验
- `updateTargetRole(applyId, targetRole)` �?PROMOTION 目标角色
- `insertDeptJoin / approveDeptJoin / updateDeptJoin` �?部门级联
- `findPendingByDeptId / findAllPendingDept / findReviewedByDeptId / findAllReviewedDept` �?部门级联申请

### `AuditLogRepository.java`
审计日志�?- `insert(logId, userId, action, targetType, targetId, detail)` �?写日�?- `findAll(offset, size) / countAll()` �?全部分页
- `findByUserId(userId, offset, size) / countByUserId(userId)` �?按用�?
### `CheckInRepository.java`
签到记录（`activity_check_ins` 表）�?- `insert(checkInId, userId, activityId, sessionId?, checkMode)` �?5 参版（含 sessionId�?- `insert(checkInId, userId, activityId, checkMode)` �?4 参版（旧版兜底）
- `exists(userId, activityId) �?boolean`
- `findByUserId(userId, offset, size) / countByUserId(userId)` �?签到历史
- `findBySessionId(sessionId) �?List<Map>` �?签到窗口人员

### `CheckInSessionRepository.java`
签到窗口（`check_in_sessions` 表）�?- `insert(sessionId, activityId, openTime, closeTime, deadlineMinutes, expiresAt, mode, gesture, qrContent, status, createdBy)`
- `findById(sessionId) / findByActivity(activityId) �?List<Map>`
- `existsOpenSession(activityId) �?boolean`
- `updateStatus(sessionId, status, closeTime)`
- `incrementRecordCount(sessionId)` �?签到 +1
- `markExpired()` �?定时器调�?- `findCheckInActivities(userId) �?List<Map>` �?三优先级排序（已报名 > 已加�?> 其他�?
### `ClubRepository.java`
**最丰富�?Repository**。社�?成员/活动/财务/时间线�?- **RowMappers**: `CLUB_ROW_MAPPER`, `MEMBER_ROW_MAPPER`, `FINANCE_RECORD_ROW_MAPPER`, `ACTIVITY_ROW_MAPPER`
- `findList(keyword, type, offset, size) / countList(keyword, type)` �?社团列表
- `findById(clubId) / existsByName(name)`
- `findMembers(clubId) / findMembersByRole(clubId, List<roles>) / findMemberRole(clubId, userId)` �?成员
- `updateMemberRole(clubId, userId, newRole, newPermMask)` / `deleteMemberRole(...)` / `decrementMemberCount(...)`
- `findActivities(clubId, status)` �?活动
- `getFinanceOverview(clubId)` �?聚合
- `findTopByMemberCount(limit)` �?推荐
- `findFinanceRecords(clubId, type, offset, size) / countFinanceRecords(...)` �?财务流水
- `findTimeline(clubId, offset, size) / countTimeline(clubId)` �?社团时间�?- `incrementMemberCount(clubId)` �?入社审核通过
- `insert(...)` / `updateLeader(clubId, leaderId) / updateStatus(clubId, status)`
- `addAllocatedFund(clubId, amount)` �?经费拨付
- `findJoinClubApplications(clubId, status) / findLeaderApplications(clubId, status)` �?申请

### `DeptRepository.java`
部门数据访问�?- `findMembers(deptId) / updateMemberRole(userId, deptId, roleName, permMask) / removeMember(userId, deptId)`
- `getFinanceOverview() �?Map` �?待审金额 / 本月处理
- `findFinanceRecords(type, offset, size) / countFinanceRecords(type)`
- `findDeptName(deptId) / findAll() �?List<Map>`

### `FeedRepository.java`
**动态数据访�?*。核�? 可见性过滤（PUBLIC/CLUB_SCOPE/DEPT_SCOPE/ROLE_SCOPE）�?- `FEED_ROW_MAPPER` �?�?`isLiked, isBookmarked, publisherName, scopeName`
- `findFeeds(userId, type, scope, scopeId, keyword, page, size) �?List<Map>` �?核心查询（动�?SQL 拼接可见性）
- `countFeeds(userId, ...)` / `findById(feedId) / findByIdWithVisibility(feedId, userId)`
- `findUserClubIds(userId) / hasDeptRole(userId) / findUserRoleNames(userId)` �?可见性上下文
- `insertFeed(feedId, publisherId, scopeType, scopeId, feedType, title, content, imageUrl, visibility, targetScope, targetId)`
- `updateLikeCount(feedId, delta) / incrementCommentCount(feedId) / decrementCommentCount(feedId) / softDelete(feedId)`
- `insertLike / deleteLike / isLiked` �?点赞
- `findComments(feedId) / insertComment / findCommentById / deleteComment` �?评论
- `isBookmarked(userId, feedId) / findFilters(userId) �?Map` �?filters
- `findBanners() �?List<Map>` �?轮播�?- `findNotifications(userId) �?List<Map>`

### `FinanceRepository.java`
财务流水。UUID 生成 `FR_` 前缀�?- `insert(clubId, applyId, recordType, amount, description)` �?插入流水

### `NotificationRepository.java`
通知�?- `insert(notificationId, userId, type, title, description, refType, refId)`
- `findByUserId(userId) / markAsRead(notificationId) / markAllAsRead(userId)`

### `TokenRepository.java`
Token 持久化（UUID�? �?TTL）�?- `createToken(userId) �?String` (UUID)
- `findByToken(token) �?String` (userId �?null)
- `deleteToken(token) / deleteAllByUserId(userId)`

### `UserRepository.java`
用户数据访问（最广泛）�?- `findByUserId(userId) �?Map` (含密�?
- `exists(userId) / findUserInfo(userId) / findPassword(userId)`
- `findUserClubs(userId, minRole) �?List<Map>` (minRole 过滤)
- `findPromotableClubs(userId) / findClubApplicationStatus(userId, clubId) / isClubLeader(userId, clubId)`
- `deleteClubMembership(...) / deleteClubMembershipIfNotLeader(...)` �?原子删除
- `decrementClubMemberCount(clubId)`
- `deleteDeptMembership(...) / deleteDeptMembershipIfNotHead(...)` �?原子删除
- `isDeptHead(userId, deptId) / findUserDept(userId) / findUserDepts(userId, minRole)`
- `findBookmarks(userId, type, offset, size) / countBookmarks(userId, type)`
- `insertBookmark / deleteBookmark / deleteBookmarks(userId, List<feedIds>)`
- `findUserActivities(userId, monthStart, monthEnd) / findCheckInHistory(userId, offset, size) / countCheckInHistory(userId)`
- `updateUser(userId, Map<field, value>)` �?动�?SQL

### `UserRoleRepository.java`
**最关键�?RBAC 仓库**�?- **内部�?*: `UserRoleInfo` (id, userId, scopeType, scopeId, roleName, permMask)
- `findPermMasksByUserId(userId) / findByUserId(userId) / getEffectiveMask(userId)` �?**OR 合并�?scope 掩码**
- `insert(userId, scopeType, scopeId, roleName, permMask) / updateRoleAndMask(...) / deleteByScope(...) / delete(...) / findRole(...) / exists(...) / findDeptByUserId(userId)`
- `existsByUserAndScope(userId, scopeType, scopeId)` �?用于 scope 校验
- `findUsersWithPermission(permissionBit) �?List<userId>` �?权限反查
- `findClubRoleName(userId, scopeType, scopeId) �?String` �?角色名查询（前端 `user_club_role` 字段来源�?
---

## 十一、`service/` �?业务逻辑�?(11 文件)

### `ActivityService.java`
**活动业务核心**�?- `String createDirect(clubId, req, userId, permMask)` �?DAILY 日常活动直接创建
- `Map getDetail(activityId, userId, permMask)` �?活动详情（含 `currentUserStatus`: `is_member`, `is_registered`, `can_check_in`, `user_club_role`�?- `void updateStatus(activityId, newStatus, userId, permMask)` �?状态机
- `String submitSupplementaryAudit(activityId, userId, permMask)` �?DAILY 补交审核
- `void submitReport(activityId, summary, reportUrl, userId, permMask)` �?提交报告

### `ActivityRegistrationService.java`
- `String register(activityId, remark, userId, permMask)` �?scope=REGISTERED 才允�?- `void cancelRegistration(activityId, userId, permMask)`
- `List<Map> getRegistrations(activityId, permMask)` �?报名名单

### `AdminService.java`
管理员业务�?- `Map getDashboard()` �?统计
- `PageData<Map> listUsers(keyword, page, size, permMask)` (需 MANAGE_USERS)
- `void updateUserRole(userId, roleName, permMask)` �?�?perm_mask
- `void updateUserStatus(userId, status, permMask)` �?ACTIVE / DISABLED
- `PageData<Club> listAllClubs(keyword, type, status, page, size, permMask)` (需 MANAGE_ALL_CLUBS)
- `void updateClubStatus(clubId, status, permMask)`
- `List<Map> listApplications(type, status, permMask)`
- `ActivityReport getActivityReport(startDate, endDate, permMask)` �?活动报告汇�?- `PageData<Map> getAuditLogs(userId, scope, page, size, permMask)` (需 SYSTEM_CONFIG)
- 私有 `computeGlobalMask(roleName)` �?TEACHER mask 包含 bit 27 (APPLY_LEADER)

### `ApplicationService.java`
**全系统最复杂的业�?*。处�?12 种申请类型�?- **常量掩码**: `MEMBER_MASK`, `OFFICER_MASK`, `VICE_PRESIDENT_MASK`, `PRESIDENT_MASK`, `DEPT_MEMBER_MASK`
- `Map submit(req, userId, permMask)` �?12 种类型处�?
  - `JOIN_CLUB` (入社)
  - `CREATE_CLUB` (创建社团)
  - `ACTIVITY` (活动申请)
  - `LEADER_CHANGE` (转让负责�?
  - `PROMOTION` (晋升)
  - `APPLY_LEADER` (申请负责�?
  - `DISSOLVE_CLUB` (解散)
  - `FUND_EXPENSE` (经费申请)
  - `FUND_REIMBURSE` (经费报销)
  - `APPLY_DEPT` (申请入部) �?handleApplyDept
  - `QUIT_CLUB` (退�? �?handleQuitClub (社长不能退)
  - `QUIT_DEPT` (退�? �?handleQuitDept
- `Map audit(applyId, status, comment, auditorId, permMask)` �?审核 + 级联
- `private void cascadeApprove(app)` �?9 种级联（INSERT user_roles, INSERT clubs, INSERT finance_records 等）
- `Map auditDeptJoin(applyId, status, comment, userId, permMask)` �?部门级联审核
- `List<Map> getMyApplications(userId)` �?全部申请（UNION ALL�?- `List<Map> getPending(userId, permMask)` �?待审申请（按权限位路由）
- `List<Map> getDeptPending/getDeptReviewed(userId, permMask)` �?部门级联
- 私有工具: `generateApplyId(type)`, `required(map, key)`, `parseBigDecimal(val)`, `getMaskForRole(roleName)`, `toTimestamp(value)`

### `AuthService.java`
- `Map<String,String> login(studentId, password)` �?BCrypt 校验
- `void logout(token)`
- `String validateToken(token)` �?�?Interceptor �?
### `CheckInService.java`
**签到业务**�?- `Map checkIn(userId, sessionId, activityId, gesture, permMask)` �?sessionId 优先，活动期间校验，scope 校验
- `PageData<Map> getHistory(userId, page, size, permMask)` �?签到历史
- 私有: `validateActivityPeriod(activity)`, `validateScope(userId, activity)`, `convertToLocalDateTime(value)` (兼容多种 Spring JDBC 类型)

### `CheckInSessionService.java`
- **常量**: `ALLOWED_DEADLINES = {3, 5, 10, 15, 30}` 分钟
- `String openSession(activityId, req, userId, permMask)` �?生成 `CIS_` 前缀 sessionId
- `void closeSession(sessionId, userId, permMask)`
- `List<Map> getSessionsByActivity(activityId, permMask)`
- `Map getSessionQR(sessionId, permMask)` �?生成 QR 内容
- `List<Map> getSessionRecords(sessionId, permMask)` �?签到名单

### `ClubService.java`
- `PageData<Club> listClubs(keyword, type, page, size, permMask)` (需 VIEW_CLUB_LIST)
- `Club getDetail(clubId, permMask)` (需 VIEW_CLUB_INFO)
- `boolean checkName(name, permMask)` (需 CREATE_CLUB)
- `List<ClubMember> getMembers(clubId, role, permMask)`
- `void updateMemberRole(clubId, userId, newRole, permMask)` (需 MANAGE_MEMBER)
- `void removeMember(clubId, userId, permMask)` �?社长不可移除
- `List<ActivityItem> getActivities(clubId, status, permMask)` (需 MANAGE_ACTIVITY)
- `FinanceOverview getFinanceOverview(clubId, permMask)` (需 VIEW_FINANCE)
- `PageData<FinanceRecord> getFinanceRecords(clubId, type, page, size, permMask)` (需 VIEW_FINANCE)
- `List<Club> recommend(permMask)` �?按成员数降序�?6
- `List<Map> getJoinClubApplications(clubId, status, permMask)` (需 APPROVE_JOIN)
- `List<Map> getLeaderApplications(clubId, status, permMask)` (需 APPROVE_LEADER_CHG)
- `List<Map> getTimeline(clubId, page, size, permMask) / int countTimeline(clubId, permMask)` (需 VIEW_CLUB_INFO)
- 私有 `getDefaultMaskForRole(roleName)` �?返回 baseBits + 角色特化�?
### `DeptService.java`
- `List<Map> getMembers(deptId, permMask)` (需 VIEW_DEPT_MEMBERS)
- `void updateMemberRole(deptId, userId, roleName, permMask)` (需 MANAGE_DEPT_MEMBERS)
- `void removeMember(deptId, userId, permMask)` (需 MANAGE_DEPT_MEMBERS + MANAGE_DEPT)
- `List<Map> listAll()`
- `Map getFinanceOverview(permMask)` (需 VIEW_DEPT_FINANCE)
- `PageData<Map> getFinanceRecords(type, page, size, permMask)` (需 VIEW_DEPT_FINANCE)
- 私有: `validateRoleHierarchy(targetRole, permMask)` �?DEPT_HEAD 仅主任可设置; `computeDeptRoleMask(roleName)`

### `FeedService.java`
**动态服�?*。可见性校验是核心�?- `Map publish(publisherId, scopeType, scopeId, feedType, title, content, imageUrl, visibility, targetScope, targetId, permMask)` (需 PUBLISH_FEED)
- `List<Map> getFeeds(userId, type, scope, scopeId, keyword, page, size, permMask)` (需 VIEW_NOTIFICATIONS)
- `int countFeeds(userId, ...)`
- `Map getFeedDetail(feedId, userId, permMask)` �?�?comments + bookmark/like
- `Map addComment(feedId, userId, content)` �?含可见性过�?- `void deleteComment(commentId, userId)` �?仅作�?- `Map getFilters(userId, permMask)` �?types/scopes/clubs
- `List<Map> getBanners(permMask) / getNotifications(userId, permMask)`
- `void like(userId, feedId, permMask) / unlike(userId, feedId, permMask)`
- 私有: `validateVisibility(userId, visibility, scopeId, targetId)`, `generateFeedId()`

### `QRCodeService.java`
- **密钥**: `${qr.hmac.secret}` (HMAC-SHA256)
- `String generateContent(school, type, name, id, expiresAt)` �?生成 `SCHOOL:xxx|TYPE:xxx|NAME:xxx|ID:xxx|EXP:xxx|SIG:xxx`
- `boolean verify(qrContent)` �?验证签名 + 过期
- `String parseField(payload, key)` �?pipe-delimited 字段提取

### `UploadService.java`
- **配置**: `MAX_FILE_SIZE = 5MB`, `UPLOAD_ROOT = /opt/tomcat/webapps/ClubManagement/uploads`, `BASE_URL = http://YOUR_SERVER_IP:8080/ClubManagement`
- **白名�?*: jpg/jpeg/png/webp
- `String uploadFile(file)` �?路径 `uploads/yyyy/MM/{uuid}.{ext}`
- 私有: `extractExtension(filename)`, `validateMagicNumber(in)` (12 字节头校�?

### `UserService.java`
16 个端点的业务层�?- `Map getUserIdentity(userId, permMask)` (需 VIEW_MY_ROLES) �?返回 global/clubs/depts
- `Map getUserInfo(userId, permMask)` (需 VIEW_MY_ROLES)
- `Map updateUserInfo(userId, body, permMask)` (需 VIEW_MY_ROLES) �?含密码修改（旧密码校验）
- `List<Map> getUserClubs(userId, minRole, permMask)` (需 VIEW_CLUB_LIST)
- `List<Map> getPromotableClubs(userId, permMask)` (需 VIEW_MY_ROLES)
- `Map getClubStatus(userId, clubId, permMask)` �?isMember/hasApplied/applicationStatus
- `void quitClub(userId, clubId, permMask)` �?原子删除（社长不可退�?- `void quitDept(userId, deptId, permMask)` �?原子删除（部长不可退�?- `void switchActiveScope(userId, scopeType, scopeId, permMask)` �?验证作用�?- `Map getUserDept(userId, permMask) / List<Map> getUserDepts(userId, minRole, permMask)`
- `PageData<Map> getBookmarks(userId, type, page, size, permMask)` (需 VIEW_MY_BOOKMARKS)
- `void addBookmark / removeBookmark / batchRemoveBookmarks`
- `List<Map> getUserActivities(userId, month, permMask)` (需 VIEW_NOTIFICATIONS) �?月历数据
- `PageData<Map> getCheckInHistory(userId, page, size, permMask)` (需 CHECK_IN)
- 私有: `getNextRole(currentRole)`, `toStringOrNull(obj)`

---

## 十二、`scheduler/` �?定时任务

### `ActivityStatusScheduler.java`
- **频率**: `@Scheduled(initialDelay = 10_000, fixedRate = 60_000)` �?�?60 �?- **任务**:
  1. `ActivityRepository.markOngoing()` �?UPCOMING �?ONGOING
  2. `ActivityRepository.markFinished()` �?�?FINISHED
  3. `CheckInSessionRepository.markExpired()` �?OPEN �?EXPIRED

---

## 十三、`controller/` �?REST 端点 (14 文件)

| Controller | 主要端点 (HTTP 方法 + 路径) | 权限 |
|------------|------------------------------|------|
| `AuthController` | POST /api/auth/login, POST /api/auth/logout | �?|
| `UserController` | GET /api/user/roles, GET /api/user/info, PUT /api/user/info, GET /api/user/clubs, GET /api/user/promotable-clubs, GET /api/user/clubs/application-status, POST /api/user/clubs/quit, POST /api/user/depts/quit, GET /api/user/depts, GET /api/user/bookmarks, POST /api/user/bookmarks, DELETE /api/user/bookmarks, POST /api/user/bookmarks/batch-delete, GET /api/user/activities, GET /api/user/check-in-history, POST /api/auth/reset-password | VIEW_MY_ROLES / VIEW_CLUB_LIST / VIEW_MY_BOOKMARKS / CHECK_IN |
| `ClubController` | GET /api/clubs, GET /api/clubs/{id}, GET /api/clubs/{id}/members, GET /api/clubs/{id}/members/candidates, PUT /api/clubs/{id}/members/{userId}/role, DELETE /api/clubs/{id}/members/{userId}, GET /api/clubs/{id}/activities, GET /api/clubs/{id}/finance/overview, GET /api/clubs/{id}/finance/records, GET /api/clubs/{id}/timeline, GET /api/clubs/{id}/applications/join, GET /api/clubs/{id}/applications/leader, POST /api/clubs/check-name, GET /api/clubs/recommend | VIEW_CLUB_LIST / VIEW_CLUB_INFO / MANAGE_MEMBER / MANAGE_ACTIVITY / VIEW_FINANCE / APPROVE_JOIN / APPROVE_LEADER_CHG / CREATE_CLUB |
| `ApplicationController` | GET /api/applications/my, GET /api/applications/pending, GET /api/applications/dept-pending, GET /api/applications/dept-reviewed, GET /api/applications/{id}, POST /api/applications (12 种类�?, PUT /api/applications/{id}/audit, PUT /api/applications/dept/{id}/audit | VIEW_MY_APPLICATIONS / MANAGE_ALL_CLUBS / MANAGE_DEPT / etc. |
| `ActivityController` | 14 个端�? POST /api/clubs/{id}/activities (DAILY), GET /api/clubs/{id}/applications/activity, GET /api/activities/{id}, PUT /api/activities/{id}/status, POST /api/activities/{id}/check-in/sessions, PUT /api/check-in/sessions/{id}/close, GET /api/activities/{id}/check-in/sessions, GET /api/check-in/sessions/{id}/records, POST /api/activities/{id}/submit-audit, PUT /api/activities/{id}/report, POST /api/activities/{id}/register, DELETE /api/activities/{id}/register, GET /api/activities/{id}/registrations, GET /api/qrcode/activity-session/{id} | MANAGE_ACTIVITY / MANAGE_ALL_CLUBS / CHECK_IN / etc. |
| `CheckInController` | POST /api/check-in, GET /api/user/check-in-select | CHECK_IN |
| `DeptController` | GET /api/depts, GET /api/depts/{id}/members, PUT /api/depts/{id}/members/{userId}/role, DELETE /api/depts/{id}/members/{userId}, GET /api/depts/finance/overview, GET /api/depts/finance/records | VIEW_DEPT_MEMBERS / MANAGE_DEPT_MEMBERS / MANAGE_DEPT / VIEW_DEPT_FINANCE |
| `FeedController` | POST /api/feeds, GET /api/feeds, GET /api/feeds/filters, GET /api/feeds/{id}, GET /api/feeds/{id}/comments, POST /api/feeds/{id}/comments, DELETE /api/feeds/comments/{id}, POST /api/feeds/{id}/like, DELETE /api/feeds/{id}/like | PUBLISH_FEED / VIEW_NOTIFICATIONS / MANAGE_ALL_CLUBS |
| `BannerController` | GET /api/banners | VIEW_NOTIFICATIONS |
| `NotificationController` | GET /api/notifications, PUT /api/notifications/{id}/read, PUT /api/notifications/read-all | VIEW_NOTIFICATIONS |
| `QRCodeController` | GET /api/qrcode/club/{id}?hours=6, GET /api/qrcode/activity-session/{id} | (�?RateLimitInterceptor 限流) |
| `UploadController` | POST /api/upload (multipart) | �?|
| `ChatroomController` | (占位) | �?|
| `AdminController` | GET /api/admin/dashboard, GET /api/admin/users, PUT /api/admin/users/{id}/role, PUT /api/admin/users/{id}/status, GET /api/admin/clubs, PUT /api/admin/clubs/{id}/status, GET /api/admin/applications, GET /api/admin/activities/report, GET /api/admin/audit-logs | MANAGE_USERS / MANAGE_ALL_CLUBS / SYSTEM_CONFIG |

---

## 十四、`src/test/` �?测试 (10 文件)

### 测试�?| 文件 | 类型 | 说明 |
|------|------|------|
| `GenerateHash.java` | 工具 | 生成 BCrypt 哈希（密�?`Abc-123456`�?|
| `BusinessExceptionTest.java` | 单元 | 覆盖 BusinessException 构造函�?工厂方法 |
| `ResultTest.java` | 单元 | 验证 `success`, `error`, `paginate` 工厂方法 |
| `PermissionUtilTest.java` | 单元 | 验证 `hasPermission`, `requirePermission`, `merge`, `isAdmin` |
| `AuthIntegrationTest.java` | 集成 | `MockMvc` 测试登录/Token 缺失场景 (A1-A4) |
| `PermissionIntegrationTest.java` | 集成 | 验证 8 个不同角色的权限隔离 (B1-B8) |
| `ClubListIntegrationTest.java` | 集成 | 社团列表搜索/分页 (E1-E3) |
| `ClubApplicationsTest.java` | 集成 | 社长查看入社申请 (F1) |
| `FeedIntegrationTest.java` | 集成 | 动态可见性过�?(D1-D4) |
| `CascadeIntegrationTest.java` | 集成 | 审核级联路径 (C1-C5) |
| `CheckInTest.java` | 集成 | 签到功能 (G1-G2) |
| `AuditLogsTest.java` | 集成 | 管理员查询审计日�?(H1) |

### 测试资源
- `application.properties` �?H2 内存数据库配�?- `schema.sql` �?测试�?DDL�?3 张表�?- `data.sql` �?测试种子数据�?0 社团, 4 用户, 6 动�? 2 活动�?
---

## 十五、关键业务规则速查

| 规则 | 实现位置 |
|------|----------|
| Token 7 天过�?| `TokenRepository.createToken()` + `AuthManager.isTokenExpired()` |
| BCrypt 密码 | `UserRepository.findPassword()` + `AuthService.login()` |
| 社团不能重复�?| `ClubRepository.existsByName()` + `ClubService.checkName()` |
| 社长不可退 | `UserRepository.deleteClubMembershipIfNotLeader()` (原子 SQL) |
| 社长不可被移�?| `ClubService.removeMember()` 检�?|
| 部门纳新级联 | `ApplicationService.auditDeptJoin()` + `cascadingApplyApprove` |
| 活动 scope 校验 | `CheckInService.validateScope()` (ALL/CLUB_MEMBERS/REGISTERED) |
| 签到 QR 签名验证 | `QRCodeService.verify()` + 前端 `QrPayloadUtil.parse()` |
| 部门/社团 状态切�?| `AdminService.updateClubStatus()` / `UserRepository.updateUserStatus()` |
| OR-merge �?scope 权限 | `UserRoleRepository.getEffectiveMask()` (合并 GLOBAL+CLUB+DEPT) |

---

## 十六、部�?
### 本地构建
```bash
cd ClubManagement
./gradlew war -x test
# 输出: build/libs/ClubManagement.war
```

### 部署到服务器
```bash
# 替换 YOUR_SERVER_IP 为你的服务器公网 IP
scp build/libs/ClubManagement.war your_user@YOUR_SERVER_IP:/home/your_user/
ssh your_user@YOUR_SERVER_IP
echo 'YOUR_SUDO_PASSWORD' | sudo -S sh -c 'rm -rf /opt/tomcat/webapps/ClubManagement && cp /home/your_user/ClubManagement.war /opt/tomcat/webapps/ && systemctl restart tomcat'
```

### 测试登录
```bash
curl -X POST http://YOUR_SERVER_IP:8080/ClubManagement/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"studentId":"20230001","password":"Abc-123456"}'
```

---

## 十七、变更历�?(v1.0)

| 日期 | 内容 | Commit |
|------|------|--------|
| 2026-06-13 | 活动系统 v1.0 重构�?5 个端点） | `c2cbd02` |
| 2026-06-14 | P0-1: 后端响应字段统一 snake_case | `ca7a2d3` |
| 2026-06-14 | P0-3: scope/maxParticipants 级联丢失修复 | `989137f` |
| 2026-06-15 | 部门成员表重�?+ scope 扩展 | `2ef8045` |
| 2026-06-15 | OFFICER_MASK 补全 bit 11 | `338fe67` |
| 2026-06-15 | 活动报告汇总重�?(DTO + 聚合 + 分组) | `9f8efec` |
