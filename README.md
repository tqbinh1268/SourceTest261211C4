# Library Mini — Assignment Chuẩn Môn SOF309 (Kiểm thử nâng cao cùng AI)

## 1. Quy định làm bài
- **Tuyệt đối không chỉnh sửa** bất kỳ file nào trong `src/main/` (kể cả khi phát hiện bug — hãy giữ nguyên để chứng minh Test Case của bạn bắt được lỗi theo đúng `BUSINESS_RULES.md`).
- Sinh viên chỉ viết code kiểm thử trong `src/test/java/com/demo/`, cấu hình `testng.xml`, `.github/workflows/` và hoàn thiện `testcase.md`, `AI_EVIDENCE.md`.

## 2. Chạy ứng dụng
```bash
mvn compile exec:java
```
Truy cập: `http://localhost:8080/login`
- Tài khoản ADMIN: `admin` / `Admin123`
- Tài khoản USER: `student` / `Student123`
- Tài khoản bị khóa: `locked` / `Locked123`

## 3. Chạy các bộ kiểm thử
```bash
# 1. JUnit 5 (mặc định)
mvn test

# 2. TestNG (theo testng.xml)
mvn test -Ptestng

# 3. TestNG lọc group smoke
mvn test -Ptestng -Dgroups=smoke

# 4. Selenium E2E (cần AppServer đang chạy hoặc tự khởi động trong @BeforeSuite/@BeforeAll)
mvn test -Pselenium
```

## 4. Yêu cầu & Định lượng tối thiểu (Y1–Y6)
- **Tổng Test Case (`testcase.md`):** ≥ **28 TC** (JUnit ≥ 12, TestNG ≥ 8 có ≥ 3 `smoke`, Selenium POM ≥ 8).
- **CI/CD (Y5):** GitHub Actions chạy `push`/`pull_request`, chạy `smoke` và upload Artifacts (Surefire/TestNG/Extent Report, Screenshot).
- **Minh chứng AI (`AI_EVIDENCE.md`):** Test Plan ngắn gọn (Y2) + Nhật ký 5 giai đoạn sử dụng AI (Y6).
