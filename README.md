# Galax Login — bản cài

Bản cài Windows của **Galax Login** (quản lý profile trình duyệt cô lập). Trang giới thiệu và tải:
https://tranhuongk.github.io/galax-login

Tải bản mới nhất: [Galax-Login-Setup.exe](https://github.com/galaxvn/galax-login-releases/releases/latest/download/Galax-Login-Setup.exe)

Repo này chỉ chứa bản cài. Mỗi bản được workflow `mirror.yml` lấy từ máy chủ phát hành, kiểm SHA-256
rồi đăng thành một Release; mã SHA-256 nằm trong ghi chú của từng Release.

**Kiểm chữ ký:** mỗi bản cài được ký Ed25519 trong quy trình build; workflow ở đây kiểm chữ ký bằng
`release-signing.pub.pem` trước khi đăng. Tự kiểm (Git Bash / Linux, `V` là phiên bản):

```bash
{ printf 'galax-login-setup\n%s\n' "$V"; cat "Galax-Login-$V-Setup.exe"; } > msg
openssl pkeyutl -verify -pubin -inkey release-signing.pub.pem -rawin -in msg -sigfile "Galax-Login-$V-Setup.exe.sig"
```
