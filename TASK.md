# Công việc triển khai

Cập nhật: 2026-10-13. Phạm vi trong [PLAN.md](PLAN.md). Kết quả build/acceptance Windows bên dưới
được ghi nhận cục bộ; giới hạn kiểm tra và lịch sử publication được tách riêng.

## ELK-74 — CLI cho agents trên Home33 (2026-12-03)

- [x] Hướng dẫn CLI dùng source `D:/doc-automation-suite` và venv hiện có; giữ dữ liệu workspace
      riêng.
- [x] `doctor` thấy LibreOffice/Pandoc; `list-templates` thấy 6 mẫu.
- [x] `--final` thiếu metadata/nội dung trả exit 1, không tạo file đích.
- [x] Workspace giả lập xuất DOCX 30.288 byte, PDF 138.789 byte/3 trang; exit 0, warnings rỗng,
      fields updated.
- [x] Đọc lại DOCX/PDF khớp Unicode, bảng và mã ELK-74; màu chữ DOCX khai báo `000000`.
- Bằng chứng tại `E:/AppData_Caches/Temp/elk74-doc-cli-rbu_97ie/`. Chỉ kiểm source CLI/nội dung;
  không thay core hay kết luận GUI/EXE và không nghiệm thu thể thức nghiệp vụ.

## Trạng thái delivery (2026-10-13)

GitHub `main` hiện ở `f13810fa5ca2d01154a910acef251c81d85621f2`; remote chỉ có nhánh `main`. PR #367
(`feat/report-authoring-upgrade`) đã merge ngày 2026-10-09 với merge commit
`4c78df058c46ae6005e1fd8302b2968c63d78bec`. CI run `37959971437` trên commit này: `ubuntu-latest`
SUCCESS; `windows-latest` FAILURE tại bước tests. Đây là baseline remote hiện có. Các test 108/114
và GUI/frozen checks trong phần lịch sử dưới đây là bằng chứng cục bộ, không phải kết quả CI.

Audit Nghị định 30 source commit `e494c33a5933ee9551248f237ef260ea95aae861` đã được merge giữ
ancestry vào candidate cục bộ `docs/nd30-audit`, dựa trên `main` hiện tại. Candidate chưa push;
Codex Control review và xử lý publication. Không có thay đổi source app.

## Bìa tiểu luận PTIT

- P01 DONE: Cover_Ptit.docx 101.107 byte, bảng 5 hàng/logo EMF; assessment v2 và Control review
  Hard. Bìa nguồn giữ nguyên hash.
- P02 DONE: mẫu nhóm/cá nhân, metadata qua Word runs, giữ lề/thụt dòng gốc; thiếu thông tin được
  cảnh báo trong nháp và chặn bản nộp; legacy giữ mẫu cũ.
- P03 DONE: 114 tests, 1 warning baseline, 11,49 giây trong bản sao
  doc-suite-ptit-r2-tests-\_ggxcfge; Ruff/lockfile/formatter đạt. Word/PDF 3 trang, chữ đen/TOC cập
  nhật; đã xem bìa/mục lục/nội dung và source GUI. Hồi quy từ chối bìa lệch thụt dòng, hướng dẫn nội
  bộ bị in, bìa trùng; mutation probes từ chối sai loại bìa/tác giả và thiếu logo.
- P04 DONE: EXE/ZIP 0.2.2 riêng; frozen CLI tạo/xuất nhóm/cá nhân, API xuất cá nhân và startup GUI
  từ cwd khác đạt. ZIP 633,316,772 byte, 20.854 mục (20.853 file kê trong manifest và manifest) khớp
  hash. Giữ bản 0.2.1 và bìa nguồn. Full frozen GUI input vẫn NOT_EVALUATED; lần thử trên candidate
  trước trả input chưa xác minh. Bằng chứng source GUI/frozen startup/CLI/API được ghi riêng.

GUI SHA-256: 94c06249520839540c2ccfd68729f916d3ab77e7d8e635db0c37b311cd70c9c4. ZIP SHA-256:
1a1cde987199d214e7f00698dc5f02c155482dbcbce934f1b6ce72b14b96c5f2. Bằng chứng:
artifacts/windows-acceptance/ptit-final-r2/source-verification.json, frozen-verification.json,
release-verification.json và ảnh bìa/form/mục lục. Review:
[PTIT covers](docs/reviews/2026-10-09-ptit-covers.md).

## Rà soát Nghị định 30/2020/NĐ-CP

Phạm vi người dùng xác nhận: văn bản hành chính. Source baseline:
`7b4b3d6e14c20a352d1a4c8e35868329cf95ed76` (0.2.1). Đây là rà soát, chưa sửa chức năng/mẫu.

| ID     | Công việc                                  | Trạng thái    | Bằng chứng                                                                                                                          |
| ------ | ------------------------------------------ | ------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| N30-01 | Đối chiếu nguồn chính thức/Phụ lục I-III   | DONE          | Checklist Điều 8-9, khổ/lề/font/đoạn/số trang và các thành phần thể thức; phân biệt phạm vi Phụ lục VI                              |
| N30-02 | Kiểm tra source, mẫu và GUI source         | DONE          | 61 file source/mẫu khớp hash bản sao; editor/form thật; metadata chưa bao phủ thành phần hành chính                                 |
| N30-03 | Xuất/đọc DOCX/PDF và thử đầu vào sai       | DONE          | 3 mẫu final thành công, warnings rỗng; mẫu Arial 10/lề 1 cm/dòng 2 vẫn được chấp nhận; PDF có số trang ở footer và font tiêu đề sai |
| N30-04 | Kiểm tra phần mềm hiện có                  | DONE          | 108 passed, 1 skipped, 1 warning trong bản sao; Ruff src/tests PASS; không coi test hiện có là nghiệm thu Nghị định 30              |
| N30-05 | Kiểm tra lại EXE và nghiệp vụ ký/phát hành | NOT_EVALUATED | Không có dist/EXE ở worktree hiện tại; GUI source được ghi riêng; nghiệp vụ ký số/phát hành/lưu trữ ngoài phạm vi trình soạn thảo   |

Kết luận tuân thủ thể thức hành chính: **FAIL**. Khổ/lề mặc định, định dạng lời văn và màu chữ đen:
PASS trên mẫu thử. Chi tiết phát hiện, hash, bản xuất và đề xuất xử lý:
[review Nghị định 30](docs/reviews/2026-10-09-nd30-compliance.md).

Bằng chứng cục bộ:
`C:/Users/Home33/AppData/Local/Temp/doc-suite-nd30-audit-g1nx50q9/audit-evidence`. Tại phiên rà soát
ngày 2026-10-09, các đề xuất khắc phục chưa triển khai và chưa commit/push/publish. Prettier review,
PLAN.md/TASK.md và `git diff --check` PASS; chỉ ba tài liệu này thay đổi.

## Windows EXE (yêu cầu tiếp theo)

Yêu cầu chữ đen đã hoàn thành: B01 DONE (hồi quy direct/theme/link/header/footer/footnote và bảo
toàn mẫu); B02 DONE (DOCX chỉ 000000, 1.422 glyph PDF đen trên 4 trang); B03 DONE (EXE/ZIP 0.2.1
riêng và hash toàn bộ file đạt).

| ID  | Công việc                            | Trạng thái    | Bằng chứng                                                                                                             |
| --- | ------------------------------------ | ------------- | ---------------------------------------------------------------------------------------------------------------------- |
| W01 | Phạm vi/định tuyến/đường dẫn runtime | DONE          | Control duyệt Hard; tests đường dẫn source/frozen/Unicode và ưu tiên renderer nội bộ                                   |
| W02 | Dashboard/editor/icon/DPI            | DONE          | Dashboard/form/editor, font/button/thanh xuất nhất quán; child conversion; native toolbar xuất với 374 heartbeat       |
| W03 | Build EXE kèm renderer và CLI/API    | DONE          | PyInstaller GUI/CLI EXE; cả hai renderer trong \_internal/tools; local API và Unicode CLI đã chạy thật                 |
| W04 | EXE smoke/Word/PDF/ZIP/manifest      | DONE          | 108 tests đạt; EXE mở/đóng từ cwd Unicode, PATH giới hạn; Word/PDF đóng gói 4 trang; ZIP/hash toàn bộ 20.849 file đạt  |
| W05 | Toàn bộ luồng bấm trên EXE cuối      | NOT_EVALUATED | Windows không cấp focus cho input automation; dừng sau hai lần; bằng chứng source GUI và frozen CLI/API được ghi riêng |

Windows review: [Standards/Spec và Control](docs/reviews/2026-10-09-windows-app.md). GUI SHA-256:
4f939f435727eac3e5a928f0e959ea6661b11d04bc56603110c80bcb68d26174. CLI SHA-256:
496c6effb4c030043dd3c7899c24514db6d22f8f650799dccbff748002689f85. Artifacts:
artifacts/windows-acceptance/frozen-startup.json, packaged-verification.json, native-authoring.json,
dashboard.png, native-authoring.png và packaged-academic.docx/pdf.

| ID  | Công việc                         | Trạng thái | Bằng chứng                                                                                                          |
| --- | --------------------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------- |
| T01 | Khảo sát/phạm vi/định tuyến       | DONE       | Nghiên cứu được duyệt; reassessment v2 bốn mức và Control review giữ Hard                                           |
| T02 | Chương bắt buộc/cache/cấu hình cũ | DONE       | Hồi quy từ 5 failed sang PASS; cache theo nội dung, TOC scaffold và template DOCX                                   |
| T03 | Lưu nguyên tử/phục hồi/xung đột   | DONE       | Lỗi ghi giữ bản cũ; draft/previous/history; external edit không bị ghi đè; GUI dùng safe save                       |
| T04 | Export chung và nháp/bản nộp      | DONE       | GUI/CLI/API/make cùng core; snapshot đầu vào; manifest/hash; nguồn và lock được bảo vệ                              |
| T05 | Mẫu và cấu trúc Word              | DONE       | BTL/công sở/biên bản; metadata, headings, sections, header/footer, TOC, caption/REF; giữ section ngang của template |
| T06 | PDF/citation/equation             | DONE       | LibreOffice/Pandoc thật; semantic text/image checks; TOC cập nhật; OMML; trích dẫn giữ năm thiếu                    |
| T07 | Batch/CSV/XLSX                    | DONE       | Mục lỗi không chặn mục hợp lệ; None/0 khác nhau; scope/output collision/cross-job source guards; MD riêng           |
| T08 | Giao diện                         | DONE       | Toolbar/form tiếng Việt; laptop layout; sửa nhảy chương; export nền; PDF stale theo nội dung/cấu trúc/settings      |
| T09 | Kiểm thử/rà soát                  | DONE       | 108 passed, 1 warning; Ruff/uv/formatter owned PASS; actual GUI/PDF/Word; recheck blockers closed                   |
| T10 | PLAN/TASK/AGENTS/README           | DONE       | Tài liệu gốc đồng bộ; AGENTS theo chính sách mới; hướng dẫn dùng và review artifact                                 |

## Kiểm chứng cuối

- Milestone report-authoring trước bản Windows: **103 passed, 1 warning**, 4.75 giây. Log:
  C:/Users/Home33/AppData/Local/Temp/doc-suite-upgrade-tests-r2grx55e/pytest-upgrade.txt.
- Ruff toàn repo: PASS. `uv lock --check --offline`: PASS.
- Prettier các file của nâng cấp: PASS. Full `npm run lint` còn báo các tài liệu có trước,
  package.json baseline và snapshot `_tmp` cũ; stdin từ commit baseline chứng minh package.json đã
  lỗi trước thay đổi. Không ghi CI PASS.
- npm audit sau patch nanoid: 0 vulnerabilities; Node DOCX smoke tạo buffer hợp lệ.
- LibreOffice 26.8.1.1/Pandoc 3.11 có hash vendor khớp; dùng thư mục tools của tài khoản hiện tại,
  không thay thế Office.
- Học thuật: workspaces/upgrade-demo-wk0em8ip/academic/build/academic.docx và academic.pdf, 4 trang;
  TOC/SEQ/REF, ảnh, citation và OMML đã kiểm tra.
- Công sở: workspaces/upgrade-demo-wk0em8ip/office/build/office.docx và office.pdf, 5 trang; header,
  bảng, Bảng 1, section ngang/dọc và số trang đã kiểm tra bằng mắt.
- Native GUI: metadata/table/save/export thật; 377 heartbeat callbacks trong lúc xuất. Ảnh chụp trực
  tiếp cửa sổ: workspaces/upgrade-demo-h9d1wa9a/gui-demo-9p0_yndg/native-ui-direct.png.
- Word 16.0 mở hai DOCX mẫu bằng OpenNoRepairDialog ở chế độ chỉ đọc, cùng 4 trang. Checker dừng sau
  hai lỗi helper cleanup; process của phép thử được đối chiếu event launch/creation và đóng đúng
  PID, không dùng kill toàn bộ Word.
- Review: [Standards/Spec và Control](docs/reviews/2026-10-09-report-authoring-upgrade.md).

## Giới hạn nghiệm thu

- Mẫu trường/đơn vị và citation style cụ thể chưa được cung cấp; mẫu là khung chung có thể chỉnh
  sửa, chưa chứng nhận tuân thủ quy định riêng.
- Kiểm tra PDF tự động chứng minh text/ảnh có mặt; vị trí, thứ tự ảnh, dàn trang và template mới vẫn
  cần xem trang thật. Không hứa pixel-identical Word/LibreOffice.
- FastAPI/Starlette TestClient có warning httpx không làm fail suite; API dành cho phạm vi cục bộ,
  chưa có cấu hình xác thực nhiều người dùng.
- Tại thời điểm nghiệm thu bản portable, nhánh `feat/report-authoring-upgrade` còn thay đổi cục bộ
  và chưa push/merge. PR #367 sau đó đã merge; CI baseline và trạng thái candidate hiện tại ghi ở
  đầu tài liệu. Output nghiệm thu dùng dữ liệu mẫu.

## Kết quả bản Windows cuối

EXE: dist/DocAutomationSuite/DocAutomationSuite.exe. ZIP: dist/DocAutomationSuite-0.2.0-win64.zip
(632.781.780 byte).

ZIP SHA-256: 89284c41461643377456476ad3e93862b85f077c29215d6036c1941fd8b8082b. Toàn bộ 20.849 file
trong ZIP khớp danh sách/hash manifest, hai EXE khớp bản nghiệm thu, tool version không chứa đường
dẫn người dùng. Bằng chứng: artifacts/windows-acceptance/release-verification.json.

Suite mới nhất: 108 passed, 1 warning, 5,63 giây; log ở
C:/Users/Home33/AppData/Local/Temp/doc-suite-upgrade-tests-d_strq65/pytest-upgrade.txt. Ruff, uv
lock check và formatter file sở hữu đạt.

W05 vẫn NOT_EVALUATED; giới hạn này được giữ rõ trong Windows review. Bản portable được nghiệm thu
cục bộ trước khi PR #367 merge; remote CI sau merge được ghi riêng ở đầu tài liệu.

## Bản 0.2.1 — chữ đen khi xuất

EXE: dist/DocAutomationSuite-0.2.1/DocAutomationSuite.exe. ZIP:
dist/DocAutomationSuite-0.2.1-win64.zip.

GUI SHA-256: 2652b31c5a5ace3cb7458bfb2ec346f32bd0b47bde1c42564617169993064d39. CLI SHA-256:
b2902ae9a5b5467d560d73b2da574906d2a0b9b1701ff8829f860d197248a75e.

ZIP SHA-256: fdf8377eb93a0c99572109ba26daa68c6164fa948efe2edfb21f4637b2cd9b09; 20849 file khớp
manifest, 633035027 byte.

Bằng chứng: artifacts/windows-acceptance/black-text-verification.json, black-text-release.json và
black-text-report.docx/pdf. Review: docs/reviews/2026-10-09-black-text-export.md.

Hồi quy mới baseline-red rồi PASS. Suite trước bump version: 109 passed, 1 warning; sau bump: 108
passed, 1 native-display skipped, 1 warning (doc-suite-upgrade-tests-dgasv93z/pytest-upgrade.txt).
Ruff, lockfile và formatter file sở hữu đạt. Giới hạn frozen GUI input W05 giữ NOT_EVALUATED; màu
chữ đã kiểm chứng bằng CLI đóng gói thật.
