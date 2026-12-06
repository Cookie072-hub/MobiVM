# MobiVM
# MobiVM - Trình giả lập máy ảo đa nền tảng (Android & iOS + JIT)

Dự án mã nguồn hoàn chỉnh tích hợp nhân **QEMU (TCG - Tiny Code Generator)** chạy máy ảo thật (`x86_64`, `ARM64`, `i386`) cho cả Android (`.apk`) và iOS (`.ipa` hỗ trợ kích hoạt JIT).

## Cấu trúc thư mục
- `android/`: Dự án Android (Kotlin + JNI/NDK C++) liên kết `libqemu-system-x86_64.so` / `libqemu-system-aarch64.so`.
- `ios/`: Dự án iOS (Swift + Objective-C/C) tích hợp `QEMU.xcframework` và module kiểm tra/kích hoạt `CS_OPS_STATUS` (`PT_TRACE_ME` / `ptrace` JIT).
- `.github/workflows/build.yml`: Pipeline GitHub Actions tự động biên dịch ra file **`MobiVM-release.apk`** và **`MobiVM-unsigned.ipa`** trên cloud (không cần máy tính cá nhân).

## Cách xuất file `.apk` và `.ipa` miễn phí không cần PC
1. Tạo một repository mới trên GitHub và tải toàn bộ mã nguồn này lên.
2. Vào tab **Actions** trên GitHub -> chọn workflow **Build MobiVM APK & IPA** -> bấm **Run workflow**.
3. Sau khi chạy xong (~5-10 phút), tải file `.apk` và `.ipa` trực tiếp tại mục **Artifacts**.
4. Trên iOS: Cài file `.ipa` qua AltStore / SideStore / TrollStore và bật JIT thông qua StikJIT hoặc SideJITServer.
