# 鍓嶇鏂囨。 (Frontend Documentation)

> **椤圭洰**: 涓婃捣鐢靛姏澶у鏍″洯绀惧洟绠＄悊绯荤粺
> **妯″潡**: `CommunityCenter/`
> **鎶€鏈爤**: Android (Java 11) + Gradle Kotlin DSL + minSdk 29 / targetSdk 36
> **渚濊禆**: OkHttp 4.12 + Gson 2.11 + Material 1.12 + ZXing 3.5.4
> **杈撳嚭**: `app/build/outputs/apk/debug/app-debug.apk`

---

## 涓€銆侀」鐩粨鏋勬瑙?
```
CommunityCenter/
鈹溾攢鈹€ build.gradle.kts              # 鏍规瀯寤洪厤缃?(4 琛?
鈹溾攢鈹€ settings.gradle.kts           # 椤圭洰鍚?+ include(":app")
鈹溾攢鈹€ gradle/                       # Gradle Wrapper
鈹?  鈹斺攢鈹€ libs.versions.toml        # 鎵€鏈変緷璧栫増鏈?鈹溾攢鈹€ gradlew / gradlew.bat         # Gradle 鍛戒护
鈹?鈹斺攢鈹€ app/
    鈹溾攢鈹€ build.gradle.kts          # 搴旂敤妯″潡鏋勫缓閰嶇疆
    鈹溾攢鈹€ proguard-rules.pro
    鈹?    鈹斺攢鈹€ src/main/
        鈹溾攢鈹€ AndroidManifest.xml   # 50+ Activity 娉ㄥ唽
        鈹?        鈹溾攢鈹€ java/com/example/communitycenter/
        鈹?  鈹溾攢鈹€ MainActivity.java              # 搴旂敤涓诲叆鍙?(4 Tab)
        鈹?  鈹溾攢鈹€ LoginActivity.java             # 鐧诲綍 + 鍚姩灞?        鈹?  鈹溾攢鈹€ ProfileActivity.java            # 涓汉璧勬枡缂栬緫
        鈹?  鈹溾攢鈹€ ForgotPasswordActivity.java    # 蹇樿瀵嗙爜
        鈹?  鈹?        鈹?  鈹溾攢鈹€ bean/                          # 27 涓暟鎹ā鍨?        鈹?  鈹溾攢鈹€ util/                          # 6 涓伐鍏风被
        鈹?  鈹斺攢鈹€ ui/                            # 鍏ㄩ儴 UI 缁勪欢
        鈹?      鈹溾攢鈹€ (椤跺眰 Fragment)             # 4 涓?        鈹?      鈹溾攢鈹€ adapter/                    # 12 涓?RecyclerView 閫傞厤鍣?        鈹?      鈹溾攢鈹€ club/                       # 15 涓ぞ鍥?Activity
        鈹?      鈹溾攢鈹€ club/activity/              # 6 涓椿鍔ㄧ敓鍛藉懆鏈?Activity
        鈹?      鈹溾攢鈹€ dept/                       # 11 涓儴闂?Activity
        鈹?      鈹溾攢鈹€ dynamic/                    # 3 涓姩鎬佸瓙椤?        鈹?      鈹溾攢鈹€ my/                         # 3 涓垜鐨勫瓙椤?        鈹?      鈹溾攢鈹€ personal/                   # 3 涓釜浜烘湇鍔?        鈹?      鈹溾攢鈹€ settings/                   # 4 涓缃瓙椤?        鈹?      鈹溾攢鈹€ util/                       # 1 涓?UI 宸ュ叿
        鈹?      鈹斺攢鈹€ view/                       # 1 涓嚜瀹氫箟瑙嗗浘
        鈹?        鈹斺攢鈹€ res/
            鈹溾攢鈹€ layout/                         # ~110 涓?XML 甯冨眬
            鈹溾攢鈹€ drawable/                       # 鐭㈤噺鍥炬爣 + 褰㈢姸
            鈹溾攢鈹€ values/                         # strings/colors/themes
            鈹溾攢鈹€ menu/                          # 搴曢儴瀵艰埅
            鈹溾攢鈹€ mipmap-*/                       # 鍥炬爣
            鈹溾攢鈹€ xml/                            # backup_rules/data_extraction_rules/file_paths
            鈹斺攢鈹€ color/                          # 棰滆壊閫夋嫨鍣?```

---

## 浜屻€佹瀯寤轰笌閰嶇疆

### 2.1 `build.gradle.kts` (鏍?
4 琛岄厤缃€俙alias(libs.plugins.android.application) apply false`

### 2.2 `settings.gradle.kts`
- 椤圭洰鍚? "Community Center"
- `include(":app")`

### 2.3 `gradle/libs.versions.toml`
| 搴?| 鐗堟湰 |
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
- **鏉冮檺**: `INTERNET`, `CAMERA`
- **搴旂敤涓婚**: `Theme.CommunityCenter`
- **cleartext traffic**: true (鍏佽 HTTP)
- **娉ㄥ唽鐨?Activity**: 50+ 涓紙璇﹁鍚勫姛鑳藉潡锛?- **FileProvider**: `${applicationId}.fileprovider`

---

## 涓夈€侀《灞傛枃浠?
| 鏂囦欢 | 鐢ㄩ€?| 鍏抽敭鐐?|
|------|------|--------|
| `MainActivity.java` | 搴旂敤涓诲叆鍙?| 4 Tab Fragment + BottomNavigationView; ViewPager2 绂佺敤婊戝姩; `init()` HttpUtil 鍗曚緥; `loadDisplayCaches()` 缂撳瓨 clubs/depts |
| `LoginActivity.java` | 鐧诲綍椤?| `SplashScreen.installSplashScreen()`; 楠岃瘉鐮佺敓鎴愶紙浣嶅浘锛? `POST /api/auth/login`; 鎴愬姛璺?MainActivity |
| `ProfileActivity.java` | 涓汉璧勬枡缂栬緫 | `activity_profile` 甯冨眬; `GET/PUT /api/user/info`; 瀛楁: nickname, phone, email, password |
| `ForgotPasswordActivity.java` | 蹇樿瀵嗙爜 | `activity_forgot_password` 甯冨眬; `POST /api/auth/reset-password` |

---

## 鍥涖€乣bean/` 鈥?鏁版嵁妯″瀷 (27 涓枃浠?

| Bean | 鐢ㄩ€?| 鍏抽敭瀛楁 |
|------|------|----------|
| `ActivityDetail.java` | 娲诲姩璇︽儏 | activityId, clubId, activityName, type, scope, maxParticipants, status, registeredCount, reportUrl, summary + nested `CurrentUserStatus` (isMember, isRegistered, isCheckedIn, canCheckIn, **userClubRole**) |
| `ActivityReport.java` | 娲诲姩鎶ュ憡 | totalCount, totalParticipants, totalBudget, clubCount, List<ClubActivities> clubs |
| `ActivitySummary.java` | 娲诲姩鎽樿 | activityId, name, startTime, participants, budget, reportStatus, clubName |
| `AdminDashboard.java` | 绠＄悊鍛樹华琛ㄧ洏 | 鐢ㄦ埛/绀惧洟/娲诲姩缁熻 |
| `Application.java` | 鐢宠 DTO | applyId, type (12 绉?, status, title, target, time |
| `AuditItem.java` | 瀹¤椤?| type, status, title, applicantName, clubName, startTime, endTime, budget |
| `AuditRecord.java` | 瀹¤璁板綍 | logId, userId, action, targetType, targetId, detail, createTime |
| `Banner.java` | 杞挱鍥?| id, title, color, publisherName, feedId |
| `BookmarkedFeed.java` | 鏀惰棌鐨勫姩鎬?| feedId, title, content, publishTime, scopeName |
| `CalendarDay.java` | 鏃ュ巻鏃?| date, dayOfMonth, List<CalendarActivity> activities; nested `CalendarActivity` (id, name, club, time, location, isCheckedIn) |
| `CheckInSession.java` | 绛惧埌绐楀彛 | sessionId, activityId, mode (QR/GESTURE), gesture, qrContent, status, deadlineMinutes, recordCount |
| `Club.java` | 绀惧洟 | clubId, clubName, clubType, memberCount, leaderId, **roleName** (鐢ㄦ埛鍦ㄨ绀惧洟鐨勮鑹? |
| `ClubActivities.java` | 绀惧洟娲诲姩鍒楄〃 | clubId, clubName, List<ActivitySummary> |
| `ClubActivity.java` | 娲诲姩鏉＄洰 | **P0-4 淇**: 鍏ㄩ儴 `@SerializedName("snake_case")` 鏄犲皠 (activity_id, activity_name, start_time 绛? |
| `Comment.java` | 璇勮 | commentId, feedId, userId, userName, content, createTime |
| `Department.java` | 閮ㄩ棬 | deptId, deptName, roleName (鐢ㄦ埛鍦ㄨ閮ㄩ棬鐨勮鑹? |
| `DeptMember.java` | 閮ㄩ棬鎴愬憳 | userId, userName, **roleName** (DIRECTOR/HEAD/VICE_HEAD/MEMBER), phone, email, joinTime |
| `FeedDetail.java` | 鍔ㄦ€佽鎯?| + List<Comment> comments, isLiked, isBookmarked |
| `FeedItem.java` | 鍔ㄦ€佹潯鐩?| id, content, likeCount, commentCount, isLiked, isBookmarked, type, scopeName, imageUrls |
| `Member.java` | 鎴愬憳 | userId, userName, roleName (PRESIDENT/VP/OFFICER/MEMBER), joinTime, phone, email |
| `NotificationItem.java` | 閫氱煡椤?| id, type, title, description, isRead, refType, refId, createTime |
| `Registration.java` | 鎶ュ悕 | registrationId, userId, userName, status, remark |
| `Result.java` | 缁熶竴鍝嶅簲 | code, message, data (涓庡悗绔?`Result` 瀵瑰簲) |
| `UserClub.java` | 鐢ㄦ埛绀惧洟 | clubId, clubName, roleName, joinTime, memberCount |
| `UserDept.java` | 鐢ㄦ埛閮ㄩ棬 | deptId, deptName, roleName, joinTime |
| `UserIdentity.java` | 鐢ㄦ埛韬唤 | global (GlobalIdentity), clubs (List<ClubIdentity>), depts (List<DeptIdentity>) 鈥?**鍚?roleName 瀛楁** |
| `UserManagedClub.java` | 鐢ㄦ埛绠＄悊鐨勭ぞ鍥?| clubId, clubName, clubType, **roleName**, memberCount (ServiceFragment 鐢? |

---

## 浜斻€乣util/` 鈥?宸ュ叿绫?(6 涓?

| 鏂囦欢 | 鐢ㄩ€?| 鍏抽敭鏂规硶/瀛楁 |
|------|------|----------------|
| `HttpUtil.java` | OkHttp 鍗曚緥 HTTP 瀹㈡埛绔?| `BASE_URL = http://YOUR_SERVER_IP:8080/ClubManagement`; `getInstance()` / `init(Context)`; `get/post/put/getWithAuth/postWithAuth/putWithAuth/deleteWithAuth`; 401 澶勭悊 鈫?璺?LoginActivity; `parseResult<T>(json, type)` Gson 瑙ｆ瀽 |
| `AuthManager.java` | 鐧诲綍鐘舵€佺鐞?| SharedPreferences `login_prefs`; `getToken/getUserId/getUserName/isLoggedIn/saveLogin`; `isTokenExpired()` 7澶?TTL; `clearLogin()` 鐧诲嚭 |
| `DisplayTranslator.java` | 鑻辨枃鈫掍腑鏂囩炕璇?+ 鍔ㄦ€佺紦瀛?| **闈欐€佹槧灏?*: ROLE (STUDENT/PRESIDENT/...), SCOPE, DEPT, CLUB_TYPE, USER_TYPE, FEED_TYPE, FEED_TYPE_COLOR, STATUS; **2D 鏁扮粍**: `ACTIVITY_STATUS = {{"UPCOMING","寰呭紑濮?},...}` 绛? **鍔ㄦ€佺紦瀛?*: `cacheClubs(Map)/cacheDeptNames(Map)/cacheColleges(Map)/cacheMajors(Map)`; 鏂规硶: `translateActivityStatus/type/scope/scopeWithCount`, `translateRole/Scope/ClubType/UserType/FeedType/Status/Dept`, `getFeedTypeColor(type)`, `translate(token)` 缁熶竴鍏ュ彛 |
| `ErrorHandler.java` | 缁熶竴閿欒澶勭悊 + 鑷畾涔?Toast | `handleNetworkError/handleBusinessError/handleResult/showToast`; 浣跨敤 `toast_custom.xml` 鑷畾涔夊竷灞€ |
| `HmacUtil.java` | HMAC-SHA256 宸ュ叿 | `hmacSha256(data, key) 鈫?Base64`; `parseField(payload, key)` pipe-delimited 鎻愬彇 |
| `QrPayloadUtil.java` | 瑙ｆ瀽鍚庣 QR 鍐呭 | 鍐呴儴绫?`Payload` (school, type, name, id, expiresAt, signature); `parse(content) 鈫?Payload?`; `extractActivityId(content)` |
| `QRCodeUtil.java` | ZXing 浜岀淮鐮佺敓鎴?| `generate(content, size) 鈫?Bitmap` (UTF-8, 閿欒绾犳 M) |

---

## 鍏€乣ui/` 鈥?椤跺眰 Fragment (4 涓?

| Fragment | 甯冨眬 | API | 鍏抽敭鏂规硶 |
|----------|------|-----|----------|
| `MyFragment.java` | `fragment_my` | `GET /api/user/clubs`, `GET /api/notifications` | QuickActions GridView (4鍒?; 閫氱煡妯垪琛? 鎴戠殑绀惧洟鍒楄〃; QR 鎵弿缁撴灉澶勭悊 |
| `DynamicFragment.java` | `fragment_dynamic` | `GET /api/feeds`, `GET /api/feeds/filters` | Banner ViewPager2 (3绉掕疆杞?; 妯悜 Filter Tab; Feed RecyclerView; SwipeRefreshLayout; 鎼滅储璺宠浆; FAB 鍙戝竷; `loadBanners/Feeds/Filters/applyFilter/formatRelativeTime` |
| `ServiceFragment.java` | `fragment_service` | `GET /api/user/clubs`, `GET /api/user/depts`, `GET /api/user/roles` | 涓夋寮忔湇鍔＄綉鏍? 瑙掕壊杩囨护 `getServicesForRole(roleName)`; 閮ㄩ棬閫夋嫨鍣? 绀惧洟閫夋嫨鍣?(PopupWindow); **娲诲姩鎶ュ憡鎸夐挳浠?TEACHER/DIRECTOR 鍙敤** |
| `SettingsFragment.java` | `fragment_settings` | `GET /api/user/info`, `GET /api/user/roles` | 涓汉璧勬枡澶? 涓婚鍒囨崲 (Material 鑺墖); 鐗堟湰鍙?5娆＄偣鍑昏繘鍏ュ紑鍙戞ā寮? 澶村儚/鑳屾櫙鍥鹃€夋嫨; 缂撳瓨 (`settings_profile_cache`) |

| 鍏朵粬椤跺眰 | 鐢ㄩ€?|
|----------|------|
| `QRScannerActivity.java` | 鍏ㄥ睆 QR 鎵弿 (ZXing `ScanContract`); 鍥炶皟 `setResult(EXTRA_RESULT)` |
| `FilterReorderDialog.java` | 鍔ㄦ€?Tab 鎷栨嫿閲嶆帓寮圭獥; `ItemTouchHelper` + `startDrag` |
| `ProfileDetailDialog.java` | 涓汉璧勬枡璇︽儏寮圭獥 |
| `util/ConfirmDialogHelper.java` | 閫氱敤纭瀵硅瘽妗?(DialogFragment); 鏍峰紡: MINIMAL / WARNING |

---

## 涓冦€乣ui/adapter/` 鈥?RecyclerView 閫傞厤鍣?(12 涓?

| 閫傞厤鍣?| 鐢ㄩ€?| 鍏宠仈甯冨眬 |
|--------|------|----------|
| `ApplicationAdapter.java` | 鐢宠鍗＄墖鍒楄〃 | `item_application_card.xml` |
| `BannerAdapter.java` | 杞挱鍥?ViewPager2 | `item_banner.xml` |
| `CalendarAdapter.java` | 鏃ュ巻缃戞牸 | `item_calendar_day.xml` |
| `ClubAdapter.java` | 绀惧洟鍗＄墖 | `item_club_card.xml` |
| `ClubSelectorAdapter.java` | 绀惧洟閫夋嫨寮圭獥 | `item_club_selector.xml` |
| `CommentAdapter.java` | 璇勮鍒楄〃 | `item_comment.xml` |
| `FeedAdapter.java` | 鍔ㄦ€佹祦鍗＄墖锛堝惈鐐硅禐/璇勮/鏀惰棌锛?| `item_feed_card.xml` |
| `NotificationAdapter.java` | 閫氱煡妯垪琛?| `item_notification_card.xml` |
| `QuickActionAdapter.java` | "鎴戠殑" 蹇嵎鎿嶄綔 (4 榛樿 + 21 鍙€? | `item_quick_action.xml` |
| `QuickActionSelectAdapter.java` | 蹇嵎鎿嶄綔閫夋嫨寮圭獥 | `item_quick_action_selectable.xml` |
| `RecommendAdapter.java` | 鎺ㄨ崘鍒楄〃 | `item_recommend_icon.xml` |
| `ServiceGridAdapter.java` | 鏈嶅姟缃戞牸锛?*甯?enabled 鐏版樉鏈哄埗**锛?| `item_service_icon.xml` |

---

## 鍏€乣ui/club/` 鈥?绀惧洟鐩稿叧 Activity (15 涓?

| Activity | 鐢ㄩ€?| 甯冨眬 | 鍏抽敭 API/琛屼负 |
|----------|------|------|---------------|
| `ActivityApplyActivity.java` | 娲诲姩鐢宠 (NORMAL 璧板鏍? | `activity_activity_apply` | 3姝ヨ〃鍗曞悜瀵? scope RadioGroup; maxParticipants; DAILY 鐩存帴鍒涘缓 |
| `ActivityCenterActivity.java` | 娲诲姩涓績 (DAILY/NORMAL 鍒楄〃) | `activity_activity_center` | Chip 鐘舵€佺瓫閫? 绀鹃暱绠＄悊 |
| `ApplyLeaderActivity.java` | 鐢宠璐熻矗浜?| `activity_apply_leader` | 鐜颁换绀鹃暱纭; 鐢宠鐞嗙敱 |
| `AuditDetailActivity.java` | 鐢宠璇︽儏/瀹℃牳 | `activity_audit_detail` | 鏃堕棿娈垫樉绀? 閫氳繃/椹冲洖鎸夐挳 |
| `ClubDetailActivity.java` | 绀惧洟璇︽儏 (3 Tab) | `activity_club_detail` | 鑺卞悕鍐?鍔ㄦ€?娲诲姩; QR 寮圭獥; 绠＄悊妯″紡 (鏆傚仠/鎭㈠/瑙ｆ暎) |
| `ClubDismissActivity.java` | 绀惧洟瑙ｆ暎鐢宠 | `activity_club_dismiss` | 浜屾纭 |
| `ClubFeedActivity.java` | 绀惧洟鍔ㄦ€佸垪琛?| `activity_club_feed` | FAB 鍙戝竷 |
| `ClubListActivity.java` | 绀惧洟鍒楄〃 | `activity_club_list` | 鎼滅储 + 绫诲瀷杩囨护; QR 鎵爜 |
| `CreateClubActivity.java` | 鍒涘缓绀惧洟鐢宠 | `activity_create_club` | 鍚嶇О楠岃瘉 |
| `LeaderChangeActivity.java` | 璐熻矗浜哄彉鏇?| `activity_leader_change` | 閫夋嫨鏂板€欓€変汉 |
| `MemberDetailActivity.java` | 鎴愬憳璇︽儏 | `activity_member_detail` | 鏄剧ず鏄电О/濮撳悕/瀛﹀彿/韬唤/鎵嬫満/閭/鍔犲叆鏃堕棿; **闀挎寜澶嶅埗**; 杈為€€鎸夐挳 |
| `MemberManageActivity.java` | 绀惧憳绠＄悊 | `activity_member_manage` | 鎼滅储+鎸夎鑹茶繃婊? 璺宠浆 MemberDetailActivity |
| `PublishFeedActivity.java` | 鍙戝竷鍔ㄦ€?| `activity_publish_feed` | OrgBottomSheet 閫夋嫨 Club/Dept |
| `QuitClubActivity.java` | 閫€绀?| `activity_quit_club` | 閫€绀惧師鍥?|
| `RecruitReviewActivity.java` | 绾虫柊瀹℃牳 | `activity_recruit_review` | 寰呭鏍?宸插畬鎴?Tab |

---

## 涔濄€乣ui/club/activity/` 鈥?娲诲姩鐢熷懡鍛ㄦ湡 (v1.0 2026-06-13 閲嶆瀯, 6 涓?

| Activity | 鐢ㄩ€?| 甯冨眬 | 鍏抽敭 API/琛屼负 |
|----------|------|------|---------------|
| `ActivityDetailActivity.java` | 娲诲姩璇︽儏 (鏂? | `activity_activity_detail` | 灏侀潰/鏍囬/鏃堕棿/鍦扮偣/鑼冨洿/棰勭畻; 5涓潯浠舵寜閽? **搴曢儴 3 鎸夐挳鍔?isManagerOrAbove() 鏉冮檺妫€鏌?* |
| `CheckInManageActivity.java` | 绛惧埌绠＄悊 | `activity_check_in_manage` | 鍒楄〃+寮€鍚鍒? QR 鏄剧ず; 绛惧埌鍚嶅崟; 鍏抽棴绐楀彛 |
| `OpenCheckInSessionActivity.java` | 寮€鍚鍒扮獥鍙?| `activity_open_check_in_session` | QR/GESTURE 妯″紡; 5绉嶆椂闀?(3/5/10/15/30 鍒嗛挓); 300脳300 PatternLockView |
| `CheckInSessionQrActivity.java` | 绛惧埌绐楀彛 QR 鏄剧ず | `activity_check_in_session_qr` | 280脳280 QR; CountDownTimer; <30绉掑彉绾?|
| `CheckInSessionRecordsActivity.java` | 绛惧埌璁板綍 | `activity_check_in_session_records` | 绛惧埌浜哄憳鍒楄〃 |
| `ActivityReportSubmitActivity.java` | 鎻愪氦娲诲姩鎶ュ憡 | `activity_report_submit` | 鎬荤粨 + 闄勪欢 URL; "Submit Report" 鈫?"鎻愪氦鎶ュ憡" |

---

## 鍗併€乣ui/dept/` 鈥?閮ㄩ棬鐩稿叧 Activity (11 涓?

| Activity | 鐢ㄩ€?| 甯冨眬 | 鍏抽敭 API/琛屼负 |
|----------|------|------|---------------|
| `ActivityReportActivity.java` | 娲诲姩鎶ュ憡姹囨€?(涓讳换/鏁欏笀) | `activity_report` | 4缁熻鍗＄墖; 鎸夌ぞ鍥㈠垎缁? 鏃堕棿绛涢€?(1/3/6鏈?鑷畾涔?; 鐘舵€佸渾瑙?chip |
| `AuditListActivity.java` | 瀹℃牳鍒楄〃 (鎸?type 杩囨护) | `activity_audit_list` | 5绫诲瀷 Tab; 鐘舵€佽繃婊?|
| `ClubManageActivity.java` | 绀惧洟绠＄悊 (绀剧) | `activity_club_manage` | 鏆傚仠/鎭㈠/瑙ｆ暎 |
| `DeptApplyDialog.java` | 閮ㄩ棬鐢宠寮圭獥 | `dialog_dept_apply` | 绾ц仈澶氶€?(1涓?澶氬) |
| `DeptAuditDetailActivity.java` | 閮ㄩ棬瀹℃牳璇︽儏 | `activity_dept_audit_detail` | 澶氶儴闂ㄥ鎵? 鑷姩绾ц仈 |
| `DeptInfo.java` | 閮ㄩ棬淇℃伅 bean | 鈥?| (鏁版嵁妯″瀷) |
| `DeptListActivity.java` | 閮ㄩ棬鍒楄〃 | `activity_dept_list` | 5閮ㄩ棬鍗＄墖 |
| `DeptMemberDetailActivity.java` | 閮ㄩ棬鎴愬憳璇︽儏 | `activity_dept_member_detail` | 鏄剧ず閮ㄩ棬淇℃伅; 杈為€€閮ㄥ憳鎸夐挳 |
| `DeptRecruitReviewActivity.java` | 閮ㄩ棬绾虫柊瀹℃牳 | `activity_dept_recruit_review` | 寰呭/宸插 Tab; PendingFragment/ReviewedFragment |
| `MemberManageActivity.java` | 閮ㄥ憳绠＄悊 | `activity_member_manage_dept` | 閮ㄩ棬鎴愬憳鍒楄〃; 璺宠浆 DeptMemberDetailActivity |
| `QuitDeptActivity.java` | 閫€閮?| `activity_quit_dept` | 閫€閮ㄧ敵璇?|

---

## 鍗佷竴銆乣ui/dynamic/` 鈥?鍔ㄦ€佸瓙椤?(3 涓?

| Activity | 鐢ㄩ€?| 甯冨眬 | 鍏抽敭 API/琛屼负 |
|----------|------|------|---------------|
| `FeedDetailActivity.java` | 鍔ㄦ€佽鎯?| `activity_feed_detail` | 璇勮鍒楄〃; 璇勮杈撳叆妗嗚嚜鍔ㄨ仛鐒?|
| `FeedSearchActivity.java` | 鍔ㄦ€佹悳绱?| `activity_feed_search` | 鍏抽敭璇嶆悳绱?|
| `OrgBottomSheet.java` | 鍙戝竷缁勭粐閫夋嫨 (BottomSheet) | `bottom_sheet_org_selector` | 閫夋嫨 Club/Dept 鑼冨洿 |

---

## 鍗佷簩銆乣ui/my/` 鈥?鎴戠殑瀛愰〉 (3 涓?

| Activity | 鐢ㄩ€?| 甯冨眬 | 鍏抽敭 API/琛屼负 |
|----------|------|------|---------------|
| `QuickActionPickerActivity.java` | 蹇嵎鎿嶄綔閫夋嫨 | `activity_quick_action_picker` | 4 榛樿 + 21 鍙€? **淇濆瓨浠呭啓 addedIds** (榛樿濮嬬粓鏄剧ず) |
| `ViewMyApplicationsActivity.java` | 鎴戠殑鐢宠璁板綍 | `activity_view_my_applications` | 6 Tab (鍏ㄩ儴/鍏ョぞ/鏅嬪崌/鍒涘缓/閫€绀?娲诲姩) |
| `ViewMyCalendarActivity.java` | 娲诲姩鏃ュ巻 | `activity_view_my_calendar` | 鏈堝巻瑙嗗浘; 7鍒?GridLayoutManager; 褰撴棩閫変腑 |

---

## 鍗佷笁銆乣ui/personal/` 鈥?涓汉鏈嶅姟 (3 涓?

| Activity | 鐢ㄩ€?| 甯冨眬 | 鍏抽敭 API/琛屼负 |
|----------|------|------|---------------|
| `CheckInActivity.java` | 娲诲姩绛惧埌 (鎵爜 + 鎵嬪娍) | `activity_check_in` | Mode 鍒囨崲; 320脳320 PatternLockView; 绛惧埌鍘嗗彶 |
| `CheckInSelectActivity.java` | 閫夋嫨鍙鍒版椿鍔?| `activity_check_in_select` | 鍒楄〃 (鍚?scope/max_participants/expires_at 鍊掕鏃?; **鍊掕鏃?mm:ss 鍦嗚 chip** |
| `PromotionApplyActivity.java` | 鏅嬪崌鐢宠 | `activity_promotion_apply` | 骞蹭簨鈫掑壇绀鹃暱 |

---

## 鍗佸洓銆乣ui/settings/` 鈥?璁剧疆瀛愰〉 (4 涓?

| Activity/绫?| 鐢ㄩ€?| 甯冨眬 | 鍏抽敭琛屼负 |
|----------|------|------|----------|
| `BookmarkListActivity.java` | 鏀惰棌鍒楄〃 | `activity_bookmark_list` | 缃戞牸甯冨眬; 鎵归噺绠＄悊 |
| `EditFieldDialog.java` | 缂栬緫瀛楁瀵硅瘽妗?| `dialog_edit_field` | 鍗曞瓧娈电紪杈?(nickname/phone/email/password) |
| `IdentityAuthActivity.java` | 韬唤璁よ瘉 (寮€鍙戞ā寮? | `activity_identity_auth` | 15娆＄偣鍑昏繘鍏? 鏄剧ず GLOBAL+CLUB+DEPT 韬唤 |
| `SystemAdminActivity.java` | 绯荤粺绠＄悊 (寮€鍙戞ā寮? | `activity_system_admin` | 鐢ㄦ埛绠＄悊 (浠呯鐞嗗憳) |

---

## 鍗佷簲銆乣ui/view/` 鈥?鑷畾涔夎鍥?(1 涓?

| 瑙嗗浘 | 鐢ㄩ€?| 鍏抽敭鏂规硶 |
|------|------|----------|
| `PatternLockView.java` | 3脳3 鎵嬪娍閿?| onDraw 缁樺埗缃戞牸; onTouchEvent 鎹曡幏鎵嬪娍; `getPattern()` 杩斿洖 "1-3-5" 鏍煎紡 |

---

## 鍗佸叚銆佽祫婧愭枃浠?(`res/`)

### 16.1 甯冨眬 (`res/layout/` 鈥?~110 鏂囦欢)

**椤跺眰 Activity 甯冨眬 (~55 涓?**
| 鏂囦欢 | 鍏宠仈 Activity |
|------|---------------|
| `activity_activity_apply.xml` | ActivityApplyActivity |
| `activity_activity_center.xml` | ActivityCenterActivity |
| `activity_activity_detail.xml` | ActivityDetailActivity (鏂? |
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
| `activity_member_manage.xml` | MemberManageActivity (绀? |
| `activity_member_manage_dept.xml` | MemberManageActivity (閮? |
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

**Fragment 甯冨眬 (8 涓?**
| 鏂囦欢 | 鍏宠仈 Fragment |
|------|---------------|
| `fragment_club_activities.xml` | ClubDetailActivity (Tab) |
| `fragment_club_roster.xml` | ClubDetailActivity (Tab) |
| `fragment_club_timeline.xml` | ClubDetailActivity (Tab) |
| `fragment_dynamic.xml` | DynamicFragment |
| `fragment_list_tab.xml` | ViewMyApplicationsActivity (Tab) |
| `fragment_my.xml` | MyFragment |
| `fragment_service.xml` | ServiceFragment |
| `fragment_settings.xml` | SettingsFragment |

**瀵硅瘽妗嗗竷灞€ (21 涓?**
- `dialog_activity_detail.xml` - 娲诲姩璇︽儏寮圭獥
- `dialog_add_quick_action.xml` - 娣诲姞蹇嵎鎿嶄綔
- `dialog_application_detail.xml` - 鐢宠璇︽儏
- `dialog_audit_detail.xml` - 瀹℃牳璇︽儏
- `dialog_check_in_confirm.xml` - 绛惧埌纭
- `dialog_club_detail_admin.xml` - 绀惧洟绠＄悊璇︽儏
- `dialog_confirm_base.xml` - 纭寮圭獥鍩虹
- `dialog_dept_apply.xml` - 閮ㄩ棬鐢宠
- `dialog_edit_field.xml` - 缂栬緫瀛楁
- `dialog_edit_password.xml` - 淇敼瀵嗙爜
- `dialog_feed_detail.xml` - 鍔ㄦ€佽鎯?- `dialog_filter_reorder.xml` - 绛涢€夐噸鎺?- `dialog_join_apply.xml` - 鍏ョぞ鐢宠
- `dialog_notification_detail.xml` - 閫氱煡璇︽儏
- `dialog_profile_detail.xml` - 涓汉璧勬枡璇︽儏
- `dialog_qr_display.xml` - QR 鏄剧ず
- `dialog_qr_save.xml` - QR 淇濆瓨
- `dialog_quit_reason.xml` - 閫€绀惧師鍥?- `dialog_role_change.xml` - 瑙掕壊鍙樻洿
- `dialog_role_change_dept.xml` - 閮ㄩ棬瑙掕壊鍙樻洿
- `dialog_time_picker.xml` - 鏃堕棿閫夋嫨

**鍒楄〃椤瑰竷灞€ (36 涓?**
- `item_admin_card.xml` - 绠＄悊鍛樺崱鐗?- `item_application_card.xml` - 鐢宠鍗＄墖
- `item_banner.xml` - 杞挱鍥?- `item_bookmark_card.xml` - 鏀惰棌鍗＄墖
- `item_bookmark_filter_tab.xml` - 鏀惰棌绛涢€?Tab
- `item_calendar_activity.xml` - 鏃ュ巻娲诲姩
- `item_calendar_day.xml` - 鏃ュ巻鏃?- `item_check_in_card.xml` - 绛惧埌鍗＄墖 (閲嶈璁? 鍚嶇О/绀惧洟/鏃堕棿/鑼冨洿/鐘舵€?
- `item_check_in_history.xml` - 绛惧埌鍘嗗彶
- `item_club_admin_card.xml` - 绀惧洟绠＄悊鍗＄墖
- `item_club_card.xml` - 绀惧洟鍗＄墖
- `item_club_member.xml` - 绀惧洟鎴愬憳
- `item_club_selector.xml` - 绀惧洟閫夋嫨
- `item_comment.xml` - 璇勮
- `item_dept_card.xml` - 閮ㄩ棬鍗＄墖
- `item_dept_member_card.xml` - 閮ㄩ棬鎴愬憳鍗＄墖
- `item_dept_recruit_card.xml` - 閮ㄩ棬绾虫柊
- `item_feed_card.xml` - 鍔ㄦ€佸崱鐗?- `item_filter_chip.xml` - 绛涢€夎姱鐗?- `item_filter_reorder.xml` - 绛涢€夐噸鎺?- `item_identity_club_card.xml` - 韬唤绀惧洟鍗?- `item_identity_dept_card.xml` - 韬唤閮ㄩ棬鍗?- `item_member_card.xml` - 鎴愬憳鍗＄墖
- `item_notification_card.xml` - 閫氱煡鍗＄墖
- `item_org_option.xml` - 缁勭粐閫夐」
- `item_permission_row.xml` - 鏉冮檺琛?- `item_profile_field.xml` - 涓汉璧勬枡瀛楁
- `item_promotion_club_card.xml` - 鏅嬪崌绀惧洟鍗?- `item_quick_action.xml` - 蹇嵎鎿嶄綔
- `item_quick_action_selectable.xml` - 蹇嵎鎿嶄綔鍙€?- `item_quit_club_card.xml` - 閫€绀惧崱
- `item_recommend_icon.xml` - 鎺ㄨ崘鍥炬爣
- `item_recruit_card.xml` - 绾虫柊鍗?- `item_service_icon.xml` - 鏈嶅姟鍥炬爣 (**甯?enabled 鐏版樉**)
- `item_session_record.xml` - 绛惧埌璁板綍
- `item_timeline_entry.xml` - 鏃堕棿绾挎潯鐩?- `item_transfer_member.xml` - 杞鎴愬憳

**鍖呭惈甯冨眬 (2 涓?**
- `include_leader_transfer.xml` - 璐熻矗浜鸿浆璁╁彲澶嶇敤鍧?- `include_search_bar.xml` - 鎼滅储鏍忓彲澶嶇敤鍧?
**寮圭獥 (1 涓?**
- `popup_club_selector.xml` - 绀惧洟閫夋嫨寮圭獥

**鍏朵粬**
- `toast_custom.xml` - 鑷畾涔?Toast 甯冨眬 (搴旂敤鍥炬爣 + 鏂囧瓧)
- `view_bookmark_manage_bar.xml` - 鏀惰棌绠＄悊鏍?
### 16.2 Drawable (`res/drawable/`)
**褰㈢姸 (12 涓?**
- `banner_bg_rounded.xml` - 杞挱鍦嗚鑳屾櫙
- `bg_avatar_circle.xml` - 澶村儚鍦嗗湀
- `bg_chip_primary_container.xml` - 鑺墖瀹瑰櫒
- `bg_circle_primary_container.xml` - 鍦嗗舰瀹瑰櫒
- `bg_circle_toggle.xml` - 鍦嗗舰鍒囨崲
- `bg_confirm_dialog_card.xml` - 纭寮圭獥鍗＄墖
- `bg_confirm_dialog_risk.xml` - 椋庨櫓鎻愮ず鍗＄墖
- `bg_dashed_border.xml` - 铏氱嚎杈规
- `bg_drag_handle.xml` - 鎷栨嫿鎵嬫焺
- `bg_filter_reorder_card.xml` - 绛涢€夐噸鎺掑崱
- `bg_gradient_profile_header.xml` - 涓汉璧勬枡澶存笎鍙?- `bg_priority_badge.xml` - 浼樺厛绾у窘绔犲渾瑙?- `bg_role_badge_{blue,gray,green,red}.xml` - 瑙掕壊寰界珷 (4 鑹?
- `bg_rounded_{4,8,12,16,20,32}.xml` - 鍦嗚鐭╁舰 (6 灏哄)
- `bg_selected_circle.xml` - 閫変腑鍦嗗湀
- `bg_service_circle.xml` - 鏈嶅姟鍦嗗舰
- `bg_service_icon_box.xml` - 鏈嶅姟鍥炬爣鐩?- `bg_step_dot_{active,inactive}.xml` - 姝ラ鐐?(娲诲姩/闈炴椿鍔?
- `bg_today_circle.xml` - 浠婂ぉ鍦嗗湀
- `circle_indicator.xml` - 鍦嗙偣鎸囩ず鍣?- `emoji_avatar_bg.xml` - emoji 澶村儚鑳屾櫙
- `feed_type_tag_bg.xml` - 鍔ㄦ€佺被鍨嬫爣绛捐儗鏅?- `filter_chip_bg.xml` - 绛涢€夎姱鐗囪儗鏅?- `group_chat_section_bg.xml` - 缇よ亰鍖哄煙鑳屾櫙
- `ic_*.xml/png` - 鍥炬爣 (鐭㈤噺 + 浣嶅浘)
- `indicator_dot.xml` - 鎸囩ず鐐?- `search_bar_bg.xml` - 鎼滅储鏍忚儗鏅?- `tab_indicator_bg.xml` - Tab 鎸囩ず鍣ㄨ儗鏅?- `unread_badge_bg.xml` - 鏈寰界珷

**鍏抽敭鍥炬爣 (鐭㈤噺)**:
- `ic_schedule.xml` - 鏃ョ▼
- `ic_location.xml` - 浣嶇疆
- `ic_group.xml` - 缇ょ粍
- `ic_money.xml` - 缁忚垂
- `ic_qr_code.xml` - QR 鐮?- `ic_phone.xml` - 鐢佃瘽
- `ic_email.xml` - 閭欢
- `ic_service_*.xml` - 12 涓湇鍔″浘鏍?(Vector)
- `ic_launcher_logo.png` - 搴旂敤鍚姩鍣ㄥ浘鏍?(MCP 鐢熸垚)

### 16.3 Values (`res/values/`)
- `strings.xml` - 瀛楃涓茶祫婧?- `colors.xml` - 棰滆壊 (`light_primary=#FF1A56DB`, `dark_primary=#FF0D47A1`, `light_primary_light=#FFE8EEFF`)
- `themes.xml` - Material 3 涓婚 (`Theme.CommunityCenter`)
- `attrs.xml` - 鑷畾涔夊睘鎬?- `styles.xml` - 鏍峰紡

### 16.4 Values-Night (`res/values-night/`)
- `colors.xml` - 娣辫壊涓婚棰滆壊
- `themes.xml` - 娣辫壊涓婚

### 16.5 Menu (`res/menu/`)
- `bottom_nav_menu.xml` - 搴曢儴瀵艰埅 4 Tab

### 16.6 XML (`res/xml/`)
- `backup_rules.xml` - 澶囦唤瑙勫垯
- `data_extraction_rules.xml` - 鏁版嵁鎻愬彇瑙勫垯
- `file_paths.xml` - FileProvider 璺緞

### 16.7 Color (`res/color/`)
- `nav_item_selector.xml` - 搴曢儴瀵艰埅棰滆壊閫夋嫨鍣?- `radio_button_tint.xml` - 鍗曢€夋寜閽壊璋?
### 16.8 Mipmap (`res/mipmap-*/`)
鍚勫瘑搴﹀惎鍔ㄥ櫒鍥炬爣 (HDPI/MDPI/XHDPI/XXHDPI/XXXHDPI):
- `ic_launcher.webp` - 鍦嗚搴旂敤鍥炬爣
- `ic_launcher_round.webp` - 鍦嗗舰搴旂敤鍥炬爣

---

## 鍗佷竷銆佸叧閿笟鍔¤鍒欓€熸煡

| 瑙勫垯 | 瀹炵幇浣嶇疆 |
|------|----------|
| Token 401 澶勭悊 | `HttpUtil.onFailure()` 鈫?`handleUnauthorized()` 鈫?璺?LoginActivity |
| 瑙掕壊鏉冮檺鏄剧ず | `UserIdentity.getClubs().get(i).getRoleName()` / `getDepts()` |
| 娲诲姩璇︽儏鎸夐挳鏉冮檺 | `ActivityDetailActivity.isManagerOrAbove()` (OFFICER+) |
| 绛惧埌閫夋嫨鍊掕鏃?| `CheckInSelectActivity.CountdownTask` (Handler + WeakReference) |
| 鏃ユ湡閫夋嫨鍣?UTC | `MaterialDatePicker` 閰?`SimpleDateFormat.setTimeZone("UTC")` 閬垮厤鏃跺尯鍋忕Щ |
| 蹇嵎鎿嶄綔 4 榛樿 | `QuickActionAdapter.DEFAULT_ITEMS` 4 椤?+ `ALL_EXTRA_ACTIONS` 21 椤?(鍘?join_club) |
| 閮ㄩ棬閫夋嫨鍣ㄦ潈闄?| 瑙掕壊 `HEAD+` 鐪嬪叏閮?5 閮ㄩ棬, `MEMBER` 浠呯湅鑷繁 |
| 娲诲姩鎶ュ憡鏉冮檺 | ServiceFragment `setMgmtEnabled()` + `currentUserRoleName` (TEACHER/DIRECTOR) |
| 涓枃缈昏瘧 | `DisplayTranslator.translateActivityStatus/Type/Scope/Role` |
| 鏄剧ず缂撳瓨 | `MainActivity.loadDisplayCaches()` 鈫?`DisplayTranslator.cacheClubs/Depts/Colleges/Majors` |
| 澶村儚鍔犺浇 | `HttpUtil` + 澶村儚璺緞鎷兼帴 |
| 鏂囦欢涓婁紶 | `UploadService.uploadFile()` + `FileProvider` |

---

## 鍗佸叓銆佹瀯寤轰笌閮ㄧ讲

### 鏈湴鏋勫缓
```bash
cd CommunityCenter
./gradlew assembleDebug
# 杈撳嚭: app/build/outputs/apk/debug/app-debug.apk
```

### 瀹夎鍒版ā鎷熷櫒
```bash
# MuMu 妯℃嫙鍣?ADB
$adb = "<YOUR_ADB_PATH>/adb.exe"
& $adb -s 127.0.0.1:5555 install -r app/build/outputs/apk/debug/app-debug.apk
& $adb -s 127.0.0.1:5557 install -r app/build/outputs/apk/debug/app-debug.apk
& $adb -s 127.0.0.1:5559 install -r app/build/outputs/apk/debug/app-debug.apk
```

### 鍚姩搴旂敤
```bash
& $adb -s 127.0.0.1:5555 shell am start -n com.example.communitycenter/.LoginActivity
```

### 娴嬭瘯璐﹀彿
缁熶竴瀵嗙爜: `Abc-123456`锛岃瑙?[璐﹀彿鎬昏〃.md](../璐﹀彿鎬昏〃.md)

- 11110001 (绠＄悊鍛? 鈥?鍏ㄩ儴鏉冮檺
- 20230001 (寮犱笁) 鈥?涓讳换 + 璐㈠姟閮ㄩ暱 + 澶氱ぞ鍥㈢ぞ闀?- 20230004 (璧靛叚) 鈥?鎷変竵鑸炵ぞ绀鹃暱 + 澶栧閮ㄩ儴闀?
---

## 鍗佷節銆佸彉鏇村巻鍙?(v1.0)

| 鏃ユ湡 | 鍐呭 | Commit |
|------|------|--------|
| 2026-06-09 | 閮ㄩ棬绾ц仈鐢宠 + 绾虫柊瀹℃牳 + 韬唤/鏉冮檺灞曠ず | `1c87d4d` 绛?|
| 2026-06-12 | 绀惧洟璇︽儏 3 Tab + 鎺掑簭 + FAB + QR | `c561b37` 绛?|
| 2026-06-13 | P0-1: 鍚庣鍝嶅簲缁熶竴 snake_case + 鍓嶇 Bean 鍔?@SerializedName | `c2cbd02` |
| 2026-06-14 | 搴旂敤鍚姩鍣ㄥ浘鏍囨浛鎹?(MCP 鐢熸垚) | `icon-20260614` |
| 2026-06-14 | 鍚姩灞?(SplashScreen) + 鑷畾涔?Toast | `1e31877` 绛?|
| 2026-06-14 | 娲诲姩 Tab 鍗＄墖鎵?5 瀛楁 (鍚嶇О/鏃堕棿/鍦扮偣/鑼冨洿) | `84901be` |
| 2026-06-15 | 娲诲姩璇︽儏 3 鎸夐挳鍔?isManagerOrAbove() 鏉冮檺 | `dbba4e6` |
| 2026-06-15 | 绛惧埌閫夋嫨鍗＄墖閲嶆瀯 + 鐘舵€佸渾瑙?+ 鑷畾涔夋棩鏈?| `1e31877` |
| 2026-06-15 | 娲诲姩鎶ュ憡姹囨€?UI 淇 + 涓讳换鏉冮檺 | `1e31877` |
