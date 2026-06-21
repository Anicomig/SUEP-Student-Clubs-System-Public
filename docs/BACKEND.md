# 鍚庣鏂囨。 (Backend Documentation)

> **椤圭洰**: 涓婃捣鐢靛姏澶у鏍″洯绀惧洟绠＄悊绯荤粺
> **妯″潡**: `ClubManagement/`
> **鎶€鏈爤**: Spring Boot 2.7.18 + Java 11 + JdbcTemplate + MySQL 8.0
> **閮ㄧ讲**: Apache Tomcat 9, 杈撳嚭 `ClubManagement.war`

---

## 涓€銆侀」鐩粨鏋勬瑙?
```
ClubManagement/
鈹溾攢鈹€ build.gradle                 # Gradle Groovy DSL 鏋勫缓鑴氭湰
鈹溾攢鈹€ settings.gradle              # 椤圭洰鍚?鈹溾攢鈹€ gradle/                      # Gradle Wrapper
鈹溾攢鈹€ gradlew / gradlew.bat        # Gradle 鍛戒护
鈹?鈹溾攢鈹€ src/main/
鈹?  鈹溾攢鈹€ java/org/example/        # Java 婧愮爜鏍瑰寘
鈹?  鈹?  鈹溾攢鈹€ ClubManagementApplication.java   # Spring Boot 鍏ュ彛
鈹?  鈹?  鈹溾攢鈹€ config/              # 閰嶇疆 (3 鏂囦欢)
鈹?  鈹?  鈹溾攢鈹€ controller/          # REST 绔偣 (14 鏂囦欢)
鈹?  鈹?  鈹溾攢鈹€ dto/                 # 鏁版嵁浼犺緭瀵硅薄 (8 鏂囦欢)
鈹?  鈹?  鈹?  鈹溾攢鈹€ admin/           # 绠＄悊鍛樼 DTO (3)
鈹?  鈹?  鈹?  鈹斺攢鈹€ club/            # 绀惧洟绔?DTO (5)
鈹?  鈹?  鈹溾攢鈹€ exception/           # 寮傚父浣撶郴 (3 鏂囦欢)
鈹?  鈹?  鈹溾攢鈹€ interceptor/         # 鎷︽埅鍣?(1 鏂囦欢)
鈹?  鈹?  鈹溾攢鈹€ model/               # 鍝嶅簲鍖呰 (1 鏂囦欢)
鈹?  鈹?  鈹溾攢鈹€ repository/          # 鏁版嵁璁块棶灞?(13 鏂囦欢)
鈹?  鈹?  鈹溾攢鈹€ scheduler/           # 瀹氭椂浠诲姟 (1 鏂囦欢)
鈹?  鈹?  鈹溾攢鈹€ service/             # 涓氬姟閫昏緫灞?(11 鏂囦欢)
鈹?  鈹?  鈹斺攢鈹€ util/                # 鏉冮檺宸ュ叿 (2 鏂囦欢)
鈹?  鈹斺攢鈹€ resources/
鈹?      鈹溾攢鈹€ application.properties
鈹?      鈹溾攢鈹€ schema-dept-join.sql
鈹?      鈹斺攢鈹€ db/
鈹?          鈹溾攢鈹€ fix_p0_2_swap_image_description.sql
鈹?          鈹斺攢鈹€ fix_p0_3_backfill_scope.sql
鈹?鈹溾攢鈹€ src/test/                    # 鍗曞厓 + 闆嗘垚娴嬭瘯
鈹斺攢鈹€ build/                       # 缂栬瘧浜х墿 (鍚?build/libs/ClubManagement.war)
```

---

## 浜屻€佹瀯寤轰笌閰嶇疆

### 2.1 `build.gradle`
Gradle Groovy 鏋勫缓鑴氭湰銆傚叧閿緷璧栵細
- `spring-boot-starter-web` (Spring Boot 2.7.18, Java 11, WAR)
- `spring-boot-starter-jdbc` (JdbcTemplate)
- `mysql:mysql-connector-java:8.0.33`
- `org.mindrot:jbcrypt:0.4` (BCrypt 瀵嗙爜)
- `com.bucket4j:bucket4j-core:8.7.0` (浠ょ墝妗堕檺娴?
- `lombok`, `com.h2database:h2` (娴嬭瘯)
- **杈撳嚭**: `ClubManagement.war`

### 2.2 `src/main/resources/application.properties`
- 涓婁笅鏂囪矾寰? `/ClubManagement`
- MySQL: `jdbc:mysql://localhost:3306/club_management` (root/2467)
- HikariCP 杩炴帴姹?(max 10 / min 5)
- Jackson: `yyyy-MM-dd HH:mm:ss`, `Asia/Shanghai`, `non_null`
- Multipart: max 5MB / request 10MB
- QR HMAC 瀵嗛挜: `qr.hmac.secret` (64 hex chars)

### 2.3 `src/main/resources/db/*.sql`
| 鏂囦欢 | 鐢ㄩ€?|
|------|------|
| `schema-dept-join.sql` | 澧為噺 DDL 鈥?鍒涘缓 `dept_join_applications` 琛紙閮ㄩ棬绾ц仈绾虫柊鐢宠锛?|
| `fix_p0_2_swap_image_description.sql` | 淇 P0-2 鈥?浜嬪姟鍖栦氦鎹?`image_url` / `description`锛堝琚敊璇簰鎹級 |
| `fix_p0_3_backfill_scope.sql` | 淇 P0-3 鈥?浜嬪姟鍖栧洖濉?`scope` / `max_participants`锛圢ORMAL 鐢宠绾ц仈涓㈠け瀛楁锛?|

---

## 涓夈€佸簲鐢ㄥ叆鍙?
### 3.1 `ClubManagementApplication.java`
- **鍖?*: `org.example`
- **缁ф壙**: `SpringBootServletInitializer`
- **娉ㄨВ**: `@SpringBootApplication`, `@EnableScheduling`
- **鏂规硶**:
  - `protected SpringApplicationBuilder configure(SpringApplicationBuilder builder)` 鈥?澶栭儴 Tomcat 鍏ュ彛
  - `public static void main(String[] args)` 鈥?IDE / 鍛戒护琛屽叆鍙?
---

## 鍥涖€乣config/` 鈥?Spring 閰嶇疆

| 鏂囦欢 | 鐢ㄩ€?| 鍏抽敭鏂规硶 |
|------|------|----------|
| `CorsConfig.java` | CORS 璺ㄥ煙閰嶇疆 | 鍏佽鎵€鏈夋簮璁块棶 `/api/**`锛堝紑鍙戞湡锛?|
| `RateLimitInterceptor.java` | 浜岀淮鐮佺敓鎴愰檺娴侊紙Bucket4j锛?| 绀惧洟QR: 10娆?鍒? 娲诲姩QR: 30娆?鍒? 闀挎湡QR: 5娆?鍒?|
| `WebConfig.java` | Web MVC 娉ㄥ唽鎷︽埅鍣?| `AuthInterceptor` 鈫?`/api/**`锛堟帓闄?login/upload锛? `RateLimitInterceptor` 鈫?`/api/qrcode/**` |

---

## 浜斻€乣model/` 鈥?鍝嶅簲鍖呰

### `Result.java`
- **瀛楁**: `int code`, `String message`, `T data`
- **闈欐€佸伐鍘?*:
  - `success(T data) / success()`
  - `error(int code, String message)`
  - `paginate(List<T> list, long total, int page, int size)` 鈫?`Result<PageData<T>>`
- **鍐呴儴绫?*: `PageData<T>` (list, total, page, size)
- **鏂规硶**: `isSuccess()` 鈫?`code == 200`

---

## 鍏€乣exception/` 鈥?寮傚父浣撶郴

### `BusinessException.java`
- **缁ф壙**: `RuntimeException`
- **瀛楁**: `int code`, `String errorCode` (鍙€?
- **鏋勯€犲嚱鏁?*: 2 鍙?/ 3 鍙?- **宸ュ巶鏂规硶**: `notFound()` (404) / `unauthorized()` (401) / `forbidden(reason)` (403) / `badRequest(detail)` (400) / `alreadyExists()` (400)

### `ErrorCode.java`
閿欒鐮佸父閲忥紙final class锛夈€備緵鍓嶇 i18n 鏄犲皠銆傚垎绫伙細
- **璁よ瘉**: `INVALID_CREDENTIALS`, `ACCOUNT_DISABLED`
- **鐢ㄦ埛**: `USER_NOT_FOUND`
- **绀惧洟**: `CLUB_NOT_EXIST`, `CLUB_NAME_DUPLICATE`, `ALREADY_MEMBER`, `NOT_MEMBER`, `IS_LEADER`, `IS_DEPT_HEAD`
- **鐢宠**: `APPLICATION_NOT_FOUND`, `APPLICATION_ALREADY_PROCESSED`, `APPLICATION_TYPE_INVALID`
- **鏉冮檺**: `UNAUTHORIZED_OPERATION`
- **绛惧埌**: `INVALID_GESTURE`
- **涓婁紶**: `FILE_TOO_LARGE`, `UNSUPPORTED_FORMAT`, `UPLOAD_FAILED`

### `GlobalExceptionHandler.java`
- **娉ㄨВ**: `@RestControllerAdvice`
- **澶勭悊**: `BusinessException` 鈫?鑷畾涔?code; `MethodArgumentNotValidException` 鈫?400; `IllegalArgumentException` 鈫?400; `MaxUploadSizeExceededException` 鈫?400 `[FILE_TOO_LARGE]`; 鍏滃簳 `Exception` 鈫?500 鑴辨晱

---

## 涓冦€乣interceptor/` 鈥?璁よ瘉鎷︽埅

### `AuthInterceptor.java`
- **缁ф壙**: `HandlerInterceptor`
- **琛屼负**:
  1. 瑙ｆ瀽 `Authorization: Bearer {token}` 澶?  2. 缂哄け/鏍煎紡閿?鈫?HTTP 401 + JSON
  3. Token 鏃犳晥/杩囨湡 鈫?HTTP 401
  4. 鏈夋晥 鈫?娉ㄥ叆 `request.setAttribute("userId", userId)` + `request.setAttribute("permMask", permMask)`
  5. 閫氳繃 `TokenRepository.findByToken()` + `UserRoleRepository.getEffectiveMask()` 鑾峰彇鏁版嵁

---

## 鍏€乣util/` 鈥?鏉冮檺宸ュ叿

### `Permission.java`
55 涓潈闄愪綅甯搁噺锛坆it 0~bit 54锛夛紝鍒嗙被锛?- **鍩虹 (0-3)**: `VIEW_CLUB_LIST`, `JOIN_CLUB`, `CREATE_CLUB`, `EDIT_SELF_PROFILE`
- **绀惧洟鎴愬憳 (4-5)**: `VIEW_CLUB_MEMBERS`, `VIEW_CLUB_INFO`
- **绀惧洟骞蹭簨 (6-7)**: `SUBMIT_ACTIVITY`, `VIEW_FINANCE`
- **绀惧洟鍓ぞ闀?(8-11)**: `MANAGE_MEMBER`, `APPROVE_JOIN`, `EDIT_CLUB_INFO`, `MANAGE_ACTIVITY`
- **绀惧洟绀鹃暱 (12-13)**: `TRANSFER_LEADER`, `DISSOLVE_CLUB`
- **绀剧璺ㄧぞ鍥㈠鏍?(14-17)**: `APPROVE_ACTIVITY`, `APPROVE_CLUB_CREATE`, `APPROVE_LEADER_CHG`, `SUPERVISE_FINANCE`
- **绀剧閮ㄩ暱 (18)**: `MANAGE_DEPT`
- **绀剧涓讳换绾?(19-22)**: `MANAGE_ALL_CLUBS`, `MANAGE_USERS`, `SYSTEM_CONFIG`, `MANAGE_SHEGUAN`
- **鍔ㄦ€?(23-26)**: `PUBLISH_FEED`, `PIN_FEED`, `DELETE_FEED`, `BOOKMARK_FEED`
- **閫氱敤 (27-30)**: `APPLY_LEADER`, `CHECK_IN`, `APPLY_DEPT`, `QUIT_CLUB`
- **绀惧洟璐㈠姟 (31-32)**: `EXPENSE_APPLY`, `EXPENSE_REIMBURSE`
- **绀剧璐㈠姟瀹℃牳 (33-34)**: `APPROVE_EXPENSE`, `APPROVE_REIMBURSE`
- **绀剧鍏朵粬 (35-37)**: `VIEW_ACTIVITY_REPORT`, `APPROVE_DEPT_LEADER`, `QUIT_DEPT`
- **涓汉淇℃伅 (38-42)**: `VIEW_MY_APPLICATIONS`, `VIEW_ACTIVITY_CALENDAR`, `VIEW_NOTIFICATIONS`, `VIEW_MY_ROLES`, `VIEW_MY_BOOKMARKS`
- **閮ㄩ棬涓撳睘 (43-54)**: `PUBLISH_ANNOUNCEMENT` ~ `VIEW_CLUB_STATS`

### `PermissionUtil.java`
- `static boolean hasPermission(long mask, int bit)` 鈥?`(mask & (1L << bit)) != 0`
- `static void requirePermission(long mask, int bit, String message)` 鈥?缂烘潈闄愭姏 403
- `static void requirePermission(long mask, int bit)` 鈥?榛樿娑堟伅
- `static long merge(long... masks)` 鈥?OR 鍚堝苟
- `static boolean isAdmin(long mask)` 鈥?bit 19/20/21 浠讳竴鍗崇鐞嗗憳

---

## 涔濄€乣dto/` 鈥?鏁版嵁浼犺緭瀵硅薄

### `dto/admin/` (3 鏂囦欢)
| 鏂囦欢 | 瀛楁 |
|------|------|
| `ActivityReport.java` | `totalCount`, `totalParticipants`, `totalBudget`, `clubCount`, `List<ClubActivities> clubs` |
| `ActivitySummary.java` | `activityId`, `name`, `startTime`, `participants`, `budget`, `reportStatus` |
| `ClubActivities.java` | `clubId`, `clubName`, `List<ActivitySummary> activities` |

### `dto/club/` (5 鏂囦欢)
| 鏂囦欢 | 瀛楁 |
|------|------|
| `ActivityItem.java` | 瀹屾暣娲诲姩瀛楁锛?9 椤瑰惈 scope/maxParticipants/needsAudit 绛?P0-3 鎵╁睍锛夛紝鎵€鏈?getter 鍔?`@JsonProperty("snake_case")` |
| `Club.java` | `clubId`, `clubName`, `clubType`, `description`, `leaderId`, `logoUrl`, `advisorName`, `advisorDept`, `memberCount`, `allocatedFund`, `createTime`, `status` |
| `ClubMember.java` | `userId`, `userName`, `avatarUrl`, `roleName`, `permMask`, `joinTime` |
| `FinanceOverview.java` | 鑱氬悎锛坆alance 鑷姩璁＄畻锛?|
| `FinanceRecord.java` | `recordId`, `clubId`, `recordType` (INCOME/EXPENSE/ALLOCATION), `amount`, `balanceBefore/After`, `description`, `createTime` |

---

## 鍗併€乣repository/` 鈥?鏁版嵁璁块棶灞?(13 鏂囦欢)

鎵€鏈?Repository 浣跨敤 `JdbcTemplate`锛堟棤 ORM锛夛紝鐩存帴鎵ц SQL銆?
### `ActivityRepository.java`
娲诲姩鏁版嵁璁块棶锛坄activities` 琛級銆?- `findById(String activityId) 鈫?ActivityItem`
- `insert(...)` 鈥?14 鍙傦紙绾ц仈鍒涘缓锛孭0-3 淇鍚?scope/maxParticipants/needsAudit锛?- `insertDirect(...)` 鈥?DAILY 鏃ュ父娲诲姩鐩存帴鍒涘缓
- `updateStatus(String, String)` 鈥?鐘舵€佹満
- `updateReport(...)` 鈥?鎻愪氦鎶ュ憡
- `markSupplementaryAudited(...)` 鈥?琛ヤ氦瀹℃牳鏍囪
- `markOngoing()` / `markFinished()` 鈥?瀹氭椂鍣ㄨ皟鐢?- `ACTIVITY_ROW_MAPPER` 鈥?鍏ㄩ儴瀛楁鏄犲皠

### `ActivityRegistrationRepository.java`
娲诲姩鎶ュ悕锛坄activity_registrations` 琛級銆?- `insert(registrationId, activityId, userId, remark)` 鈥?鎶ュ悕
- `findByActivityAndUser(activityId, userId) 鈫?Map`
- `existsByActivityAndUser(activityId, userId, status) 鈫?boolean`
- `countByActivity(activityId) 鈫?int` 鈥?褰撳墠鎶ュ悕鏁?- `findByActivity(activityId) / findByUser(userId) 鈫?List<Map>`
- `updateStatus(registrationId, status, cancelTime)`
- `markCheckedIn(activityId, userId)` 鈥?REGISTERED 鈫?CHECKED_IN

### `AdminRepository.java`
绠＄悊鍛樻暟鎹闂€?- `getDashboardStats() 鈫?Map` 鈥?鐢ㄦ埛鏁?绀惧洟鏁?寰呭鏁?- `findUsers(keyword, offset, size) / countUsers(keyword)` 鈥?鐢ㄦ埛鍒楄〃
- `updateUserRole(userId, roleName, permMask)` 鈥?淇敼鍏ㄥ眬瑙掕壊
- `updateUserStatus(userId, status)` 鈥?ACTIVE / DISABLED
- `getActivityReportAggregate(startDate, endDate) 鈫?Map` 鈥?鑱氬悎
- `getTotalParticipants(startDate, endDate) 鈫?int` 鈥?鍙備笌浜烘
- `getActivityReportList(startDate, endDate) 鈫?List<ClubActivities>` 鈥?鎸夌ぞ鍥㈠垎缁?
### `ApplicationRepository.java`
**鏈€澶嶆潅**銆傚鐞?5 寮犵敵璇疯〃鐨勮矾鐢憋紙鎸?applyId 鍓嶇紑锛夈€?- **璺敱**: `JC_/CC_/AA_/LA_/FA_/DJ_` 鈫?`join_club_applications` / `club_create_applications` / `activity_applications` / `leader_applications` / `fund_applications` / `dept_join_applications`
- `insertJoinClub/insertCreateClub/insertActivity/insertLeader/insertFund` 鈥?5 绉?INSERT
- `insertActivity(applyId, clubId, applicantId, name, type, scope, maxParticipants, needsAudit, ...)` 鈥?12 鍙傛墿灞曠増
- `findById(applyId) 鈫?Map` 鈥?鎸夊墠缂€鏌?- `updateStatus(applyId, status, auditorId, comment)` 鈥?閫氱敤 UPDATE
- `findByUserId(userId) 鈫?List<Map>` 鈥?UNION ALL 5 寮犺〃
- `findByTypeAndStatus(type, status) 鈫?List<Map>` 鈥?瀹℃牳鍒楄〃锛堟敮鎸?IN 瀛愬彞锛?- `findPendingAll() / findPendingByTypes(types) 鈫?List<Map>`
- `hasPendingJoinClub / hasPendingLeaderApply` 鈥?閲嶅鏍￠獙
- `updateTargetRole(applyId, targetRole)` 鈥?PROMOTION 鐩爣瑙掕壊
- `insertDeptJoin / approveDeptJoin / updateDeptJoin` 鈥?閮ㄩ棬绾ц仈
- `findPendingByDeptId / findAllPendingDept / findReviewedByDeptId / findAllReviewedDept` 鈥?閮ㄩ棬绾ц仈鐢宠

### `AuditLogRepository.java`
瀹¤鏃ュ織銆?- `insert(logId, userId, action, targetType, targetId, detail)` 鈥?鍐欐棩蹇?- `findAll(offset, size) / countAll()` 鈥?鍏ㄩ儴鍒嗛〉
- `findByUserId(userId, offset, size) / countByUserId(userId)` 鈥?鎸夌敤鎴?
### `CheckInRepository.java`
绛惧埌璁板綍锛坄activity_check_ins` 琛級銆?- `insert(checkInId, userId, activityId, sessionId?, checkMode)` 鈥?5 鍙傜増锛堝惈 sessionId锛?- `insert(checkInId, userId, activityId, checkMode)` 鈥?4 鍙傜増锛堟棫鐗堝厹搴曪級
- `exists(userId, activityId) 鈫?boolean`
- `findByUserId(userId, offset, size) / countByUserId(userId)` 鈥?绛惧埌鍘嗗彶
- `findBySessionId(sessionId) 鈫?List<Map>` 鈥?绛惧埌绐楀彛浜哄憳

### `CheckInSessionRepository.java`
绛惧埌绐楀彛锛坄check_in_sessions` 琛級銆?- `insert(sessionId, activityId, openTime, closeTime, deadlineMinutes, expiresAt, mode, gesture, qrContent, status, createdBy)`
- `findById(sessionId) / findByActivity(activityId) 鈫?List<Map>`
- `existsOpenSession(activityId) 鈫?boolean`
- `updateStatus(sessionId, status, closeTime)`
- `incrementRecordCount(sessionId)` 鈥?绛惧埌 +1
- `markExpired()` 鈥?瀹氭椂鍣ㄨ皟鐢?- `findCheckInActivities(userId) 鈫?List<Map>` 鈥?涓変紭鍏堢骇鎺掑簭锛堝凡鎶ュ悕 > 宸插姞鍏?> 鍏朵粬锛?
### `ClubRepository.java`
**鏈€涓板瘜鐨?Repository**銆傜ぞ鍥?鎴愬憳/娲诲姩/璐㈠姟/鏃堕棿绾裤€?- **RowMappers**: `CLUB_ROW_MAPPER`, `MEMBER_ROW_MAPPER`, `FINANCE_RECORD_ROW_MAPPER`, `ACTIVITY_ROW_MAPPER`
- `findList(keyword, type, offset, size) / countList(keyword, type)` 鈥?绀惧洟鍒楄〃
- `findById(clubId) / existsByName(name)`
- `findMembers(clubId) / findMembersByRole(clubId, List<roles>) / findMemberRole(clubId, userId)` 鈥?鎴愬憳
- `updateMemberRole(clubId, userId, newRole, newPermMask)` / `deleteMemberRole(...)` / `decrementMemberCount(...)`
- `findActivities(clubId, status)` 鈥?娲诲姩
- `getFinanceOverview(clubId)` 鈥?鑱氬悎
- `findTopByMemberCount(limit)` 鈥?鎺ㄨ崘
- `findFinanceRecords(clubId, type, offset, size) / countFinanceRecords(...)` 鈥?璐㈠姟娴佹按
- `findTimeline(clubId, offset, size) / countTimeline(clubId)` 鈥?绀惧洟鏃堕棿绾?- `incrementMemberCount(clubId)` 鈥?鍏ョぞ瀹℃牳閫氳繃
- `insert(...)` / `updateLeader(clubId, leaderId) / updateStatus(clubId, status)`
- `addAllocatedFund(clubId, amount)` 鈥?缁忚垂鎷ㄤ粯
- `findJoinClubApplications(clubId, status) / findLeaderApplications(clubId, status)` 鈥?鐢宠

### `DeptRepository.java`
閮ㄩ棬鏁版嵁璁块棶銆?- `findMembers(deptId) / updateMemberRole(userId, deptId, roleName, permMask) / removeMember(userId, deptId)`
- `getFinanceOverview() 鈫?Map` 鈥?寰呭閲戦 / 鏈湀澶勭悊
- `findFinanceRecords(type, offset, size) / countFinanceRecords(type)`
- `findDeptName(deptId) / findAll() 鈫?List<Map>`

### `FeedRepository.java`
**鍔ㄦ€佹暟鎹闂?*銆傛牳蹇? 鍙鎬ц繃婊わ紙PUBLIC/CLUB_SCOPE/DEPT_SCOPE/ROLE_SCOPE锛夈€?- `FEED_ROW_MAPPER` 鈥?鍚?`isLiked, isBookmarked, publisherName, scopeName`
- `findFeeds(userId, type, scope, scopeId, keyword, page, size) 鈫?List<Map>` 鈥?鏍稿績鏌ヨ锛堝姩鎬?SQL 鎷兼帴鍙鎬э級
- `countFeeds(userId, ...)` / `findById(feedId) / findByIdWithVisibility(feedId, userId)`
- `findUserClubIds(userId) / hasDeptRole(userId) / findUserRoleNames(userId)` 鈥?鍙鎬т笂涓嬫枃
- `insertFeed(feedId, publisherId, scopeType, scopeId, feedType, title, content, imageUrl, visibility, targetScope, targetId)`
- `updateLikeCount(feedId, delta) / incrementCommentCount(feedId) / decrementCommentCount(feedId) / softDelete(feedId)`
- `insertLike / deleteLike / isLiked` 鈥?鐐硅禐
- `findComments(feedId) / insertComment / findCommentById / deleteComment` 鈥?璇勮
- `isBookmarked(userId, feedId) / findFilters(userId) 鈫?Map` 鈥?filters
- `findBanners() 鈫?List<Map>` 鈥?杞挱鍥?- `findNotifications(userId) 鈫?List<Map>`

### `FinanceRepository.java`
璐㈠姟娴佹按銆俇UID 鐢熸垚 `FR_` 鍓嶇紑銆?- `insert(clubId, applyId, recordType, amount, description)` 鈥?鎻掑叆娴佹按

### `NotificationRepository.java`
閫氱煡銆?- `insert(notificationId, userId, type, title, description, refType, refId)`
- `findByUserId(userId) / markAsRead(notificationId) / markAllAsRead(userId)`

### `TokenRepository.java`
Token 鎸佷箙鍖栵紙UUID锛? 澶?TTL锛夈€?- `createToken(userId) 鈫?String` (UUID)
- `findByToken(token) 鈫?String` (userId 鎴?null)
- `deleteToken(token) / deleteAllByUserId(userId)`

### `UserRepository.java`
鐢ㄦ埛鏁版嵁璁块棶锛堟渶骞挎硾锛夈€?- `findByUserId(userId) 鈫?Map` (鍚瘑鐮?
- `exists(userId) / findUserInfo(userId) / findPassword(userId)`
- `findUserClubs(userId, minRole) 鈫?List<Map>` (minRole 杩囨护)
- `findPromotableClubs(userId) / findClubApplicationStatus(userId, clubId) / isClubLeader(userId, clubId)`
- `deleteClubMembership(...) / deleteClubMembershipIfNotLeader(...)` 鈥?鍘熷瓙鍒犻櫎
- `decrementClubMemberCount(clubId)`
- `deleteDeptMembership(...) / deleteDeptMembershipIfNotHead(...)` 鈥?鍘熷瓙鍒犻櫎
- `isDeptHead(userId, deptId) / findUserDept(userId) / findUserDepts(userId, minRole)`
- `findBookmarks(userId, type, offset, size) / countBookmarks(userId, type)`
- `insertBookmark / deleteBookmark / deleteBookmarks(userId, List<feedIds>)`
- `findUserActivities(userId, monthStart, monthEnd) / findCheckInHistory(userId, offset, size) / countCheckInHistory(userId)`
- `updateUser(userId, Map<field, value>)` 鈥?鍔ㄦ€?SQL

### `UserRoleRepository.java`
**鏈€鍏抽敭鐨?RBAC 浠撳簱**銆?- **鍐呴儴绫?*: `UserRoleInfo` (id, userId, scopeType, scopeId, roleName, permMask)
- `findPermMasksByUserId(userId) / findByUserId(userId) / getEffectiveMask(userId)` 鈥?**OR 鍚堝苟澶?scope 鎺╃爜**
- `insert(userId, scopeType, scopeId, roleName, permMask) / updateRoleAndMask(...) / deleteByScope(...) / delete(...) / findRole(...) / exists(...) / findDeptByUserId(userId)`
- `existsByUserAndScope(userId, scopeType, scopeId)` 鈥?鐢ㄤ簬 scope 鏍￠獙
- `findUsersWithPermission(permissionBit) 鈫?List<userId>` 鈥?鏉冮檺鍙嶆煡
- `findClubRoleName(userId, scopeType, scopeId) 鈫?String` 鈥?瑙掕壊鍚嶆煡璇紙鍓嶇 `user_club_role` 瀛楁鏉ユ簮锛?
---

## 鍗佷竴銆乣service/` 鈥?涓氬姟閫昏緫灞?(11 鏂囦欢)

### `ActivityService.java`
**娲诲姩涓氬姟鏍稿績**銆?- `String createDirect(clubId, req, userId, permMask)` 鈥?DAILY 鏃ュ父娲诲姩鐩存帴鍒涘缓
- `Map getDetail(activityId, userId, permMask)` 鈥?娲诲姩璇︽儏锛堝惈 `currentUserStatus`: `is_member`, `is_registered`, `can_check_in`, `user_club_role`锛?- `void updateStatus(activityId, newStatus, userId, permMask)` 鈥?鐘舵€佹満
- `String submitSupplementaryAudit(activityId, userId, permMask)` 鈥?DAILY 琛ヤ氦瀹℃牳
- `void submitReport(activityId, summary, reportUrl, userId, permMask)` 鈥?鎻愪氦鎶ュ憡

### `ActivityRegistrationService.java`
- `String register(activityId, remark, userId, permMask)` 鈥?scope=REGISTERED 鎵嶅厑璁?- `void cancelRegistration(activityId, userId, permMask)`
- `List<Map> getRegistrations(activityId, permMask)` 鈥?鎶ュ悕鍚嶅崟

### `AdminService.java`
绠＄悊鍛樹笟鍔°€?- `Map getDashboard()` 鈥?缁熻
- `PageData<Map> listUsers(keyword, page, size, permMask)` (闇€ MANAGE_USERS)
- `void updateUserRole(userId, roleName, permMask)` 鈥?鍐?perm_mask
- `void updateUserStatus(userId, status, permMask)` 鈥?ACTIVE / DISABLED
- `PageData<Club> listAllClubs(keyword, type, status, page, size, permMask)` (闇€ MANAGE_ALL_CLUBS)
- `void updateClubStatus(clubId, status, permMask)`
- `List<Map> listApplications(type, status, permMask)`
- `ActivityReport getActivityReport(startDate, endDate, permMask)` 鈥?娲诲姩鎶ュ憡姹囨€?- `PageData<Map> getAuditLogs(userId, scope, page, size, permMask)` (闇€ SYSTEM_CONFIG)
- 绉佹湁 `computeGlobalMask(roleName)` 鈥?TEACHER mask 鍖呭惈 bit 27 (APPLY_LEADER)

### `ApplicationService.java`
**鍏ㄧ郴缁熸渶澶嶆潅鐨勪笟鍔?*銆傚鐞?12 绉嶇敵璇风被鍨嬨€?- **甯搁噺鎺╃爜**: `MEMBER_MASK`, `OFFICER_MASK`, `VICE_PRESIDENT_MASK`, `PRESIDENT_MASK`, `DEPT_MEMBER_MASK`
- `Map submit(req, userId, permMask)` 鈥?12 绉嶇被鍨嬪鐞?
  - `JOIN_CLUB` (鍏ョぞ)
  - `CREATE_CLUB` (鍒涘缓绀惧洟)
  - `ACTIVITY` (娲诲姩鐢宠)
  - `LEADER_CHANGE` (杞璐熻矗浜?
  - `PROMOTION` (鏅嬪崌)
  - `APPLY_LEADER` (鐢宠璐熻矗浜?
  - `DISSOLVE_CLUB` (瑙ｆ暎)
  - `FUND_EXPENSE` (缁忚垂鐢宠)
  - `FUND_REIMBURSE` (缁忚垂鎶ラ攢)
  - `APPLY_DEPT` (鐢宠鍏ラ儴) 鈫?handleApplyDept
  - `QUIT_CLUB` (閫€绀? 鈫?handleQuitClub (绀鹃暱涓嶈兘閫€)
  - `QUIT_DEPT` (閫€閮? 鈫?handleQuitDept
- `Map audit(applyId, status, comment, auditorId, permMask)` 鈥?瀹℃牳 + 绾ц仈
- `private void cascadeApprove(app)` 鈥?9 绉嶇骇鑱旓紙INSERT user_roles, INSERT clubs, INSERT finance_records 绛夛級
- `Map auditDeptJoin(applyId, status, comment, userId, permMask)` 鈥?閮ㄩ棬绾ц仈瀹℃牳
- `List<Map> getMyApplications(userId)` 鈥?鍏ㄩ儴鐢宠锛圲NION ALL锛?- `List<Map> getPending(userId, permMask)` 鈥?寰呭鐢宠锛堟寜鏉冮檺浣嶈矾鐢憋級
- `List<Map> getDeptPending/getDeptReviewed(userId, permMask)` 鈥?閮ㄩ棬绾ц仈
- 绉佹湁宸ュ叿: `generateApplyId(type)`, `required(map, key)`, `parseBigDecimal(val)`, `getMaskForRole(roleName)`, `toTimestamp(value)`

### `AuthService.java`
- `Map<String,String> login(studentId, password)` 鈥?BCrypt 鏍￠獙
- `void logout(token)`
- `String validateToken(token)` 鈥?缁?Interceptor 鐢?
### `CheckInService.java`
**绛惧埌涓氬姟**銆?- `Map checkIn(userId, sessionId, activityId, gesture, permMask)` 鈥?sessionId 浼樺厛锛屾椿鍔ㄦ湡闂存牎楠岋紝scope 鏍￠獙
- `PageData<Map> getHistory(userId, page, size, permMask)` 鈥?绛惧埌鍘嗗彶
- 绉佹湁: `validateActivityPeriod(activity)`, `validateScope(userId, activity)`, `convertToLocalDateTime(value)` (鍏煎澶氱 Spring JDBC 绫诲瀷)

### `CheckInSessionService.java`
- **甯搁噺**: `ALLOWED_DEADLINES = {3, 5, 10, 15, 30}` 鍒嗛挓
- `String openSession(activityId, req, userId, permMask)` 鈥?鐢熸垚 `CIS_` 鍓嶇紑 sessionId
- `void closeSession(sessionId, userId, permMask)`
- `List<Map> getSessionsByActivity(activityId, permMask)`
- `Map getSessionQR(sessionId, permMask)` 鈥?鐢熸垚 QR 鍐呭
- `List<Map> getSessionRecords(sessionId, permMask)` 鈥?绛惧埌鍚嶅崟

### `ClubService.java`
- `PageData<Club> listClubs(keyword, type, page, size, permMask)` (闇€ VIEW_CLUB_LIST)
- `Club getDetail(clubId, permMask)` (闇€ VIEW_CLUB_INFO)
- `boolean checkName(name, permMask)` (闇€ CREATE_CLUB)
- `List<ClubMember> getMembers(clubId, role, permMask)`
- `void updateMemberRole(clubId, userId, newRole, permMask)` (闇€ MANAGE_MEMBER)
- `void removeMember(clubId, userId, permMask)` 鈥?绀鹃暱涓嶅彲绉婚櫎
- `List<ActivityItem> getActivities(clubId, status, permMask)` (闇€ MANAGE_ACTIVITY)
- `FinanceOverview getFinanceOverview(clubId, permMask)` (闇€ VIEW_FINANCE)
- `PageData<FinanceRecord> getFinanceRecords(clubId, type, page, size, permMask)` (闇€ VIEW_FINANCE)
- `List<Club> recommend(permMask)` 鈥?鎸夋垚鍛樻暟闄嶅簭鍓?6
- `List<Map> getJoinClubApplications(clubId, status, permMask)` (闇€ APPROVE_JOIN)
- `List<Map> getLeaderApplications(clubId, status, permMask)` (闇€ APPROVE_LEADER_CHG)
- `List<Map> getTimeline(clubId, page, size, permMask) / int countTimeline(clubId, permMask)` (闇€ VIEW_CLUB_INFO)
- 绉佹湁 `getDefaultMaskForRole(roleName)` 鈥?杩斿洖 baseBits + 瑙掕壊鐗瑰寲浣?
### `DeptService.java`
- `List<Map> getMembers(deptId, permMask)` (闇€ VIEW_DEPT_MEMBERS)
- `void updateMemberRole(deptId, userId, roleName, permMask)` (闇€ MANAGE_DEPT_MEMBERS)
- `void removeMember(deptId, userId, permMask)` (闇€ MANAGE_DEPT_MEMBERS + MANAGE_DEPT)
- `List<Map> listAll()`
- `Map getFinanceOverview(permMask)` (闇€ VIEW_DEPT_FINANCE)
- `PageData<Map> getFinanceRecords(type, page, size, permMask)` (闇€ VIEW_DEPT_FINANCE)
- 绉佹湁: `validateRoleHierarchy(targetRole, permMask)` 鈥?DEPT_HEAD 浠呬富浠诲彲璁剧疆; `computeDeptRoleMask(roleName)`

### `FeedService.java`
**鍔ㄦ€佹湇鍔?*銆傚彲瑙佹€ф牎楠屾槸鏍稿績銆?- `Map publish(publisherId, scopeType, scopeId, feedType, title, content, imageUrl, visibility, targetScope, targetId, permMask)` (闇€ PUBLISH_FEED)
- `List<Map> getFeeds(userId, type, scope, scopeId, keyword, page, size, permMask)` (闇€ VIEW_NOTIFICATIONS)
- `int countFeeds(userId, ...)`
- `Map getFeedDetail(feedId, userId, permMask)` 鈥?鍚?comments + bookmark/like
- `Map addComment(feedId, userId, content)` 鈥?鍚彲瑙佹€ц繃婊?- `void deleteComment(commentId, userId)` 鈥?浠呬綔鑰?- `Map getFilters(userId, permMask)` 鈥?types/scopes/clubs
- `List<Map> getBanners(permMask) / getNotifications(userId, permMask)`
- `void like(userId, feedId, permMask) / unlike(userId, feedId, permMask)`
- 绉佹湁: `validateVisibility(userId, visibility, scopeId, targetId)`, `generateFeedId()`

### `QRCodeService.java`
- **瀵嗛挜**: `${qr.hmac.secret}` (HMAC-SHA256)
- `String generateContent(school, type, name, id, expiresAt)` 鈥?鐢熸垚 `SCHOOL:xxx|TYPE:xxx|NAME:xxx|ID:xxx|EXP:xxx|SIG:xxx`
- `boolean verify(qrContent)` 鈥?楠岃瘉绛惧悕 + 杩囨湡
- `String parseField(payload, key)` 鈥?pipe-delimited 瀛楁鎻愬彇

### `UploadService.java`
- **閰嶇疆**: `MAX_FILE_SIZE = 5MB`, `UPLOAD_ROOT = /opt/tomcat/webapps/ClubManagement/uploads`, `BASE_URL = http://47.86.24.119:8080/ClubManagement`
- **鐧藉悕鍗?*: jpg/jpeg/png/webp
- `String uploadFile(file)` 鈥?璺緞 `uploads/yyyy/MM/{uuid}.{ext}`
- 绉佹湁: `extractExtension(filename)`, `validateMagicNumber(in)` (12 瀛楄妭澶存牎楠?

### `UserService.java`
16 涓鐐圭殑涓氬姟灞傘€?- `Map getUserIdentity(userId, permMask)` (闇€ VIEW_MY_ROLES) 鈥?杩斿洖 global/clubs/depts
- `Map getUserInfo(userId, permMask)` (闇€ VIEW_MY_ROLES)
- `Map updateUserInfo(userId, body, permMask)` (闇€ VIEW_MY_ROLES) 鈥?鍚瘑鐮佷慨鏀癸紙鏃у瘑鐮佹牎楠岋級
- `List<Map> getUserClubs(userId, minRole, permMask)` (闇€ VIEW_CLUB_LIST)
- `List<Map> getPromotableClubs(userId, permMask)` (闇€ VIEW_MY_ROLES)
- `Map getClubStatus(userId, clubId, permMask)` 鈥?isMember/hasApplied/applicationStatus
- `void quitClub(userId, clubId, permMask)` 鈥?鍘熷瓙鍒犻櫎锛堢ぞ闀夸笉鍙€€锛?- `void quitDept(userId, deptId, permMask)` 鈥?鍘熷瓙鍒犻櫎锛堥儴闀夸笉鍙€€锛?- `void switchActiveScope(userId, scopeType, scopeId, permMask)` 鈥?楠岃瘉浣滅敤鍩?- `Map getUserDept(userId, permMask) / List<Map> getUserDepts(userId, minRole, permMask)`
- `PageData<Map> getBookmarks(userId, type, page, size, permMask)` (闇€ VIEW_MY_BOOKMARKS)
- `void addBookmark / removeBookmark / batchRemoveBookmarks`
- `List<Map> getUserActivities(userId, month, permMask)` (闇€ VIEW_NOTIFICATIONS) 鈥?鏈堝巻鏁版嵁
- `PageData<Map> getCheckInHistory(userId, page, size, permMask)` (闇€ CHECK_IN)
- 绉佹湁: `getNextRole(currentRole)`, `toStringOrNull(obj)`

---

## 鍗佷簩銆乣scheduler/` 鈥?瀹氭椂浠诲姟

### `ActivityStatusScheduler.java`
- **棰戠巼**: `@Scheduled(initialDelay = 10_000, fixedRate = 60_000)` 鈥?姣?60 绉?- **浠诲姟**:
  1. `ActivityRepository.markOngoing()` 鈥?UPCOMING 鈫?ONGOING
  2. `ActivityRepository.markFinished()` 鈥?鈫?FINISHED
  3. `CheckInSessionRepository.markExpired()` 鈥?OPEN 鈫?EXPIRED

---

## 鍗佷笁銆乣controller/` 鈥?REST 绔偣 (14 鏂囦欢)

| Controller | 涓昏绔偣 (HTTP 鏂规硶 + 璺緞) | 鏉冮檺 |
|------------|------------------------------|------|
| `AuthController` | POST /api/auth/login, POST /api/auth/logout | 鏃?|
| `UserController` | GET /api/user/roles, GET /api/user/info, PUT /api/user/info, GET /api/user/clubs, GET /api/user/promotable-clubs, GET /api/user/clubs/application-status, POST /api/user/clubs/quit, POST /api/user/depts/quit, GET /api/user/depts, GET /api/user/bookmarks, POST /api/user/bookmarks, DELETE /api/user/bookmarks, POST /api/user/bookmarks/batch-delete, GET /api/user/activities, GET /api/user/check-in-history, POST /api/auth/reset-password | VIEW_MY_ROLES / VIEW_CLUB_LIST / VIEW_MY_BOOKMARKS / CHECK_IN |
| `ClubController` | GET /api/clubs, GET /api/clubs/{id}, GET /api/clubs/{id}/members, GET /api/clubs/{id}/members/candidates, PUT /api/clubs/{id}/members/{userId}/role, DELETE /api/clubs/{id}/members/{userId}, GET /api/clubs/{id}/activities, GET /api/clubs/{id}/finance/overview, GET /api/clubs/{id}/finance/records, GET /api/clubs/{id}/timeline, GET /api/clubs/{id}/applications/join, GET /api/clubs/{id}/applications/leader, POST /api/clubs/check-name, GET /api/clubs/recommend | VIEW_CLUB_LIST / VIEW_CLUB_INFO / MANAGE_MEMBER / MANAGE_ACTIVITY / VIEW_FINANCE / APPROVE_JOIN / APPROVE_LEADER_CHG / CREATE_CLUB |
| `ApplicationController` | GET /api/applications/my, GET /api/applications/pending, GET /api/applications/dept-pending, GET /api/applications/dept-reviewed, GET /api/applications/{id}, POST /api/applications (12 绉嶇被鍨?, PUT /api/applications/{id}/audit, PUT /api/applications/dept/{id}/audit | VIEW_MY_APPLICATIONS / MANAGE_ALL_CLUBS / MANAGE_DEPT / etc. |
| `ActivityController` | 14 涓鐐? POST /api/clubs/{id}/activities (DAILY), GET /api/clubs/{id}/applications/activity, GET /api/activities/{id}, PUT /api/activities/{id}/status, POST /api/activities/{id}/check-in/sessions, PUT /api/check-in/sessions/{id}/close, GET /api/activities/{id}/check-in/sessions, GET /api/check-in/sessions/{id}/records, POST /api/activities/{id}/submit-audit, PUT /api/activities/{id}/report, POST /api/activities/{id}/register, DELETE /api/activities/{id}/register, GET /api/activities/{id}/registrations, GET /api/qrcode/activity-session/{id} | MANAGE_ACTIVITY / MANAGE_ALL_CLUBS / CHECK_IN / etc. |
| `CheckInController` | POST /api/check-in, GET /api/user/check-in-select | CHECK_IN |
| `DeptController` | GET /api/depts, GET /api/depts/{id}/members, PUT /api/depts/{id}/members/{userId}/role, DELETE /api/depts/{id}/members/{userId}, GET /api/depts/finance/overview, GET /api/depts/finance/records | VIEW_DEPT_MEMBERS / MANAGE_DEPT_MEMBERS / MANAGE_DEPT / VIEW_DEPT_FINANCE |
| `FeedController` | POST /api/feeds, GET /api/feeds, GET /api/feeds/filters, GET /api/feeds/{id}, GET /api/feeds/{id}/comments, POST /api/feeds/{id}/comments, DELETE /api/feeds/comments/{id}, POST /api/feeds/{id}/like, DELETE /api/feeds/{id}/like | PUBLISH_FEED / VIEW_NOTIFICATIONS / MANAGE_ALL_CLUBS |
| `BannerController` | GET /api/banners | VIEW_NOTIFICATIONS |
| `NotificationController` | GET /api/notifications, PUT /api/notifications/{id}/read, PUT /api/notifications/read-all | VIEW_NOTIFICATIONS |
| `QRCodeController` | GET /api/qrcode/club/{id}?hours=6, GET /api/qrcode/activity-session/{id} | (鍙?RateLimitInterceptor 闄愭祦) |
| `UploadController` | POST /api/upload (multipart) | 鏃?|
| `ChatroomController` | (鍗犱綅) | 鈥?|
| `AdminController` | GET /api/admin/dashboard, GET /api/admin/users, PUT /api/admin/users/{id}/role, PUT /api/admin/users/{id}/status, GET /api/admin/clubs, PUT /api/admin/clubs/{id}/status, GET /api/admin/applications, GET /api/admin/activities/report, GET /api/admin/audit-logs | MANAGE_USERS / MANAGE_ALL_CLUBS / SYSTEM_CONFIG |

---

## 鍗佸洓銆乣src/test/` 鈥?娴嬭瘯 (10 鏂囦欢)

### 娴嬭瘯绫?| 鏂囦欢 | 绫诲瀷 | 璇存槑 |
|------|------|------|
| `GenerateHash.java` | 宸ュ叿 | 鐢熸垚 BCrypt 鍝堝笇锛堝瘑鐮?`Abc-123456`锛?|
| `BusinessExceptionTest.java` | 鍗曞厓 | 瑕嗙洊 BusinessException 鏋勯€犲嚱鏁?宸ュ巶鏂规硶 |
| `ResultTest.java` | 鍗曞厓 | 楠岃瘉 `success`, `error`, `paginate` 宸ュ巶鏂规硶 |
| `PermissionUtilTest.java` | 鍗曞厓 | 楠岃瘉 `hasPermission`, `requirePermission`, `merge`, `isAdmin` |
| `AuthIntegrationTest.java` | 闆嗘垚 | `MockMvc` 娴嬭瘯鐧诲綍/Token 缂哄け鍦烘櫙 (A1-A4) |
| `PermissionIntegrationTest.java` | 闆嗘垚 | 楠岃瘉 8 涓笉鍚岃鑹茬殑鏉冮檺闅旂 (B1-B8) |
| `ClubListIntegrationTest.java` | 闆嗘垚 | 绀惧洟鍒楄〃鎼滅储/鍒嗛〉 (E1-E3) |
| `ClubApplicationsTest.java` | 闆嗘垚 | 绀鹃暱鏌ョ湅鍏ョぞ鐢宠 (F1) |
| `FeedIntegrationTest.java` | 闆嗘垚 | 鍔ㄦ€佸彲瑙佹€ц繃婊?(D1-D4) |
| `CascadeIntegrationTest.java` | 闆嗘垚 | 瀹℃牳绾ц仈璺緞 (C1-C5) |
| `CheckInTest.java` | 闆嗘垚 | 绛惧埌鍔熻兘 (G1-G2) |
| `AuditLogsTest.java` | 闆嗘垚 | 绠＄悊鍛樻煡璇㈠璁℃棩蹇?(H1) |

### 娴嬭瘯璧勬簮
- `application.properties` 鈥?H2 鍐呭瓨鏁版嵁搴撻厤缃?- `schema.sql` 鈥?娴嬭瘯鐢?DDL锛?3 寮犺〃锛?- `data.sql` 鈥?娴嬭瘯绉嶅瓙鏁版嵁锛?0 绀惧洟, 4 鐢ㄦ埛, 6 鍔ㄦ€? 2 娲诲姩锛?
---

## 鍗佷簲銆佸叧閿笟鍔¤鍒欓€熸煡

| 瑙勫垯 | 瀹炵幇浣嶇疆 |
|------|----------|
| Token 7 澶╄繃鏈?| `TokenRepository.createToken()` + `AuthManager.isTokenExpired()` |
| BCrypt 瀵嗙爜 | `UserRepository.findPassword()` + `AuthService.login()` |
| 绀惧洟涓嶈兘閲嶅鍚?| `ClubRepository.existsByName()` + `ClubService.checkName()` |
| 绀鹃暱涓嶅彲閫€ | `UserRepository.deleteClubMembershipIfNotLeader()` (鍘熷瓙 SQL) |
| 绀鹃暱涓嶅彲琚Щ闄?| `ClubService.removeMember()` 妫€鏌?|
| 閮ㄩ棬绾虫柊绾ц仈 | `ApplicationService.auditDeptJoin()` + `cascadingApplyApprove` |
| 娲诲姩 scope 鏍￠獙 | `CheckInService.validateScope()` (ALL/CLUB_MEMBERS/REGISTERED) |
| 绛惧埌 QR 绛惧悕楠岃瘉 | `QRCodeService.verify()` + 鍓嶇 `QrPayloadUtil.parse()` |
| 閮ㄩ棬/绀惧洟 鐘舵€佸垏鎹?| `AdminService.updateClubStatus()` / `UserRepository.updateUserStatus()` |
| OR-merge 澶?scope 鏉冮檺 | `UserRoleRepository.getEffectiveMask()` (鍚堝苟 GLOBAL+CLUB+DEPT) |

---

## 鍗佸叚銆侀儴缃?
### 鏈湴鏋勫缓
```bash
cd ClubManagement
./gradlew war -x test
# 杈撳嚭: build/libs/ClubManagement.war
```

### 閮ㄧ讲鍒版湇鍔″櫒
```bash
scp build/libs/ClubManagement.war anicomig@47.86.24.119:/home/anicomig/
ssh anicomig@47.86.24.119
echo '2467' | sudo -S sh -c 'rm -rf /opt/tomcat/webapps/ClubManagement && cp /home/anicomig/ClubManagement.war /opt/tomcat/webapps/ && systemctl restart tomcat'
```

### 娴嬭瘯鐧诲綍
```bash
curl -X POST http://47.86.24.119:8080/ClubManagement/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"studentId":"20230001","password":"Abc-123456"}'
```

---

## 鍗佷竷銆佸彉鏇村巻鍙?(v1.0)

| 鏃ユ湡 | 鍐呭 | Commit |
|------|------|--------|
| 2026-06-13 | 娲诲姩绯荤粺 v1.0 閲嶆瀯锛?5 涓鐐癸級 | `c2cbd02` |
| 2026-06-14 | P0-1: 鍚庣鍝嶅簲瀛楁缁熶竴 snake_case | `ca7a2d3` |
| 2026-06-14 | P0-3: scope/maxParticipants 绾ц仈涓㈠け淇 | `989137f` |
| 2026-06-15 | 閮ㄩ棬鎴愬憳琛ㄩ噸鏋?+ scope 鎵╁睍 | `2ef8045` |
| 2026-06-15 | OFFICER_MASK 琛ュ叏 bit 11 | `338fe67` |
| 2026-06-15 | 娲诲姩鎶ュ憡姹囨€婚噸鍐?(DTO + 鑱氬悎 + 鍒嗙粍) | `9f8efec` |
